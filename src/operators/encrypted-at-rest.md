# Encrypted at rest

By default a station keeps its database in the clear. Only the station's own
key is encrypted, under the passphrase you typed at `station init`. A
powered-off station that is seized or imaged therefore hands over the whole
community: every balance, every memo, and who vouched for whom.

For communities that face that threat there is an optional **encrypted at-rest
profile**. The ledger, the station's wallet, the paired-phones list, the search
index, and the radio identity all live inside an encrypted container whose key
is **held by members, not stored on the machine**. Powered off, the station is
an encrypted brick: no key on disk, no list of who holds the pieces.

This page is the operator's walkthrough. The design and its trade-offs are
locked in
[ADR-0024](https://github.com/railroad-network/station/blob/main/docs/adr/0024-station-at-rest-encryption-key-ceremony.md).

## What it protects, and what it does not

**Protected:** a station that is off, or whose storage is copied while off. The
container has no key slot at all. The key is rebuilt, each time, from shards
held by a quorum of members, and it lives only in kernel memory while the
station runs.

**Not protected:** a station seized **while running**. The volume is mounted
and the key is in memory. Live imaging or a cold-boot attack can recover it.
The defenses there are physical: custody of the machine, a tamper-evident
enclosure, and a fast rebuild on new hardware from your backups. The profile
does not claim to defend a running node.

Also not protected: anything the host leaks around the container. Swap, crash
dumps, and logs written to a plaintext partition can carry pieces of the key or
of the ledger. The hardening steps below are not optional.

## The trade you are choosing

Every loss of power makes the station a locked brick until enough key holders
gather to run an unlock ceremony. A blackout, a tripped breaker, an unplugged
cable, a reboot for an update: each one needs a ceremony. Where holders share a
building that is minutes. Where they are dispersed it can mean a scheduled
meetup, and days of downtime. During that time only members with a laptop
wallet can keep signing, nothing settles, and every time limit keeps running: a
payment can lose its chance to be contested.

So:

- **A UPS is close to mandatory.** It turns brownouts and blips, the common
  cause of downtime, into non-events, and shuts the station down cleanly when
  the battery runs low.
- **There is no operator-passphrase shortcut.** A passphrase one person knows
  is exactly what coercion extracts. The member-held quorum exists to remove
  that single seizable human. If you want a single-operator unlock, you want
  the plaintext profile. Use it honestly.
- **Linux only.** The profile uses the kernel's own disk encryption. A station
  configured for it on macOS refuses to start rather than quietly serving
  plaintext.

## What has been run

The project's automated tests type the
[runbook](https://github.com/railroad-network/station/blob/main/docs/community-setup.md#44-seizure-resistance--the-encrypted-profile-optional-linux)'s
main commands on a real encrypted volume on Linux. They turn the profile on,
unlock, rotate onto a new container, and recover from an archive. A program
answers in place of the holders' phones, and stopping the services and closing
every volume stands in for a reboot. The recovery was run into an emptied
directory on the same machine, not on new hardware.

**Not run:** a real reboot, a real phone, a USB stick, a Raspberry Pi, [moving
to a new card](#move-to-a-new-card), the host hardening, `station vmk refresh`,
`station recovery setup`, shutting out a key during a recovery, the nightly
backup's changes under this profile, starting the backup again afterwards, a
custom `state_dir`, and a rotation with a custom `container_path`, with a
changed threshold, or stopped part way.

## Before you turn it on

**Harden the host.** The encryption is only as good as the machine around it.

```sh
# Disable swap (or use encrypted swap) so key bytes and database pages never page out:
sudo swapoff -a          # and remove the swap entry from /etc/fstab

# Suppress core dumps so a crash cannot spill plaintext to disk:
echo 'kernel.core_pattern=|/bin/false' | sudo tee /etc/sysctl.d/50-no-cores.conf

# Keep logs off any plaintext partition (journald to volatile storage is fine).
```

**Give the station user a scoped privilege.** Provisioning and unlocking drive
the kernel's disk tools through `sudo` without a password. The daemon itself
stays unprivileged. The Linux install runs the station as `railroad`, so grant
that user exactly those tools and nothing else:

```
# /etc/sudoers.d/rrn-station  (edit with: visudo -f), for user "railroad":
railroad ALL=(root) NOPASSWD: /usr/sbin/cryptsetup, /usr/sbin/losetup, /bin/mount, \
    /bin/umount, /sbin/mkfs.ext4, /bin/chown
```

> **Warning.** Granting `mount`, `chown`, and `cryptsetup` to a user is close to
> root on that host. That is the price of a scripted, testable key ceremony. A
> community that wants a smaller privileged surface can run the ceremonies as
> root, interactively, instead of through a service account.

**Take a backup.** The migration is one-way. See
[Backups and key recovery](backups-and-key-recovery.md).

## Turn it on: the one-way migration

Every holder needs the app on a phone: the command-line wallet cannot hold a
piece. No version of the app is published yet, so until one is, you cannot turn
this on. When you can, stop the Linux service and the nightly backup first
(`sudo systemctl stop rrn-station rrn-backup.timer rrn-backup.service`). You need each key holder's `rrn1…` address. Holders read it from
their own app under Settings → Your address. Three of five is the usual shape, for the
same reasons as station key recovery: no single holder or pair can act alone,
and losing one or two does not sink you. Every holder must be present, with
their phone, for the whole command.

```sh
station backup --out /mnt/stick/before-encrypt.rrnbak   # removable media, never this disk

station encrypt-in-place \
    --holder rrn1<alice> --holder rrn1<bob> --holder rrn1<carol> \
    --holder rrn1<dave>  --holder rrn1<erin> \
    --threshold 3
```

Put the backup on a [mounted USB stick](run-a-station.md#1-build-the-software):
a copy on this disk would open with the passphrase stored beside it.
`encrypt-in-place` asks for a **new** passphrase, different from the old one.
Write it down. Backups made before the switch still open only with the old one.
A restore of one brings the old passphrase back. Once your first backup after the
switch has restored in a [rehearsal](#rehearse-a-restore-in-memory), destroy the
old ones: this one, `/var/lib/railroad/backups`, and the nightly copies at the
second place.

A [restore that still waits to be
reviewed](backups-and-key-recovery.md#after-a-restore) moves into the volume
with the ledger, and members stay held out until you confirm it.

The command provisions the container, moves the wallet and ledger inside,
splits the volume key three-of-five, prints **one QR code per holder** and the
volume key's address, and waits. Nothing has switched yet: the station is
still on the plaintext profile.

Have each holder scan their QR **in person**, in the app under Settings →
**Shards you hold**, and tap **Keep this piece** after they check the address
against the one the command printed. Their phone stores it as an ordinary
recovery shard. It
reads as "a shard for `rrn1…`", naming the volume key's address rather than
the station's. That is expected.

When every holder confirms the shard is stored, type the last 6 characters of
the volume key's address. Only then does the station switch to the encrypted
profile and erase the plaintext files. From that moment the holders' shards
are the only way to unlock it, so do not type the characters early. The volume
is left unlocked so you can `station run` straight away.

If a holder is missing or a scan fails, press **Ctrl-D** instead. The station
stays on the plaintext profile with its wallet and ledger unchanged, the
half-built container is removed, and the QR codes already shown become
useless. (If a shell or process still holds the volume open, the container
stays; `station status` then prints the teardown.) Rerun the command when
everyone is there.

> **Warning.** Ctrl-D is the only clean way out. If the command stops before
> you confirm (Ctrl-C, a crash, a power loss), the plaintext station is still
> intact, but the half-built container stays beside it. `station status`,
> `station run`, and a rerun of `encrypt-in-place` then refuse until you run the
> teardown that `station status` prints. While the prompt is still waiting,
> `station status` in another terminal prints that same teardown: do not follow
> it then. Answer the prompt or press Ctrl-D.

The holder set is deliberately **not** written to the configuration file. A
seized card must not carry a list of whom to pressure. The authoritative record
of who holds a shard lives inside the container and is readable only once it is
unlocked, with `station vmk status`.

**Then destroy the old media.** The migration securely erases the plaintext
files it moved, but secure erase is unreliable on SD cards and other flash: old
blocks can survive wear levelling. For a real threat model, physically destroy
the card the station ran on before the migration, but only after you have
[moved the station to a new card](#move-to-a-new-card).

## Every boot from now on: the unlock ceremony

After any power loss the station will not start until a quorum of holders
help.

```sh
station status          # "state volume: LOCKED (not mounted)"
station unlock          # prints a request QR and a 16-character fingerprint
exit                    # leave the station shell, then start the service:
sudo systemctl reset-failed rrn-station && sudo systemctl start rrn-station
```

If you run the station by hand, `station run` instead of the last two lines.
The service can start only once its passphrase has moved inside the volume: see
[Running under systemd](#running-under-systemd) before you rely on it.

The ceremony, step by step:

1. `station unlock` shows a **request QR** and a **ceremony fingerprint**,
   sixteen characters in four groups, such as `E26N-ZE0W-1TX8-Z4KF`.
2. **Read all four groups aloud** to each holder, in person or over a voice
   call. Never send the code in a message alongside the request: whoever could
   swap the request could swap the code too.
3. Each holder opens Settings → Shards you hold → **Help someone recover**,
   scans the request, and compares the fingerprint their phone shows with the
   one you read, all sixteen characters. **Only if they match** do they enter
   their passphrase and show you the response QR.
4. Scan each response and paste the `rrnrecover-resp:…` lines into the waiting
   command, then press Enter on an empty line. When enough good ones are in,
   the volume mounts. If they are not, the command keeps what you pasted and
   asks for more. A wrong response is named and left out, so ask one holder
   more than the threshold.

The fingerprint is the whole safety check. Before the volume is unlocked the
station has no key of its own, so the request cannot be signed. Someone who
copied the machine and ran their own ceremony would show a **different**
fingerprint, and the holders would catch it. If a holder's fingerprint does
not match yours, **stop**. Someone else is running a ceremony against your
holders. It is the same code every recovery ceremony uses, computed by one
function that the app and the station share; the algorithm is pinned in the
[ceremony fingerprint spec](https://github.com/railroad-network/station/blob/main/docs/spec/vmk-boot-ceremony.md).

> **Tip.** Holders can answer remotely if they must. A response is sealed to
> this one ceremony and is useless to anyone else. What cannot be skipped is
> the fingerprint comparison, read back by voice, which is the only thing
> telling a remote holder that the request really came from you.

### Running under systemd

Under the encrypted profile `station run` exits until the volume is unlocked, so
after a reboot the service tries a few times and gives up. That is expected:
unlock is a deliberate human step, and the ceremony ends by starting the
service.

The service reads the passphrase from `/etc/railroad/passphrase`, which must not
stay on this disk. The runbook's [encrypted
profile](https://github.com/railroad-network/station/blob/main/docs/community-setup.md#44-seizure-resistance--the-encrypted-profile-optional-linux)
section says how to move it inside the volume, or to type it after each unlock.

The [nightly backup](backups-and-key-recovery.md#the-nightly-backup-on-linux)
needs the same change, with `sudo systemctl edit rrn-backup`. Its local copies
cannot go on the root filesystem, and should not share the volume with the
ledger: add a line `RRN_BACKUP_DIR=/mnt/stick/backups` to
`/etc/railroad/backup.conf`, naming a separate drive. `RRN_BACKUP_COPY_TO` must
then name a different drive or another machine, or be removed. Then run
`sudo systemctl start rrn-backup.timer`. The backup fails while the volume is
locked. The SSH key for a second machine stays outside the volume, so whoever
takes the station can read or delete the copies in that account.

## Rotating holders

When a relationship changes, re-split the key to a new set. The volume must be
unlocked first.

```sh
station vmk status                                   # current holders, K of N
station vmk refresh --holder … --holder … --threshold 3
```

A refresh gives every holder a brand-new shard, and old and new shards cannot
be mixed: a leftover old shard is useless next to the new ones. It does **not**
change the underlying volume key, though. A full quorum of the *former*
holders, acting together, could still rebuild it.

To lock former holders out completely, rotate onto a **new** container.
`encrypt-in-place` refuses a station that is already encrypted, so a rotation
migrates a copy of the open volume. Nothing is restored from a backup, so no
member's time to contest a payment starts again, and the station's key-recovery
setup comes across.

Type the commands from the runbook, under **Rotating who holds keys** in its
[encrypted profile](https://github.com/railroad-network/station/blob/main/docs/community-setup.md#44-seizure-resistance--the-encrypted-profile-optional-linux)
section. Hold on to these while you do:

- Stop the station, the backup timer and the backup service first.
- Do not start the station between the copy and the move. If you stop, remove
  the copy as the runbook shows, and begin again from the top.
- Copy with the runbook's `find` line and nothing wider. A copy of the whole
  folder would put the passphrase file on the unencrypted disk.
- Lock both volumes with `sudo reboot` before you move a directory. Moving one
  while its volume is open can write the ledger to the disk unencrypted.
- When the station runs on the new container, delete the old directory. Until
  then the former holders can still open it.
- The commands assume the default paths and the same threshold. The runbook
  says what to change otherwise.
- The new container asks for a new passphrase. Earlier archives open only with
  the old one, so keep it until a backup made after the rotation has restored
  in a [rehearsal](#rehearse-a-restore-in-memory).

This changes the volume's key only. Former holders who also hold [key
recovery](backups-and-key-recovery.md#key-recovery) pieces can still open a
backup.

The copy wrote the ledger to this disk in the clear before it was encrypted.
**Do not destroy the disk while the station is on it.** [Move the station to a
new card](#move-to-a-new-card) first.

## Move to a new card

Do this to be rid of a disk that once held the ledger unencrypted. **Nobody has
run these steps.**

1. Install the software on the new card, and do everything under [Before you turn
   it on](#before-you-turn-it-on) except the backup.
2. On the old card, lock the volume with `sudo reboot`.
3. Copy the data directory to the same path on the new card with `sudo cp -a`.
   Copy it only while the volume is locked.
4. On the new card, give the copy to the station's account: `sudo chown -R
   railroad <data-dir>`.
5. Run [the unlock ceremony](#every-boot-from-now-on-the-unlock-ceremony) there.
   Then point the service at the passphrase inside the volume, [name a second
   place](backups-and-key-recovery.md#name-a-second-place) again, and make the
   backup changes, both as in [Running under systemd](#running-under-systemd).
   A new card has nothing enabled, so run
   `sudo systemctl enable --now rrn-station rrn-backup.timer`, check that the
   station starts, then run the backup once and look.
6. Only then physically destroy the old disk.

## Backups under this profile

`station backup` still works while the station is serving, and the archive
still covers everything inside the container: ledger, wallet, pairings. It does
**not** cover the unencrypted boot directory's `config.toml`, which holds your
listen addresses, timers, and radio settings. Keep a copy of `config.toml`
alongside your backups, or expect to re-enter that configuration when you
restore onto fresh hardware. The keys are documented in the
[configuration reference](../reference/configuration.md).

Write archives to separate removable or off-node media. `station backup`
refuses an `--out` path on the boot directory's filesystem or the root
filesystem, but it does not detect another partition of the same card or disk
(for example the FAT `/boot/firmware` partition), or a btrfs subvolume, which
has a device number of its own.

### Rehearse a restore in memory

A restore into a new directory is not encrypted. Do not rehearse on this
machine's disk, `/tmp` included. With swap off, use memory:

```sh
station restore <archive> --data-dir /dev/shm/restore-drill
rm -rf /dev/shm/restore-drill
```

### Recover onto new hardware

This is a manual sequence. The archive holds no `config.toml`, and until
`encrypt-in-place` the ledger sits on the new disk unencrypted, where erasing
flash is unreliable.

Have every holder with you, with their phone, before you restore. Install the
software and do everything under
[Before you turn it on](#before-you-turn-it-on) except the backup. Then
[mount the stick](run-a-station.md#1-build-the-software) that holds the archive
and your saved `config.toml`, and restore from it. Do not copy the archive to
this disk. Type the commands from the runbook, under
**Recovering onto new hardware** in its
[encrypted profile](https://github.com/railroad-network/station/blob/main/docs/community-setup.md#44-seizure-resistance--the-encrypted-profile-optional-linux)
section. The order is:

1. Restore the archive.
2. Copy your saved configuration with the runbook's `awk` line, which leaves out
   the `[storage]` sections. With them, the station looks for a locked volume
   that does not exist yet.
3. Run `station encrypt-in-place` with your holders. The restore's review moves
   into the new volume, so members stay held out. It asks for a new passphrase:
   keep the old one for your earlier archives.
4. Store the passphrase inside the volume and point the service at it. [Name a
   second place](backups-and-key-recovery.md#name-a-second-place) again, and
   only then make the backup changes under [Running under
   systemd](#running-under-systemd): naming it rewrites `backup.conf`. Run
   `sudo systemctl enable --now rrn-station rrn-backup.timer`, then run the
   backup once and look.
5. Only now do steps 3 and 4 of [After a
   restore](backups-and-key-recovery.md#after-a-restore): shut out each key in
   your note, then confirm. Members' time to contest a payment runs from this
   moment.
6. Run `station recovery setup` again. A backup does not hold the station's
   key-recovery package.

## The drills

Two things only work if practised, and neither failure is cryptographic. The
failure is three holders who cannot be found, or who have never scanned a
request before.

| Drill | How often | Command |
| --- | --- | --- |
| The unlock ceremony, with the real holders | After arming, after every holder change, at least twice a year | `station unlock` |
| The community-continues path: restore from backup on fresh storage | Quarterly, and before any upgrade | `scripts/drill-seizure-recovery.sh --profile plaintext` |
| The brick property: a closed container leaks nothing | Before arming, and after each software update | `scripts/drill-seizure-recovery.sh --profile encrypted` |
| The UPS | Monthly: pull the mains, confirm a clean shutdown on low battery | none |

The `encrypted` drill plants a marker inside the volume, closes it, and proves
the marker appears nowhere in the container bytes or the boot directory, that
the holder set is absent from the boot directory, and that the container has
zero key slots. The `plaintext` drill runs on any machine and rehearses the
restore path end to end. Both scripts ship in the `station` repo.

Run the two scripts from a copy of the `station` repository, on a machine set up
to build it. The encrypted one needs Linux and `sudo` without a password for any
command, which the station account's narrow rule does not give. Both test the
software on a throwaway station of their own, not your container.

Practising the ceremony is part of the community's
[outage drill](../organizers/outage-drill.md).
