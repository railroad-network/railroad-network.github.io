# What an operator does

The **operator** keeps the community's station running. The station is an
ordinary computer, often a Raspberry Pi, that holds the community's ledger and
is the one thing that writes to it. Phones talk to it over the local network.
If it is down, members with a laptop wallet can keep signing, but nothing
settles until it is back, and every time limit keeps running.

The job in one sentence: **keep it running, keep it backed up, and keep the
pairing ceremony honest.**

## What you need

| Thing | Details |
| --- | --- |
| A machine | Any always-on Linux or macOS box: a Raspberry Pi 4 or 5 with a 64-bit OS and 4 GB or more of RAM, a spare laptop, a mini-PC. It [must not sleep](run-a-station.md#the-station-must-not-sleep). |
| A network | A Wi-Fi network all members' phones can join. Give the station a fixed address on it if you can. |
| The software | Built from source, once. Ten to thirty minutes. |
| Two safe places | For the passphrase, away from the backup copies. A fireproof folder at home plus a sealed envelope with a trusted member. |
| A second place for backups | A USB stick or another machine, for the [nightly copies](backups-and-key-recovery.md#name-a-second-place). |

## The pages

1. [Run a station](run-a-station.md): build, initialize, configure, run,
   survive reboots.
2. [Pair phones and wallets](pair-phones-and-wallets.md): the in-person
   ceremony that is the actual security boundary.
3. [Backups and key recovery](backups-and-key-recovery.md): the fifteen
   minutes that save the community.
4. [Encrypted at rest](encrypted-at-rest.md): the seizure-resistant profile,
   Linux only, and the boot ceremony it costs.
5. [The courier desk](courier-desk.md): ingesting paper, printing receipts
   and cards.
6. [Radio and text message](radio-and-sms.md): the Reticulum sidecar, LoRa
   bring-up, and where SMS stops today.
7. [Keeping phones in sync](keeping-phones-in-sync.md): the per-vendor
   battery traps and the ten-minute drill.
8. [Troubleshooting](troubleshooting.md): symptom, cause, fix.

The exact values every setting takes are in
[Configuration](../reference/configuration.md). The source runbooks these
pages are drawn from live in the `station` repo and go into more detail:
[Setting up a Railroad Network community](https://github.com/railroad-network/station/blob/main/docs/community-setup.md),
[Keeping phones in sync when the app is closed](https://github.com/railroad-network/station/blob/main/docs/background-reliability.md),
and [Bringing up a LoRa radio link](https://github.com/railroad-network/station/blob/main/docs/lora-radio-bringup.md).

## Before a pilot

Go through the app on real phones with the [first test on real
phones](https://github.com/railroad-network/mobile/blob/main/docs/first-phone-test.md).
**Nobody has done it yet.** [What it
needs](../organizers/index.md#before-a-pilot) is on the organizers'
page.

## Honest warnings

- **Research-stage software.** No independent audit. Play stakes only.
- **One station, one network.** No federation and no relaying over the
  internet yet. Your community is one station plus the phones that can reach
  it.
- **Phone traffic is plain HTTP, on purpose.** Every message is encrypted and
  signed end to end, so the transport needs no TLS. The security ceremony that
  matters is the pairing-code comparison. Take it seriously.
- **Android only, sideloaded.** You hand members a signed installer file.
- **The phone app is online-only for signing.** Members with the app need the
  station reachable to send, accept, say no, vote, or contest. The offline
  outbox, certificates, and paper export ship today in the command-line wallet;
  plan your outage drill around laptops and paper.
