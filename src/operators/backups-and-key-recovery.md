# Backups and key recovery

The station directory holds the only copy of your community's history and the
key that is its identity. Three failures will eventually visit any
long-running community: the machine dies, the passphrase is lost, or both at
once. Each has a prepared exit, but only if you prepare it **before** the
failure. Both preparations together take about fifteen minutes. Do them the
day you found the community.

On Linux, type the `station` commands here in the station shell, `sudo -iu
railroad` (see [Run a station](run-a-station.md#1-build-the-software)).

## Backups

```sh
station backup
```

Safe to run while the station is serving. It verifies your passphrase, then
writes a single **encrypted** archive, `station-backup-<timestamp>.rrnbak`,
bundling the wallet, the ledger, the paired-phones list, and the config. Use
`--out` to choose where. In the Linux station shell it lands in
`/var/lib/railroad`. From your own shell, take it out to copy it elsewhere:

```sh
sudo install -o "$USER" -m 600 /var/lib/railroad/station-backup-<timestamp>.rrnbak .
```

A backup that is only on the station machine is lost with it. On Linux the
station backs itself up every night, and you name a second place for the copies.
Without that, copy one off by hand every week.

### The nightly backup on Linux

A station set up the way [Run a station](run-a-station.md#surviving-reboots)
describes backs itself up at 02:30 every night, while it serves. The timer is
`rrn-backup.timer`, and it runs
[`deploy/linux/backup.sh`](https://github.com/railroad-network/station/blob/main/deploy/linux/backup.sh).

- The files go to `/var/lib/railroad/backups`, one for each day of the month,
  such as `station-backup-1a2b3c4d-day-07.rrnbak`. The eight characters name the
  machine, so two stations can share a second place.
- Nothing is deleted. A file is replaced a month later, and only by a newer
  complete one. Each is about the size of the ledger, so keep room for 31.
- A machine that was off at 02:30 backs up when it next starts. A run that fails
  is tried again every hour until one succeeds or the machine restarts.

The timer backs up the station of the `railroad` account only. For a station set
up another way, [back up by hand](#without-the-nightly-backup).

#### Name a second place

**Nothing leaves the station machine until you name a second place.** Use one
of these, from your own shell. Each adds a line to `/etc/railroad/backup.conf`,
and of two lines with the same name the last one counts.

**A drive mounted on this machine,** such as a USB stick formatted FAT or exFAT.
These lines mount it for `railroad`, now and after every reboot:

```sh
lsblk -f                        # find the stick's UUID
sudo umount /dev/<partition>    # if the desktop opened it; "not mounted" is fine
echo 'UUID=<uuid> /mnt/stick auto uid=railroad,nofail 0 0' | sudo tee -a /etc/fstab
sudo mkdir -p /mnt/stick && sudo systemctl daemon-reload && sudo mount -a
echo 'RRN_BACKUP_COPY_TO=/mnt/stick' | sudo tee -a /etc/railroad/backup.conf
```

A folder on the station's own filesystem is refused, and nothing is copied.
Another partition of the same card or disk is **not** noticed, and it is lost
with the machine. Use a separate drive.

**Another machine you reach over SSH,** with `rsync` installed on it. The timer
cannot type anything, so the key it logs in with has no passphrase:

```sh
sudo -u railroad -H ssh-keygen -t ed25519 -N ''        # press Enter at the file name
sudo -u railroad -H ssh-copy-id <user>@<host>          # check the fingerprint; asks for that account's password
sudo -u railroad -H ssh <user>@<host> mkdir -p rrn-backups
echo 'RRN_BACKUP_COPY_TO=<user>@<host>:rrn-backups' | sudo tee -a /etc/railroad/backup.conf
```

Then run it once and look:

```sh
sudo systemctl restart rrn-backup
sudo -iu railroad rrn status
```

The last line should read like this:

```text
last nightly backup: 0 h ago, copied to <user>@<host>:rrn-backups
```

#### Look every week

Nothing tells you that a backup failed. `rrn status` does, when you look:

| The line says | Meaning |
| --- | --- |
| `… ago, copied to …` | The last backup finished and reached the second place. |
| `… on this machine only` | No second place is named. |
| `… — OVERDUE` | No backup has finished for more than 36 hours, or the record is dated in the future. A `WARNING:` line at the top says so too. |
| `none recorded` | No nightly backup has finished. That is normal right after a restore, and where no timer runs, as on macOS. |

`sudo journalctl -u rrn-backup -n 20` says why a run failed. Only the nightly
job changes the line: a `station backup` you run yourself does not.

#### What protects a copy

The archive is encrypted under the station passphrase, and to the station key
for [key recovery](#key-recovery). The second place needs no encryption of its
own.

- **The passphrase protects each copy.** Whoever has one can try passphrases
  against it for as long as they like. Choose a long one, and never keep it
  beside the copies. A new passphrase does not change copies already made.
- **A threshold of your key-recovery holders can open a copy too.**
- **The SSH key on the station can change or delete the copies.** Use an account
  that holds nothing else, and now and then take a copy somewhere the station
  cannot reach.

### Without the nightly backup

On macOS, or on a Linux station set up another way:

- **Weekly**, run `station backup` and copy it off the machine.
- **Keep the last three or four**, not just the newest.

### Before an upgrade, and once early

Run `station backup` before any software upgrade. Once, early, rehearse a
restore into a scratch directory, so you know it works and the passphrase does
too:

```sh
station restore <archive> --data-dir /tmp/restore-drill
rm -rf /tmp/restore-drill
```

The rehearsal ends with the list that [After a restore](#after-a-restore)
describes. Nothing serves the scratch directory, so delete it. With the
encrypted profile, do not use `/tmp`: [rehearse in
memory](encrypted-at-rest.md#rehearse-a-restore-in-memory).

### Restore

To restore after losing a machine: build and install the software on the new
machine. Take the newest archive from your second place (`ls -t` lists the newest
first). On Linux, stop the service if it runs, and put the archive where
`railroad` can read it, from your own shell:

```sh
sudo systemctl stop rrn-station
sudo install -o railroad -g railroad -m 600 <archive> /var/lib/railroad/
sudo -iu railroad
```

Then:

```sh
station restore <archive>
```

Stop the station before you restore. Restore is refused while a station process
is using the data directory. It checks that the archive was signed by this
station's key and verifies every ledger entry before it replaces anything. If a
restore is cut short, by a power loss for example, the station refuses to start
until you run the same restore again with `--force`.

Restore refuses to overwrite an existing station unless you add `--force`. It
restores everything, pairings included. The ledger resumes from the snapshot:
anything transacted after your last backup is gone. **Then [review who can
act](#after-a-restore).** Until you do, members are held out and nothing
settles.

The archive does not hold the key-recovery package, so run
`station recovery setup` again after a restore. An archive made before
7 December 2026 is unsigned. It still restores with the passphrase, with a
warning.

Phones notice a restored station by themselves. See
[After you restore the station](keeping-phones-in-sync.md#after-you-restore-the-station).

### After a restore

**A restored station takes nothing from members until you confirm who can act.**
A backup holds nothing that happened after it was made. A phone you unpaired
since then is paired again, and a key you retired or revoked is enrolled again, a
stolen one included. So the station refuses phones, radio, text message, and
carried deliveries until you confirm. Meanwhile:

- A phone sees a busy station. It keeps its pairing and tries again.
- `rrn wallet` says `station returned HTTP 503: station unavailable` when it
  sends. It can still sign, and keeps what it signed.
- `rrn paper ingest` says `not ingested: this station was restored from a
  backup`. Keep the sheets, and take them in afterwards.
- **No money moves.** No payment settles, no dispute closes and no regular
  service is charged. No provider can end a service either.
- `rrn status` opens with a warning, and `station status` says
  `restore review:  PENDING, members are refused and nothing settles`.

**Do not take longer than you need.** Votes, disputes already in the backup,
and payments waiting for a yes keep their own time limits while members are held
out and cannot act. A vote that closes meanwhile is counted, and a measure that
passed takes effect.

The restore prints the time of the newest record in the backup, and every key
that is paired or enrolled, with its role and when it was last seen. If it
replaced station files that it could still read (`--force` over the old data
directory), it marks the keys those files had shut out and prints the commands.
It also marks a key you had paired [for its money
only](pair-phones-and-wallets.md#commons-left-on-a-retired-key) that the restore
would bring back with a full pairing. Where the only mark is that you had
unpaired a key, it also says since when the key is paired here: if you let it
back in yourself after you last shut it out, leave it.

**A new machine marks nothing.** So keep a note, **away from the station**, of
every key you unpair, retire or revoke, with the date.

With the encrypted profile on new hardware, follow [its own
steps](encrypted-at-rest.md#recover-onto-new-hardware) instead of steps 1 and 2.
Steps 3 and 4 below still apply: shut the keys out before you confirm. There you
confirm last, so members' time to contest a payment starts once the station is
set up. Then tell every member, as below.

1. [Restore](#restore). Then read `config.toml`, which the restore puts back from
   the archive. If an address or a [settlement
   window](run-a-station.md#longer-settlement-windows) changed since, set it now.
2. Start the station. On Linux that is `sudo systemctl start rrn-station` from
   your own shell. On a new machine, or if the passphrase changed, follow
   [Surviving reboots](run-a-station.md#surviving-reboots) instead. Members stay
   held out.
3. In the station shell, for each key you had shut out, unpair it. If you had
   ended it, end it the same way again. Then confirm:

   ```sh
   station restore-review                     # the list again, at any time
   station unpair <rrn1-addr>
   station enroll <rrn1-addr> --retire-key    # or --revoke-fake
   station restore-review --confirm           # shows the list, asks, lets members in
   ```

4. **Before you answer, check two things.** A key with no mark may still be one
   you shut out, so check the list against your note. And windows are counted
   from the moment you confirm, by this machine's clock. Compare the time the
   command prints with a watch or phone you trust, warning or not. If the machine
   is wrong, [set the clock](run-a-station.md#keep-the-clock-right) first. If it
   is right and the command still warns that the clock is behind the newest
   record, that record was written while the clock was fast. Leave the clock
   alone and confirm.

A member who joined after the backup pairs again, and is let in once you confirm.

#### What starts again when you confirm

- **Every payment still waiting to settle gets its whole window again**, to
  settle and to be contested: 24 hours, or 48 for a larger one, or your [longer
  times](run-a-station.md#longer-settlement-windows).
- **Regular services are charged again one Tier 1 window later**, which is 24
  hours unless your community set longer. Until then no provider can end one.

`station status` then says `restore review:  confirmed`, with the time.

Some things do not start again:

- **A dispute that was already in the backup keeps its own time limits.** The
  list names those whose time has run out, and whether each payment goes through
  or is cancelled. They close as soon as you confirm. Note them and tell those
  members. The two can agree a payment back.
- A payment that nobody had accepted keeps its own expiry date.
- A payment or request that is in the backup, and that a member answered
  afterwards, waits for an answer again, until its own expiry date. They answer it again: yes, no, or
  take-back.
- A regular service ended after the backup runs again. It is charged for every
  period up to the new ending, and the provider has to pay back those after the
  first ending. The station does not do it.
- A vote whose time ran out is counted on the ballots in the backup. An
  emergency measure still expires on its date.

#### Tell every member

Nothing in the app says that the station was restored. Tell every member
**before you confirm if you can, and the same day at the latest**: that you
restored, when you confirm, and the date of the backup, which the list prints.
Someone who has to answer or contest a payment, or end a service again, may
have 24 hours or less. Send them to [After the station is
restored](../members/when-the-network-is-down.md#after-the-station-is-restored).

## Key recovery

A backup you cannot decrypt is a paperweight, and the archive is rightly
encrypted under the passphrase. So the station also supports **social key
recovery**: its key is split into shards sealed to trusted members' phones. A
threshold of them, cooperating in person, can reconstruct the key, which also
unlocks any backup archive, passphrase or no passphrase.

**Only the app can hold a piece.** The command-line wallet cannot, and no
version of the app is published yet. Until one is, this cannot be set up, so
guard the passphrase.

**Arm it** as soon as you have a few members with the app whom you trust:

```sh
station recovery setup \
  --threshold 3 \
  --holder <alice-rrn1-address> \
  --holder <bob-rrn1-address> \
  --holder <carol-rrn1-address> \
  --holder <dan-rrn1-address> \
  --holder <erin-rrn1-address>
```

**3 of 5** is the sweet spot for a small community: no single holder or pair
can act alone, and losing one or two does not sink you. Holders must be paired
members. Pick people unlikely to leave together.

The command prints a **QR code per holder**. Each holder scans theirs, in
person, in the app under **Settings → Shards you hold**, checks the address
shown is your station's, and taps **Keep this piece**. The shard sits on
their phone doing nothing, possibly for years. If a holder leaves, re-run
setup with a new roster. A re-run splits the same key again, and old and new
shards do not add up together. **Old shards still work among themselves.**
Enough former holders, together, can still rebuild the station's key, and
nobody can take a shard back. Ask anyone you remove to forget theirs.

```sh
station recovery status              # the current roster
station recovery show-shard <addr>   # re-display one holder's QR
```

On a Linux station, unless you use the encrypted profile, look first in
`/etc/railroad/passphrase` (`sudo cat`) if the passphrase is only forgotten.
Before you run either command below, stop the service. After the first, store
the new passphrase and start the service, as in [Surviving
reboots](run-a-station.md#surviving-reboots); with the encrypted profile, keep
the passphrase off that disk. The second is a restore, so members are held out
until you [review who can act](#after-a-restore). It does not adopt the old
settings. It writes them to `config.toml.restored` in the data directory, and a
new machine would run with the defaults, the default settlement windows
included. Before you start the station, `cp config.toml.restored config.toml`
there and check it.

**Use it** the day the passphrase is gone. Gather a threshold of holders in
one room:

```sh
station recovery restore                          # passphrase lost, data dir intact
station recovery restore --from-backup <archive>  # machine AND passphrase lost
```

The command prints a **request QR** and a 16-character **ceremony
fingerprint** (`XXXX-XXXX-XXXX-XXXX`). Each holder opens **Shards you hold →
Help someone recover**, scans it, checks the station address shown is really
yours and that all four groups of the fingerprint match yours, unlocks with
their own passphrase, and their phone shows a **response QR**. Scan each response and paste the `rrnrecover-resp:…` lines into the
waiting command. Then press Enter on an empty line. With enough good responses
in, you choose a new passphrase and the station is yours again. **Take a fresh
backup immediately**: the old archives still answer only to the old key
wrapping.

**Gather one or two holders more than the threshold.** A wrong or outdated
response does not stop the recovery, as long as a threshold of good ones are in.
The station names each response it did not use. That means a holder's piece is
out of date or wrong, so run `station recovery setup` again.

## The disaster table

| What happened | What saves you | Prepared by |
| --- | --- | --- |
| Station machine dies | `station restore <archive>` on a new machine, then [the review](#after-a-restore) | Backups |
| Passphrase lost, machine fine | `station recovery restore` | Key recovery |
| Machine dies **and** passphrase lost | `station recovery restore --from-backup <archive>`, then the review | Both |
| A member loses their phone | They rebuild their key on a new device from their recovery circle (**Recover an existing identity** in the app, or `rrn wallet recover` on a laptop), or restore their wallet export | Each member, in-app |
| A member's phone or laptop is stolen | `station unpair <addr>` **first**. The member recovers and re-pairs only if [nobody else can open the stolen wallet](pair-phones-and-wallets.md#when-a-phone-is-lost-or-a-member-leaves). Otherwise, retire the key (next row). | Nothing to prepare |
| A member cannot get their key back, or someone else can open it | `station unpair <addr>`, then [`station enroll <addr> --retire-key`](pair-phones-and-wallets.md#when-a-phone-is-lost-or-a-member-leaves), and pair the new key | Nothing to prepare |

The first three rows protect the community. The last three protect a member,
which is why nudging everyone through the recovery circle and the export in
[Back up and recover your keys](../members/keep-your-keys-safe.md) is operator
work too. Order matters when a phone was stolen: the thief holds the same key,
so unpair first. Recovery brings back that same key, and pairing it again lets
a thief who can open the old copy back in ([what to
do](pair-phones-and-wallets.md#when-a-phone-is-lost-or-a-member-leaves)). The
member's reconstruction runs on their own device and never touches the
station; every holder confirms the ceremony fingerprint out loud before
contributing.

## Seizure resistance

For communities under surveillance pressure there is an optional **encrypted
at-rest profile** on Linux: the wallet and ledger live inside an encrypted
volume whose key is itself split among member-held shards, and the station
cannot boot without a quorum of holders present. It is one-way, needs
practice, and changes what a backup contains. See
[Encrypted at rest](encrypted-at-rest.md).
