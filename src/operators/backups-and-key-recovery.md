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

Because the archive is encrypted it is safe to copy anywhere: a USB stick in a
drawer, another machine, a cloud drive. What is not safe is keeping the only
copy on the station itself.

A pilot-grade routine:

- **Weekly**, and before any software upgrade, run a backup and copy it off
  the machine.
- **Keep the last three or four**, not just the newest.
- **Rehearse the restore once, early**, into a scratch directory, so you know
  it works and the passphrase does too:

  ```sh
  station restore station-backup-<timestamp>.rrnbak --data-dir /tmp/restore-drill
  rm -rf /tmp/restore-drill
  ```

To restore for real after losing a machine: build and install the software on
the new machine. On Linux, stop the service if it runs, and put the archive
where `railroad` can read it, from your own shell:

```sh
sudo systemctl stop rrn-station
sudo install -o railroad -g railroad -m 600 <archive> /var/lib/railroad/
sudo -iu railroad
```

Then:

```sh
station restore <archive>
```

**Do not start it yet.** A restore brings back keys that you have ended. Go to
[After a restore](#after-a-restore), which starts the station with members shut
out.

Stop the station before you restore. Restore is refused while a station process
is using the data directory. It checks that the archive was signed by this
station's key and verifies every ledger entry before it replaces anything. If a
restore is cut short, by a power loss for example, the station refuses to start
until you run the same restore again with `--force`.

Restore refuses to overwrite an existing station unless you add `--force`. It
restores everything, pairings included, so members' phones simply resume, and
so do [phones and keys you have removed since](#after-a-restore). The ledger
resumes from the snapshot: anything transacted after your last backup is gone.
That is why the routine is weekly.

**A dispute raised after that backup is lost too, and the payment it froze can
then settle**, about 30 seconds after the station starts if its window has
passed. Tell members to check after a restore and to raise the dispute again
while the window is still open, because once the payment has settled only a
payment back undoes it.

The archive does not hold the key-recovery package, so run
`station recovery setup` again after a restore. An archive made before
7 December 2026 is unsigned. It still restores with the passphrase, with a
warning.

Phones notice a restored station by themselves. See
[After you restore the station](keeping-phones-in-sync.md#after-you-restore-the-station).

### After a restore

**A restore brings back keys that you ended after the backup was made.** Their
phones are paired again and their keys enrolled again, a stolen one included,
and it can pay at once. Pairings and enrollments made after the backup are gone.

So keep a note, **away from the station**, of every key you unpair, retire or
revoke, with the date. The restored station does not remember them.

End them again before members connect. These commands need the station running,
so start it where members cannot reach it:

1. Restore first. `station restore` can put back the `config.toml` from the
   backup, so edit the file **after** it: copy over anything you need, then set
   `[mobile] listen = "127.0.0.1:7500"`, and `[sidecar] enabled = false` if you
   use a radio. Take in no sheets yet.
2. With the Linux service stopped, `station run` in the station shell.
3. In a second station shell, for each key in your note, unpair it, then end it
   the same way as before:

   ```sh
   station unpair <rrn1-addr>
   station enroll <rrn1-addr> --retire-key     # or --revoke-fake
   ```

4. Stop that `station run` (Ctrl-C) and put `listen` and the radio setting
   back. Start the station again. On Linux that is `sudo systemctl start
   rrn-station` from your own shell. On a new machine, or if the passphrase
   changed, follow [Surviving reboots](run-a-station.md#surviving-reboots)
   instead, which stores the passphrase and enables the service.
   Pair again anyone who joined after the backup.

**Regular services come back too.** A contract ended after the backup is running
again, and the station charges the periods since. Tell members to check theirs
and end them again. A charge cannot be contested, so a wrong one is put right
only by a payment back.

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
the passphrase off that disk. The second is a restore, so **do not start the
station**: follow [After a restore](#after-a-restore). It does not adopt the old
settings. It writes them to `config.toml.restored` in the data directory, and a
new machine would start with the defaults, open to members. Before you start
anything, `cp config.toml.restored config.toml` there and edit it.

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
| Station machine dies | `station restore <archive>` on a new machine | Backups |
| Passphrase lost, machine fine | `station recovery restore` | Key recovery |
| Machine dies **and** passphrase lost | `station recovery restore --from-backup <archive>` | Both |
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
