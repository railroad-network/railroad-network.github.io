# Run a station

This page gets a station from nothing to serving phones. It follows the
operator runbook in the `station` repo, which has more detail on every step.

## 1. Build the software

On Debian, Ubuntu or Raspberry Pi OS, first install the tools the build needs:

```sh
sudo apt-get update && sudo apt-get install -y build-essential curl git rsync
```

Install the Rust toolchain from [rustup.rs](https://rustup.rs), then:

```sh
. "$HOME/.cargo/env"    # so this shell finds cargo
git clone https://github.com/railroad-network/station.git
cd station
cargo build --release -p rrn-station -p rrn-cli
```

This produces two programs in `target/release/`:

- `station`, the **daemon**. Holds the wallet and ledger, talks to phones.
  This is the thing that runs forever.
- `rrn`, the **command-line client**. Your admin tool. It talks to the running
  daemon over a local socket and only works while the daemon is up.

Install them.

**On Linux with systemd** (Raspberry Pi OS, Debian, Ubuntu), from the checkout:

```sh
sudo deploy/linux/install.sh
```

[`deploy/linux/install.sh`](https://github.com/railroad-network/station/blob/main/deploy/linux/install.sh) copies both programs to
`/usr/local/bin`, creates the account `railroad` that the station runs as, and
installs the service and the [nightly
backup](backups-and-key-recovery.md#the-nightly-backup-on-linux) timer that
[Surviving reboots](#surviving-reboots) starts. It starts nothing by itself.

**On Linux, type every `station` and `rrn` command on these pages in a shell of
that account:**

```sh
sudo -iu railroad
```

`rrn wallet` is the exception: it is a member's own and runs on their computer.
Commands that use `sudo`, `git` or `cargo` go in your own shell (`exit` returns
to it). `railroad` cannot read your home folder. From your own shell, hand it a
file or take one back like this:

```sh
sudo install -o railroad -g railroad -m 600 <file> /var/lib/railroad/   # in
sudo install -o "$USER" -m 600 /var/lib/railroad/<file> .               # out
sudo cp -r /var/lib/railroad/<folder> . && sudo chown -R "$USER" <folder> # out, a folder
```

To let a command write straight to a FAT or exFAT USB stick, mount the stick for
it: `sudo mkdir -p /mnt/stick && sudo mount -o uid=railroad /dev/<partition> /mnt/stick`.
Run `sudo umount /mnt/stick` before you pull it out, or a file can be left
incomplete.

**On macOS:**

```sh
sudo install -m 755 target/release/station target/release/rrn /usr/local/bin/
```

### Update the station

The phone app checks a record's signed copy from the station before a member
confirms a payment, raises, answers, or rules on a dispute, appeals, votes, or
co-signs. Station code from before 15 October 2026 cannot send that copy. With an older station, members
see "This couldn’t be checked" and cannot do those things from the phone.

**Check the certificates before you update older code.** Station code from
before the certificate change of 10 December 2026 frees the headroom that
certificates hold too early. It releases a returned certificate's whole cap
at once. It also stops counting an unconfirmed payment made against a
certificate after that payment passes its own expiry. The updated station
holds that headroom again when it replays the log, so a member who already
spent it can end up past the debt floor. To see the date of the code you
built, run this in your `station` checkout before you pull:

```sh
git log -1 --format=%cs
```

If the date is 2026-12-10 or earlier, treat the station as older code. If its
ledger holds a returned certificate or an unconfirmed payment made against a
certificate, wait. Update only after each of those certificates has passed its expiry, plus the
delivery grace (`cert_delivery_grace_seconds` in
[`[credit]`](../reference/configuration.md#credit), 14 days by default), plus
the clock-skew tolerance. If you cannot wait, start the community on a fresh
log instead. The "Upgrade precondition" in
[ADR-0040](https://github.com/railroad-network/station/blob/main/docs/adr/0040-certificate-backed-spends-cannot-be-voided-by-their-signer.md)
gives the details.

**Settle refused payments before you update older code.** This applies if the
code you run does not have
[ADR-0041](https://github.com/railroad-network/station/blob/main/docs/adr/0041-a-certificate-backed-spend-takes-no-number.md).
To find out, run this in your `station` checkout before you pull:

```sh
ls docs/adr/0041-*
```

If it finds no file, the new station can accept an old copy of a payment that
your station refused for good, after the member has already paid again. Either
start on a fresh log, or do all of this:

1. Have every member deliver their outbox.
2. Have members sign no payment until every earlier ordinary payment has
   expired. 14 days covers the wallet's defaults. A member who set a longer
   `--expires-in` needs longer.
3. Update the station and the laptop wallets together, and have each laptop
   member run `rrn wallet sync`.

A station and wallets on different sides of this change can refuse each other's
ordinary payments as `nonce-gap`.

**What is carried is sealed.** A station takes a delivery from paper, a file,
radio or text only in sealed form, and answers with sealed receipts. A sheet
written by an older `rrn wallet` is not taken, and an updated wallet does not
apply a receipt that is not sealed. Update the station and the laptop wallets
together, and have members export again anything still on its way. The update
also drops radio pushes that are still waiting for an answer, so send those
again.

**Vouches that did nothing now count.** A vouch from a member who was not yet
established now starts to count once they qualify, including vouches already on
your history. Who is established, and so who votes and who is called, can
change as soon as you update. Run `station enroll --list` afterwards.

**A seller's yes now runs out.** A yes to a regular service older than seven
days can no longer be signed up to, including one given before the update. The
buyer asks again.

**Enrollment commands changed.** `station enroll --revoke` no longer ends an
enrollment: use `--retire-key` or `--revoke-fake`
([which one](pair-phones-and-wallets.md#when-a-phone-is-lost-or-a-member-leaves)).
Once you have retired a key, never run an older station on that history: it
skips the retirement and treats the key as enrolled.

**Check the ports.** A station now stops at start if it cannot open its
`[network] listen` or `[mobile] listen` address. An older station started anyway
when the phone port was taken.

**See which version runs.** `station --version` and `rrn --version` name the
release and the commit of the program on disk. `rrn status` names the version of
the station that is running, and says when `rrn` is a different build:

```text
station version: 0.1.0 (5e05b3585fb3)
```

An older build prints no commit, and `rrn status` says `not reported` for the
version of an older station that is running.

**Do not go back to an older build.** A build that meets a database written by a
newer one stops with `this database was written by a newer build`. It does not
catch every change, and older builds check nothing.

**An old `rrn wallet` stops working.** One built before mid-October 2026 is
refused as `unsupported envelope version`. Its member rebuilds it.

**A Linux station set up another way keeps working as it is.** If it runs under
another account, or with a service file you wrote in `/etc/systemd/system`,
keep all of that: your file takes the place of the one the script installs.
Wherever these pages say `railroad` or `/var/lib/railroad`, use your own
account and its home. Moving such a station to the new layout is not covered
here. Do not enable the nightly backup timer on one: it backs up the `railroad`
account only. [Back up by hand](backups-and-key-recovery.md#without-the-nightly-backup).

To update the station:

1. Take a [backup](backups-and-key-recovery.md#backups).
2. Rebuild in your `station` checkout:

   ```sh
   git pull
   cargo build --release -p rrn-station -p rrn-cli
   ```

3. On Linux, install the new programs, which also restarts the service, and
   check that it came back:

   ```sh
   sudo deploy/linux/install.sh
   systemctl status rrn-station    # should say "active (running)"
   ```

   If you set the station up before the nightly backup existed, install `rsync`,
   run `sudo systemctl enable --now rrn-backup.timer`, and [name a second
   place](backups-and-key-recovery.md#name-a-second-place). The layout above
   only.

   If you run the station by hand, stop it first and start it again after. On
   macOS, stop it, copy the programs as in [the build
   steps](#1-build-the-software), and start it. Update a writer and its replicas
   together.

4. Take a fresh backup. Station code from before 7 December 2026 made
   unsigned archives, and lost-passphrase recovery refuses them.

If you run a replica and update it from code dated 31 December 2026 or earlier,
delete the replica's log and let it copy the writer's again. Stop the replica,
remove `station.db`, `station.db-wal`, and `station.db-shm` from its data
directory, and start it. **Never do this on the writer.** An older replica could
keep a copy of a record signed by someone else in place of the genuine one.

Paired phones reconnect by themselves. Members do not pair them again.

**Each member now has a daily limit** on what the station stores for them.
There is nothing to set. See [When a member's writes run
out](#when-a-members-writes-run-out).

**Vouching for a fake now costs standing.** If you ever ended a key with
`--revoke-fake`, whoever vouched for it loses standing once the station is
updated. Nothing tells them, so tell them yourself. Electorates and juries drawn
before keep their members. See
[When a phone is lost or a member leaves](pair-phones-and-wallets.md#when-a-phone-is-lost-or-a-member-leaves).

**`--stake` is gone.** `rrn vouch` and `rrn wallet vouch` no longer take it, so
remove it from any script.

**Dispute commands changed.** `rrn wallet dispute <tx-id> --reason` is now
`rrn wallet dispute raise <tx-id> "<reason>"`.

**Update laptop wallets after the station.** Have each member who uses
`rrn wallet` rebuild it the way they
[installed it](../members/using-a-computer.md#install), once the station is
updated. Do it soon: an older wallet rejects a whole receipt when the station
answers with a refusal reason the wallet does not know, such as `tx-closed`,
`not-confirmed` or `write-limit`. Update the station first, for two reasons. A
restored or moved wallet re-anchors only on an answer that names the writer,
and an older station does not give one. An older station also still treats two
records at one position in a wallet's chain as equivocation, which costs the
member their standing, and a newer wallet no longer steers around that. A case
already opened that way is gone after the update, and its penalty with it. A
contract the other side left at once because of it is then treated as ended the
usual way, with its notice and fee. Never go back to an older station
afterwards: it cannot read a stored receipt that holds a reason it
does not know.

The first time the updated `rrn wallet` opens a wallet home that has already
signed, it treats the home as restored. The member reaches the station and
runs `rrn wallet sync` before signing again, even a member who sends only on
paper. Any certificate the wallet held can then only be returned.
[After a restore](pair-phones-and-wallets.md#a-computer-instead-of-a-phone)
covers what `sync` can report. After a member returns a certificate with the
updated wallet, they must not go back to an older `rrn wallet`. An older
wallet does not know the certificate was returned and lets them spend against
it. The station records a spend past what the return declared as equivocation
against them.

## 2. Initialize

```sh
station init
```

You are prompted twice for a **wallet passphrase**. Choose it carefully. It
protects the station's identity key and encrypts every backup, and you type it
each time the station starts.

> **Write the passphrase down, on paper, in two places.** A passphrase that
> exists only in one person's head has already been lost twice in this
> project's own history. [Key recovery](backups-and-key-recovery.md) builds a
> net for a lost passphrase, but only if you set it up first.

`init` creates the data directory, `~/.railroad/station` by default, which in
the Linux station shell is `/var/lib/railroad/.railroad/station`. It prints the
station's `rrn1…` address. That address *is* the station's identity.

| File | What it is |
| --- | --- |
| `wallet.rrnwallet` | The identity key, encrypted under your passphrase. Irreplaceable. |
| `station.db` | The community ledger. Irreplaceable. |
| `paired_mobiles.json` | Which phones are paired. Losing it means re-pairing everyone. |
| `config.toml` | Settings. |
| `station.sock`, `marketplace_index/` | Runtime scratch, rebuilt automatically. Never back these up. |
| `station.lock` | Keeps a second station process off this directory. Never delete it. |

## 3. Configure

`config.toml` in the data directory. The defaults suit a single-community
pilot. The section you may want to touch is `[mobile]`:

```toml
[network]
listen = "127.0.0.1:7400"    # station-to-station port: loopback-only is correct today
role = "writer"              # this station owns the community's log (the default)

[mobile]
listen = "0.0.0.0:7500"      # where phones connect; 7500 is what the app expects
advertise = true             # announce the station on the LAN so phones find it by name
# name = "Railroad Station — Maple Street"   # optional friendly name shown on phones
```

Two practical notes:

- **Firewall.** Allow inbound TCP 7500 from your LAN. Port 7400 should stay
  unreachable from other machines, except from your configured replicas.
- **Advertising.** `advertise = true` makes the station appear in the app's
  "Join your community" list. If your network blocks mDNS, members type the
  station's address and port by hand instead.

Your station is a **writer**: it owns the log and there is exactly one per
community. A writer has no peers. You can optionally run a second station as
a read-only **replica** for off-site audit; it can never write, so it can
never fork the community. A replica holds the writer's records, not an exact copy of
its log: it keeps one of each record, in the order it received them, and nothing
compares the two. The writer serves its log only to loopback and the
addresses under `[network] replicas`, and a replica receives every record on
the log, so list only machines you run. The connection is not encrypted: for a
replica off your LAN, use a VPN, or an SSH tunnel to `127.0.0.1:7400` on the
writer. Upgrade the writer and its replicas together: a replica that finds its
writer records a newer format stops copying it, and says so at the top of `rrn
status`. Do not host a replica with
a member who trades: they can read every record, and so can try wordings of a
[dispute](../organizers/disputes.md#what-the-rules-cannot-stop) until the jury
suits them. See the
[configuration reference](../reference/configuration.md); the runbook covers
the rest.

### Longer settlement windows

A payment waits 24 hours in Tier 1 and 48 in Tier 2 before it settles. A
community with unreliable power, or members who are rarely in range, can agree to
give everyone longer. **The community decides first:** by a statute where one can
be voted, and otherwise by the founders together before members start trading.
Tell members the new times. Only then change them, in seconds, and restart the
station:

```toml
[settlement]
tier1_window_seconds = 259200   # 3 days instead of 24 hours
tier2_window_seconds = 432000   # 5 days instead of 48 hours
```

`config.toml` already has a `[settlement]` section. Change the two numbers in it.
A second section stops the station from starting.

- Never set a window shorter than the default.
- Keep the Tier 1 window no longer than the Tier 2 window.
- If a window breaks either rule, the station still runs, and warns in its log
  each time it starts and at the top of `rrn status`.
- A change also reaches payments that are already waiting. That helps whoever may
  contest, and makes whoever is paid wait longer.

## 4. Run

```sh
station run
```

It prompts for the passphrase and serves until stopped. Check it is alive
from the same machine:

```sh
rrn whoami        # the station's rrn1… address
rrn history       # the ledger log, empty at first
```

The station stops at start, and names the address, if it cannot open
`[network] listen` or `[mobile] listen`. Usually another program holds the port.
Free it, or set another one in `config.toml`. A member who adds the station by
address then types the new port. Two stations on one machine need different
values for both. If you set `listen` to one LAN address, the machine must
already have that address when the station starts.

Only one station process can use a data directory at a time. While the station
runs, a second `station run`, `station restore`, `station recovery restore`, and
`station encrypt-in-place` are all refused. A command run with `sudo` leaves
files that the station cannot open, so give the directory back to the user the
station runs as: `sudo chown -R <user> <data-dir>` (on Linux, `railroad`). The
directory must be on a disk that supports file locks.

### The station must not sleep

While the machine sleeps, members cannot reach it, the nightly backup does not
run, and the time to contest a payment still runs on. A laptop sleeps when its
lid is shut unless you tell it not to. On Linux with systemd:

```sh
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
sudo mkdir -p /etc/systemd/logind.conf.d
printf '[Login]\nHandleLidSwitch=ignore\nHandleLidSwitchExternalPower=ignore\n' |
  sudo tee /etc/systemd/logind.conf.d/lid.conf
sudo reboot
```

On macOS, run `sudo pmset -a sleep 0` and leave the lid open: a MacBook with its
lid shut sleeps all the same.

### Keep the clock right

The station times every wait by its own clock, and refuses a phone or laptop
whose clock is more than five minutes away from it. A machine with internet
access keeps its clock right by itself. A Raspberry Pi 4 has no battery clock:
after a power cut with no internet it starts from about the time it last saved,
slow by as long as it was off. Fit a battery clock board, or set the time
yourself after every such cut, before members use the station. Give it in UTC,
from a watch or phone you trust:

```sh
date -u                               # what the station thinks
sudo date -u -s "2027-01-31 18:05"    # Linux: the true time, in UTC
```

**Never set it ahead.** A record written while the clock is fast keeps that date.
[A wrong clock](troubleshooting.md#a-wrong-clock) says what follows from each
mistake.

### Read the warnings

`rrn status` opens with a `WARNING:` line for each thing it can see is wrong: a
restore that still waits, a clock behind the newest record, little room on the
disk, a write that failed for lack of room, an overdue backup, and a settlement
window that is shorter than the default or out of order. A replica
also warns when its writer is a newer build and it has stopped copying. Nothing sends
them to you, so look. [Troubleshooting](troubleshooting.md#what-rrn-status-warns-about)
says what to do about each.

### Surviving reboots

`station run` also reads the passphrase from a file named by
`RRN_PASSPHRASE_FILE`, which must be mode 0600, or from the `RRN_PASSPHRASE`
environment variable. Never write the passphrase on a command line or in a
script; it lands in shell history.

On Linux, the service that the install script put in place,
[`deploy/linux/rrn-station.service`](https://github.com/railroad-network/station/blob/main/deploy/linux/rrn-station.service),
runs `station run` as `railroad` and reads the passphrase from
`/etc/railroad/passphrase`. Stop a `station run` you started by hand, leave the
station shell (`exit`), then store the passphrase and start the service:

```sh
sudo sh -c 'umask 077; systemd-ask-password "Station passphrase:" > /etc/railroad/passphrase'
sudo chown railroad /etc/railroad/passphrase
sudo systemctl enable --now rrn-station rrn-backup.timer
systemctl status rrn-station      # should say "active (running)"
```

The timer backs the station up every night. [Name a second place for its
copies](backups-and-key-recovery.md#name-a-second-place) now.

If it does not, `sudo journalctl -u rrn-station -n 20` says why. After you fix
it:

```sh
sudo systemctl reset-failed rrn-station && sudo systemctl restart rrn-station
```

`station restore`, `station recovery restore` and `station encrypt-in-place` are
refused while the station runs: `sudo systemctl stop rrn-station` first, and
`sudo systemctl start rrn-station` afterwards. If the passphrase changed, store
it again with the first two commands above before you start it.

Keeping the passphrase on disk, readable by root and by `railroad`, is an
accepted pilot-grade trade so the station comes back by itself after a power
cut. If your community does not accept it, skip this and start it by hand after
each reboot (`sudo -iu railroad station run`). Under the [encrypted
profile](encrypted-at-rest.md) the passphrase must not be kept on this disk.

On macOS, fetch it from the keychain at the moment of use:

```sh
security add-generic-password -a "$USER" -s rrn-station-passphrase -w   # once
RRN_PASSPHRASE=$(security find-generic-password -s rrn-station-passphrase -w) station run
```

## When a member's writes run out

Everything a member sends is kept for good, so the station takes only so much
from each one: 4 MiB at once, and 1 MiB back each day. A seller who takes 200
payments in a day uses about a sixth of one day's share. An ordinary member
does not meet the limit. When one does, the station log says so, at most once
a day for each member, with their address:

```text
WARN ... a member's write allowance is used up; their new records wait (ADR-0054) member=rrn1... retry_after_secs=...
```

A member who sends over the network is told when to send again. The time moves
later if they go on confirming or voting, because those count too. A receipt
carried back by radio gives no time. Until then they can still confirm,
dispute, answer, judge, appeal, vote, co-sign, end a contract, take back a yes,
say no to a payment, take back a request, return a certificate and send a certificate-backed payment. A new payment, a
listing, a vouch, a new proposal and a question about a listing wait. The [members'
list](../members/index.md#a-daily-limit-on-what-you-send) says more.

1. Ask what the phone or wallet has been doing. The usual cause is a fault that
   sends the same kind of record over and over.
2. Look before you raise the limit. `rrn history` lists what the log holds.
3. If it is a fault or abuse, disconnect the phone or laptop with
   `station unpair <rrn1-addr>` until it is fixed. What is already on the log
   stays there. While unpaired, someone who uses the app cannot confirm,
   dispute or vote, so try to stop the fault first: the limit already caps how
   much it can store. Unpairing [does not end the
   enrollment](pair-phones-and-wallets.md#when-a-phone-is-lost-or-a-member-leaves),
   so records signed with that key are still taken from paper or radio.
4. If the member has a good reason, raise the settings under
   [`[limits]`](../reference/configuration.md#limits) in `config.toml` and
   restart. A restart also gives every member a full allowance again.

Records that you submit yourself, from paper or files, are not limited.
Records that arrive by radio are charged to the member whose delivery it is,
and the courier pays nothing. A line about keys that are not members means that
keys you have neither paired nor enrolled used up the one share they have
between them.

## Next

[Pair phones and wallets](pair-phones-and-wallets.md), then found the
community with your organizers, then, the same day,
[Backups and key recovery](backups-and-key-recovery.md).
