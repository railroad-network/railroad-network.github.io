# Troubleshooting

Symptom first, then the likely cause, then the fix. Grouped by where the
problem shows up. The three commands that answer most questions from the
station's console:

```sh
rrn whoami      # the station is up and this is its address
rrn status      # warnings first, then version, role, peers, listener, queues, sidecar, last backup
rrn history     # the log; the last entries tell you what actually landed
```

`rrn status` reports the community's name, the station's **role** (writer or
replica), the address
the phone port listens on (`0.0.0.0` means every interface), how many delivery
receipts are waiting for a courier, and
the radio sidecar's state: `disabled`, `running` with its version, `degraded`
with a reason, or `restarting`. When a radio adapter is configured, it also
shows a `radio adapter` line. It also names the [version that
runs](run-a-station.md#update-the-station) and the [last nightly
backup](backups-and-key-recovery.md#look-every-week).

## What `rrn status` warns about

`rrn status` opens with one `WARNING:` line for each of these that holds. No line
means that it saw none, not that all is well.

| The line says | What to do |
| --- | --- |
| `restored from a backup and not yet reviewed` | [Review who can act](backups-and-key-recovery.md#after-a-restore). Nothing settles until you confirm. |
| `station clock … is behind the newest record` | See [A wrong clock](#a-wrong-clock). |
| `only … MiB free on the volume holding …` | Less than 256 MiB is left. [Make room](#a-full-disk) now. |
| `a write failed for lack of disk space at …` | Make room, then restart the station. The line stays until you do. |
| `the Tier-… settlement window …` is `shorter than the default`, or `longer than the Tier-2 window` | [Set the windows](run-a-station.md#longer-settlement-windows) no shorter than the defaults, with Tier 1 no longer than Tier 2. |
| `the writer at … is a newer build` | A replica only. It has stopped copying the writer. Update the replica. |
| `the nightly backup is overdue or wrongly dated` | See [The nightly backup is overdue](#the-nightly-backup-is-overdue). A station with no backup recorded at all gets no warning, so read the last line too. |

## If the station broke in the night

Work in this order.

**1. Read the log.** `station run` writes it to the terminal it runs in. Under
the Linux [service](run-a-station.md#surviving-reboots) it is in the journal:

```sh
systemctl status rrn-station
sudo journalctl -u rrn-station -n 20
```

A station that started well says `Listening for mobiles`. One that did not ends
with `Error:` and, mostly below `Caused by:`, the reason. The service tries a
few times and may then stop. After you have fixed the cause:

```sh
sudo systemctl reset-failed rrn-station && sudo systemctl restart rrn-station
```

**2. Become the user the station runs as.** On Linux:

```sh
sudo -iu railroad
```

The commands and paths from here on are that user's. On macOS, stay as yourself.

**3. Ask the station.**

```sh
rrn status
rrn history --limit 5
```

`connect to station socket …` followed by `No such file or directory` or
`Connection refused` means that no station is running for that user and data
directory.

`station status` says `restore review:  PENDING` when the station was restored
and holds members out. Finish [the
review](backups-and-key-recovery.md#after-a-restore).

**4. Check the disk and the clock**, with `df -h ~/.railroad/station` and
`date`. A running station [warns about both](#what-rrn-status-warns-about), but
not about every wrong clock.

**5. Before you repair anything, copy the data directory** to another disk, with
the station stopped. On Linux, from your own shell:

```sh
sudo systemctl stop rrn-station
sudo cp -a /var/lib/railroad/.railroad/station <another-disk>/station-before-repair
```

On macOS, `cp -a ~/.railroad/station <another-disk>/station-before-repair`.

Skip this step if the disk is full. **Skip it too with the [encrypted
profile](encrypted-at-rest.md):** the unlocked volume sits inside the data
directory, so the copy would not be encrypted.

### The station will not start

| The log ends with | Cause | What to do |
| --- | --- | --- |
| ``open wallet (wrong passphrase, or run `station init` first)`` | The passphrase, typed or in the file, is wrong. It is the one from `station init`, not the machine's login. | Try again. Lost it? [Key recovery](backups-and-key-recovery.md), today. |
| `open the passphrase file …`, then `No such file or directory` or `Permission denied` | The service cannot read `/etc/railroad/passphrase`. | [Store the passphrase](run-a-station.md#surviving-reboots) again, and `chown` it to `railroad`. With the encrypted profile, do not store it there: [unlock](encrypted-at-rest.md#every-boot-from-now-on-the-unlock-ceremony), and if the file is still missing, store it [inside the volume](encrypted-at-rest.md#running-under-systemd). |
| `passphrase file must be mode 0600` | Others can read the file. | `sudo chmod 600 /etc/railroad/passphrase`. With the encrypted profile, use the file [inside the volume](encrypted-at-rest.md#running-under-systemd). |
| ``no wallet at …: run `station init` first`` | It is looking in the wrong data directory. | **Do not run `init`** if you already have a station. Check `--data-dir`, and that you are in the station shell. If the station was set up under another account, [use that account](run-a-station.md#update-the-station). |
| `another station process is using …; stop it first` | A station is already running there. | Use that one, or stop it first. Never delete `station.lock`. |
| `bind mobile listener` or `bind peer listener`, then `Address already in use` | Another program holds the port. | Stop it, or change the port in `config.toml`. |
| `load config`, then `malformed config at …` | A mistake in `config.toml`. The message gives the line. | Correct that line. |
| `Error: the disk is full, so the station cannot start`, or `Error: the disk is nearly full, which is the likely cause` | The disk is full. | [A full disk](#a-full-disk). |
| `the log does not verify` | The history on disk is damaged or was changed. | [A damaged ledger](#a-damaged-ledger). |
| `database disk image is malformed` or `file is not a database` | The database file is damaged. | [A damaged ledger](#a-damaged-ledger). |
| `this database was written by a newer build (schema version …)` | You started an older build than the one that last ran. | Run the build that wrote it, or a later one. |

### A damaged ledger

The station refuses to serve a history it cannot check, and says:

```text
Error: the log does not verify; refusing to serve a ledger that may be tampered or corrupted — restore from a backup or a replica

Caused by:
    log chain broken at seq 5: content_hash does not match payload
```

There is no repair command. Ignore `or a replica` in that message: use a backup.

1. Stop the station and copy the data directory, as above. Keep the copy.
2. Find out why. A power cut during a write or a failing SD card can damage a
   file. If the card or disk is suspect, replace it.
3. Restore your newest backup. Everything after that backup is gone.

   ```sh
   station restore <archive> --force
   ```

   On Linux, put the archive where `railroad` can read it first, as [the
   restore steps](backups-and-key-recovery.md#restore) show. With the encrypted
   profile, keep the volume unlocked and the service stopped, and run the same
   command with the archive on your USB stick. It restores into the encrypted
   volume. Do not give another `--data-dir`: that copy would not be encrypted.
   If the disk is failing, [recover onto new
   hardware](encrypted-at-rest.md#recover-onto-new-hardware).
4. Start the station and follow [After a
   restore](backups-and-key-recovery.md#after-a-restore). It holds members out
   until you confirm who can act.

The check at start does not notice records missing from the **end** of the
history. The station starts as usual. If members say that recent payments are
gone, compare with their receipts before you restore anything.

### Members are refused after a restore

Laptop members see `station returned HTTP 503: station unavailable`, phones say
the station is busy, and `rrn paper ingest` says the station `was restored from a
backup`. No payment settles and no service is charged either. This is on
purpose. [Review who can act](backups-and-key-recovery.md#after-a-restore), then
confirm.

### The nightly backup is overdue

`rrn status` marks the last backup `OVERDUE`, with a warning at the top. It may
instead say `none recorded`, with no warning, on a
station that should have one. After a restore it says so until the next backup.
Read why, from your own shell:

```sh
sudo journalctl -u rrn-backup -n 20
```

| The log says | What to do |
| --- | --- |
| `is not a folder on another drive, so nothing was copied` | Mount the drive, or [name a second place](backups-and-key-recovery.md#name-a-second-place) on another one. |
| An error from `ssh` or `rsync` | Check that the other machine is on, has `rsync`, and still accepts the key. |
| `set RRN_BACKUP_COPY_TO` | The backup worked and stayed on this machine. Name a second place. |
| `open wallet (wrong passphrase, …)` or `passphrase file` | [Store the passphrase](run-a-station.md#surviving-reboots) again. With the encrypted profile, store it [inside the volume](encrypted-at-rest.md#running-under-systemd) instead. |

Then run it now with `sudo systemctl restart rrn-backup`. With the encrypted
profile it fails while the volume is locked.

### A full disk

Members with a laptop see `station returned HTTP 503: station unavailable`, and
the app says the station is busy or restarting. `rrn status` opens with how much
room is left and, once a write has failed, says so:

```text
WARNING: only 2 MiB free on the volume holding /var/lib/railroad/.railroad/station. Free some room: when it runs out, members are refused and the station cannot start.
WARNING: a write failed for lack of disk space at 2027-01-31 18:05 UTC, and what asked for it was refused. Free some room, then restart the station to clear this line.
```

The log repeats lines like this:

```text
ERROR rrn_station::core: failed to persist mobile request nonce error=write …/paired_mobiles.json: No space left on device (os error 28)
```

1. Run `df -h ~/.railroad/station`.
2. Make room. Move old backup archives to another machine, or remove old system
   logs. **Delete nothing in the data directory.**
3. Restart the station. Members send again; a laptop wallet kept what it had
   signed.

If you restart before there is room, the station does not start, and says that
the disk is full or nearly full. The station warns when less than 256 MiB is
left, so act on that line before it comes to this.

### A wrong clock

Check `date -u` after every power cut. A Raspberry Pi 4 has no battery for its
clock, so without the internet it can come back showing the time it lost power.
[Keep the clock right](run-a-station.md#keep-the-clock-right).

`rrn status` and the log at start warn when the station's clock is more than five
minutes behind the newest record. **No warning does not mean the clock is
right.** A slow clock that is still later than the newest record, or a fast one,
gets none.

**The station is behind, or ahead, by more than five minutes.** It refuses every
phone and laptop. The app gives both times. It says `This phone’s clock is
slow`, or `Your station’s clock looks wrong`, or asks the member to check their
own first and then to ask you. It can blame one only when the station has told
it the time before. If it cannot read the station's time, it says only `One of
the two clocks is wrong`. `rrn wallet` gives both times, then says
`The station's clock looks wrong`, `This computer's clock looks wrong`, or `This
wallet cannot tell which is wrong`. It can blame one only when the station has
told it the time before. Facing a station that has not been updated, it says
only `this computer's clock is more than 300 seconds away from the station's`.
While a wallet is pairing, it cannot say which clock is wrong: it says that the
two are more than 300 seconds apart, and what time the computer has.
If the members' clocks are right, set the station's, from your own shell:

```sh
sudo date -u -s "2027-03-14 16:30"   # Linux: the real date and time now, in UTC
```

**The station was running with a date in the future.** Once you set the clock
right, `rrn status` warns that it is behind the newest record. Payments can settle
before their time to contest is up. After you put the clock right, the station
stamps new records no earlier than the latest one it wrote while ahead. So
payments confirmed from then on settle late: only once real time has caught up
with that date, and their usual window has passed. A vote or jury ruling that was
due before that date is already closed.

1. Stop the station.
2. Set the clock.
3. Start the station. **If the clock was a few hours or days ahead, wait it
   out.** Members can pay and confirm as usual. Tell them that payments will
   settle late. One that settled too early can only be put right by a payment
   back.

Restore a backup only if the date was so far ahead that the community cannot
wait. `rrn history --format json --limit 1` shows the latest record's
`created_at` in seconds; `date +%s` shows now. A restore loses everything since
the backup you choose, which must be from before the clock went wrong. Weigh
that first, and follow [After a
restore](backups-and-key-recovery.md#after-a-restore).

## Pairing and discovery

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| The phone's Join screen finds no station | Phone on a guest or other Wi-Fi. | Same real network as the station. Guest networks isolate clients. |
| | The network blocks mDNS, or `advertise = false`. | On the phone, *Add by address* with the station's IP and port 7500. |
| | The station is down. | `rrn whoami` on the station machine. Start it. |
| *Add by address* fails too | Firewall on the station machine. | Allow inbound TCP 7500 from the LAN. Port 7400 stays closed. |
| | Wrong IP. | Check the router, or `ip addr` on the station. |
| | The station is not running: it stops at start when it cannot open the phone port. | Read the start-up error. See [Station and daemon](#station-and-daemon). |
| Pairing codes do not match | Something else answered in the station's place. | **Do not pair.** Identify the machine that owns that IP before pairing anyone. |
| The app says "Couldn’t verify that station" | Same as above: the endpoint cannot prove it holds the station key. | Refuse. |
| `station pair-mobile` lists nothing | The phone has not sent its request yet, or sent it to a different machine. | Have the member tap Join again while you watch. |
| | The request is more than 5 minutes old and expired, or the device has not finished the handshake yet. | Have the member pair again. Each attempt shows a new code. |
| A member's phone or laptop was stolen | Someone may hold the key. | `station unpair` at once, then [decide whether to retire the key](pair-phones-and-wallets.md#when-a-phone-is-lost-or-a-member-leaves). |
| A member lost their phone and cannot get the key back | The old key is still enrolled. | [Unpair it and retire it](pair-phones-and-wallets.md#when-a-phone-is-lost-or-a-member-leaves), then enroll the new one. |
| `station pair-mobile` says "the code does not match the pending request" | A typo, the wrong address, or the code is from an older attempt. | Read the code off the device again and retype it. If it still does not match, treat it like codes that do not match: **do not pair.** |
| A wallet on a laptop refuses a pairing reply, or says a receipt is not from its station | The address the wallet names is not this station's. | Compare `rrn whoami` with `rrn wallet station`. The member changes it with `rrn wallet station rrn1…`, then pairs and syncs. No new wallet is needed. |

See [Pair phones and wallets](pair-phones-and-wallets.md).

## Sync and notifications

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| No notifications while the app is closed | Battery optimisation, or *Sync while the app is closed* is off. | The three-step setup in [Keeping phones in sync](keeping-phones-in-sync.md). |
| Phone quiet for days, and catches up only when opened | The vendor's app-killer is suppressing wakes. | The per-vendor table on that page. |
| Phone quiet overnight on a shelf, current when picked up | Wi-Fi sleeps and the phone falls back to mobile data. | A "keep Wi-Fi on during sleep" setting. |
| A previously fine phone goes quiet | An OS update or a "battery review" reset the exemption. | Re-walk the setup. |
| A **Connecting…** pill on cold start | Normal: the app is re-establishing its subscription. | Wait a second. |
| **Offline** that persists on the right Wi-Fi | The station is unreachable from the phone. | Work the pairing table above. |
| The member force-stopped the app "to fix it" | Force-stop disables all background wakes until the app is opened. | Open the app. Tell them not to. |
| Nothing updates even with the app open | Not a background problem at all. | Pairing and Wi-Fi, above. |

## Signing on the phone

Before a member accepts a payment or says no to one, raises or answers a
dispute, opens an appeal or escalation, rules as a juror, casts a ballot,
votes, or co-signs, the app fetches the record's signed copy from the station
and checks it on the phone. It signs nothing it could not check.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| The phone shows "This couldn’t be checked" and no button to accept, say no, dispute, rule, vote, or co-sign | The station is too old to send signed copies. Station code from before 15 October 2026 cannot. | [Update the station](run-a-station.md#update-the-station). The member reopens the screen afterwards. |
| | The phone lost the station while checking. | Reconnect, then reopen the screen. |
| | It persists on an updated station that the phone reaches. The station did not send a signed copy that matches the record it listed. | Report it privately under the [security policy](../project/security.md#reporting-a-vulnerability). |

## Payments and refusals

The app says what went wrong in its own words. Where it shows a **Details**
link, ask the member for the code and text under it.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| The app says `Your station is too old to take a no` | The station has not been updated. | [Update the station](run-a-station.md#update-the-station). The member then says no again. |
| The app says a payment may have gone through | The station's reply never arrived. | Press **Check again**, which cannot send it twice while the app stays open. If the app was closed since, check History first. |
| `rrn wallet` says `not signed … so this could pay them twice` | An earlier payment to that person was refused and may still go through. | Follow the message. Usually `rrn wallet submit`, then `rrn wallet sync`. There is no override. See [When a payment is refused](../members/using-a-computer.md#when-a-payment-is-refused). |
| A seller's wallet says they have not been paid | The station refused the buyer's certificate payment for good. | Ask for the voucher. Check the station's clock and what it answered for that payment. |
| A member is told they have sent as much as the station takes (`station.write_allowance_exhausted`), or a receipt says `write-limit` | They reached their daily limit. Often a phone or laptop that sends the same thing over and over. | [When a member's writes run out](run-a-station.md#when-a-members-writes-run-out). A member on a laptop later runs `rrn wallet submit` or exports again, and does not run `pay` again. |
| A carried dispute is refused `not-confirmed`, or an answer `not-disputed` | The station has no payment to dispute, or no open dispute to answer. | If the confirmation or the dispute is still on its way, carry this one again after it. Otherwise they run `rrn wallet abandon`. |
| A carried record is refused `dispute-closed`, `voting-closed` or `cosign-closed` | Its time has passed. | They run `rrn wallet abandon`. If the time should not have passed, check the station's clock. |
| A carried record is refused `already-answered`, `already-voted`, `already-cosigned` or `tx-confirmed` | The station already has their answer, vote, co-signature or confirmation. | Nothing more to send. |
| A carried vote or co-signature is refused `not-a-voter` or `not-a-cosigner` | They were not eligible when the voters were decided. | Nothing more to send. |
| A carried dispute or answer is refused `text-too-long` | It is over 2,048 bytes. | Send a shorter one. |
| `rrn wallet` says `malformed delivery receipt` since the station was updated | The `rrn` is older than the station and cannot read the newer reasons. | Rebuild `rrn`, then apply the receipt again, or run `rrn wallet submit` or `sync` again. |
| A vouch or a listing is refused `station.community_mismatch`, or `rrn wallet vouch` says `this was signed under a name your community does not use` | It was signed under a name the community does not use: a vouch from an `rrn wallet` older than the station once the Charter is adopted, or from a device that has not learned the name. | Update `rrn`. Try again with the station in reach. |
| Refused `not-enrolled` | The signer is not enrolled, so they can spend only what they hold. | Pair them, or run `station enroll <address>` after the same in-person check. |
| A record is refused as too long | A field or the whole record is over its size limit. | Shorten it. The limits are in [Configuration](../reference/configuration.md#fixed-size-limits). |
| A payment is refused with a debt-floor message | It would take the payer below the floor, counting what they have already signed. | Wait for something to settle, or for a payment nobody accepted to [run out](../members/pay-and-get-paid.md#you-cannot-take-a-payment-back) or be [said no to](../members/pay-and-get-paid.md#saying-no), or the payer sells something. The floor is a community setting, not a personal one. |
| A payment of 50 Commons or more is refused | Tier 3 is not served. Refused, never shrunk. | Split it into smaller payments over time. |
| An accepted payment has not settled after a day or two | The settlement window. Normal. | Nothing. Tier 1 settles after 24 hours, Tier 2 after 48, or after the [longer times](run-a-station.md#longer-settlement-windows) your community set. After a restore, the time counts again from your confirmation. |
| A payment never settles | Someone contested it. | `rrn dispute list`. Every path resolves or lapses on its own, within 21 days. |
| A vouch has not made anyone established | Their own standing is not 2.0 yet, the vouch is waiting for its giver, or it was given before both had joined. | `station enroll --list` shows who is established. In the app the giver sees each vouch's state under **Vouches I've made**; `rrn wallet vouch` says it only as the vouch is given. See [Vouch early](../members/vouching-and-standing.md#vouch-early). |
| A buyer cannot set up a contract for a regular service | The seller's yes is more than seven days old, or was taken back. | The buyer asks again. |
| `rrn wallet sync` says `Another copy of your key has signed` | A second copy, a restored wallet or a payment from the member's phone. If none of those was them, someone else has the key. | The member follows [Use one copy of your wallet](../members/using-a-computer.md#use-one-copy-of-your-wallet). If it was not them, [end the key](pair-phones-and-wallets.md#when-a-phone-is-lost-or-a-member-leaves). |
| `rrn wallet` stops with `UNIQUE constraint failed` | An older `rrn`, with a copy that fell behind twice. | Update `rrn`, then `rrn wallet sync`. |
| A carried payment is refused `nonce-gap` | An earlier payment from that member has not arrived, or another copy of their wallet used this payment number. | Wait for the earlier one, or have the member re-send it, then re-ingest. If another copy used the number, the member runs `rrn wallet sync`, which says when the payment can no longer be admitted. They check with the seller before paying again. |
| Refused `bad-signature` | The record does not match its own signature. A scan error shows as a damaged sheet instead. | Have the member update `rrn` and export again. If it repeats, report it. |
| Refused `outbox-fork` for a member's record | The station has not been updated. | [Update the station](run-a-station.md#update-the-station). The update also drops a case it opened that way, and its penalty. |
| `pair-mobile` or `station enroll` says the key was retired or revoked, and asks | You, or an earlier operator, ended that key. | Say no unless you know why it ended and that nobody else holds it. To let its owner pay out what a retired key holds, use [`--money-only`](pair-phones-and-wallets.md#commons-left-on-a-retired-key). |
| A member's standing dropped and no dispute went against them | You ended as a fake a key they had vouched for. | Expected. If you were wrong about the key, enroll it again. |
| `rrn wallet` says `paired for its money only` | A retired key, paired so that its owner can pay out what it holds. | Expected. [Unpair it](pair-phones-and-wallets.md#commons-left-on-a-retired-key) once they have paid. |
| A member's listings left the market, or a member is refused `station.member_ended` | The enrollment of one side was [retired or revoked](pair-phones-and-wallets.md#when-a-phone-is-lost-or-a-member-leaves). | Expected. If you were wrong about the key, enroll it again. |
| `rrn wallet pair` says the station identifies as a different address | The wallet is pinned to an address that is wrong or old. | Read the right address to them in person. They run `rrn wallet station rrn1…`, then pair and sync. See [If the station address is wrong or changes](../members/using-a-computer.md#if-the-station-address-is-wrong-or-changes). |
| A wallet says `could not reach the station at …` | The station is down or unreachable, or its IP address or port changed. | Check that the station runs and the member is on its network. If the address moved, they run `rrn wallet pair --url <host:port>`, you confirm the code, and they run `rrn wallet sync`. |
| Refused `cert-overspent` | The same certificate was spent past its cap. | Recorded as equivocation. Costs the payer their whole standing and opens a jury case. |
| Refused `read-replica` | This station is a replica, not the writer. | Carry the record to the writer. A replica admits nothing. |
| Refused `tier-unsupported` | A carried record asked for a tier the station does not serve. | Same as the 50-Common case. |

Every refusal names its reason, and every admitted record earns a signed
receipt. See [The courier desk](courier-desk.md) for the full table.

## Station and daemon

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| The daemon refuses to start with peers configured | A writer never pulls, so a writer with a non-empty `[peers]` list refuses to run. | Remove the peers, or set `role = "replica"` if this really is a read-only copy. |
| `station run` stops with `bind mobile listener` or `bind peer listener` after a reboot | The LAN address in `listen` is not on the machine yet. | Start it again once the network is up, or listen on `0.0.0.0`. |
| The station cannot open its files after a `sudo` command | The command left files owned by root. | `sudo chown -R <user> <data-dir>`. |
| `rrn` says it cannot connect | The daemon is not running, `--socket` points elsewhere, or you are not the user it runs as. | See [If the station broke in the night](#if-the-station-broke-in-the-night). |
| A replica never catches up; the writer logs "refusing a peer-port read from an address that is not a configured replica" (the replica logs "the peer refused this station as a replica") | The writer does not list the replica's IP address. | Add it to the writer's `[network] replicas` and restart the writer. Through an SSH tunnel, tunnel to `127.0.0.1:7400` on the writer so the replica arrives from loopback. |
| `rrn status` on a replica says `the writer at … is a newer build`, and `this replica has stopped copying it` | The writer was updated and the replica was not. | Update the replica. |
| A replica shows the writer unreachable right after an upgrade | The writer and the replica run different versions; the copy protocol changed. | Upgrade both to the same version. |
| Balances read zero on a replica | Expected: a replica cannot re-derive station-signed records under its own key. It holds the writer's records for audit and does not compute balances. | Read balances on the writer. |
| Shutdown hangs when a peer is configured by hostname | Name resolution on a dead resolver cannot be cancelled. | Configure peers by IP. |
| Sweeps seem late (settlement, contract charges, enactments) | The background timers run on coarse intervals: thirty seconds for settlement, minutes to an hour for the rest. | Normal. See the timers in the [configuration reference](../reference/configuration.md). |
| Nothing settles, with the station running | A restore still waits for your review. | [Review who can act](backups-and-key-recovery.md#after-a-restore), then confirm. |
| Nothing settled while the station was off | The station is the one writer. While it is off, nothing is admitted or settled, **and every time limit keeps running**. | Bring it back soon. A payment whose time to contest ran out meanwhile settles about 30 seconds after the start, and can no longer be contested. |
| A member's app crashed | Every error is recorded on the phone and survives restarts. | Ask for Settings → Advanced → **Diagnostics**, which has a copy button. The crash screen offers the same. |

## Offline carriers

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| A sheet will not reassemble | A chunk is missing, or two payloads' sheets are mixed. | `rrn paper show --in scanned.txt` names the missing indexes. Re-scan the whole set. |
| `ingest` says the station cannot open a sheet | It was sealed to another station, usually because the wallet names the wrong address, or it was altered on the way. | Find the member by the **From:** line. They run `rrn wallet status`, compare the station address, correct it with `rrn wallet station`, and export again. |
| `ingest` says a sheet is not sealed | An older wallet made it. | The member updates `rrn` and exports again. |
| `ingest` says a sheet is damaged or incomplete | A scan error or a lost page. | Scan every page again. If that does not help, the member prints or exports again. |
| A member's wallet says the receipts are for another member | They were handed someone else's. | `rrn paper export-receipts --author <addr>` for them, and write their name on it. |
| A member's wallet says a receipt is not sealed | The station is older than the wallet. | [Update the station](run-a-station.md#update-the-station), then export the receipt again. |
| The same sheet ingested twice | Nothing wrong. | The station returns the same receipts; nothing double-counts. |
| A member never got their receipt | The receipt is waiting at the station. | `rrn paper export-receipts --author <addr>`; exporting twice is safe. |
| `rrn dtn status` shows a push `abandoned` | Retried for a week with no answer back. | The peer was unreachable that whole time. Re-push, or have the member export a sheet. |
| The sidecar reads `degraded` | Usually a version mismatch (only `1.5.x` is accepted), or `rnsd_path` does not point at `rnsd`. | Run `scripts/reticulum/install.sh` as the station's user, set the paths it prints, and restart. The station keeps running without it. |
| The `radio adapter` line reads `restarting` | The adapter exited, or the station could no longer hear it. The station restarts it. | Read the reason on the line. Check `adapter_script` and `adapter_python`. |
| The station runs but no radio interface appears | `[lora.rnode]` absent, or the generated Reticulum config predates it. | Set the section; delete the generated config so it is rewritten. See [Radio and text message](radio-and-sms.md). |
| No serial port, or permission denied | The user that runs the station is not in the serial group. | On Linux, from your own shell: `sudo usermod -aG dialout railroad`, then `sudo systemctl restart rrn-station`, and open a new station shell. |
| Two radios see no path to each other | Frequency, bandwidth, or spreading factor differ. | They must match exactly on every node. |
| SMS does nothing though `[sms]` is enabled | There is no modem gateway yet. | Expected. SMS cannot be switched on today. |

## The encrypted profile

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `station run` exits right after a reboot | The volume is locked. | In the station shell: `station status`, then `station unlock` with a quorum of holders. |
| The service gives up after a reboot | Same. It tries before anyone has run the ceremony. | Expected. Run the ceremony, then `sudo systemctl reset-failed rrn-station && sudo systemctl start rrn-station`. |
| A holder's fingerprint does not match the console | Someone else is running a ceremony against your holders, or the holder scanned an old request. | **Stop.** Start a fresh `station unlock` and compare again. |
| A holder's phone says it is not holding a piece for this | They scanned a shard for a different key, or never scanned one. | `station vmk status` shows the real holder set. Re-issue with `station vmk refresh`. |
| `encrypt-in-place` refuses to run | The station is already encrypted. | A rotation is a fresh migration; see [Encrypted at rest](encrypted-at-rest.md). |
| `station status`, `station run`, or `encrypt-in-place` refuses, naming a half-built container | An earlier migration stopped before its key shares were confirmed. The plaintext station is intact. | If `encrypt-in-place` is still waiting in another terminal, answer it there or press Ctrl-D. Otherwise run the teardown that `station status` prints, then migrate again with every holder present. |
| The station starts in the encrypted profile on macOS | It will not: the profile refuses rather than serving plaintext. | Linux only. |
| A restored station lost its listen address and timers | The archive does not include the boot directory's `config.toml`. | Keep a copy with your backups. |

## When you are stuck

1. `rrn status --format json` and `rrn history` give the station's own account.
2. The member's Diagnostics screen gives the phone's.
3. The `station` repo's runbook, *Setting up a Railroad Network community*,
   has the long form of every procedure on this site.
4. If it looks like a bug, open an issue in the `station` or `mobile` repo
   with both accounts attached. A security problem goes to the
   [security policy](../project/security.md) instead, never a public issue.
