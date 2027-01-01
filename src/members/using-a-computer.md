# Using a computer instead of a phone

Not everyone has an Android phone. A member with a laptop or desktop can hold
their own key with the **command-line wallet**, `rrn wallet`, and take part in
the community from a terminal. It is the same identity model as the phone: the
key is created on your machine and never leaves it, the station records what
you sign, and nobody can act as you without it.

> **Today this is also the most capable member device when the network is
> down.** The command-line wallet can sign payments with no station in reach,
> keep them in an outbox, print them as QR sheets for a courier, and spend
> against a headroom certificate. The phone app cannot do any of that yet: it
> needs the station reachable to send or confirm a payment. See
> [When the network is down](when-the-network-is-down.md).

## Who this is for

- A member without a smartphone, or with an iPhone (which the app does not
  support for pilots).
- A member who wants a second, offline-capable identity on a laptop. Note that
  this is a *separate* identity from a phone wallet; one key must live on
  exactly one device (below).
- Anyone who wants to rehearse the paper path before the storm.

You need to be comfortable typing commands and reading their output. Every
command is short, and `rrn wallet <command> --help` explains each one.

## Install

`rrn` is the same program the operator uses at the station console. Either the
operator hands you a copy of the binary, or you build it yourself from the
[`station`](https://github.com/railroad-network/station) repo with the Rust
toolchain from [rustup.rs](https://rustup.rs):

```sh
git clone https://github.com/railroad-network/station.git
cd station
cargo build --release -p rrn-cli
sudo cp target/release/rrn /usr/local/bin/
```

Linux and macOS are supported.

## Two settings before you start

The wallet takes its passphrase from the environment or from a hidden prompt.
It never accepts it on the command line, where it would land in your shell
history. It refuses a passphrase shorter than 8 characters.

By default, leave the passphrase unset and the wallet asks for it when it needs
it, with the typing hidden. To supply it from a script, read it without echo
first, then export it as a separate step:

```sh
read -rs RRN_WALLET_PASSPHRASE   # bash or zsh; type it, then press Enter
export RRN_WALLET_PASSPHRASE
```

Never type the passphrase into a command line or a file. The other setting is
where the wallet lives:

```sh
export RRN_WALLET_HOME=~/.railroad/wallet   # the default; set it to keep the wallet elsewhere
```

The wallet home directory holds your encrypted key file (`member.rrnwallet`),
a small database with your outbox and its cursors (`wallet.db`), and the
station pin. Treat the whole directory as your identity.

## Create the wallet, pinned to the station

Ask the operator for the station's `rrn1…` address, **in person**. The wallet
pins that address, and from then on every station-signed thing it accepts
(receipts, certificates, the pairing reply) is checked against the pin. That
hand-off is this path's security boundary, exactly as the pairing-code
comparison is for a phone. Read it off the operator's screen; do not accept it
over email.

```sh
rrn wallet init --station rrn1<the-station-address>
```

This prints your own new `rrn1…` address. Write it down; you will read it to
people who want to pay you or vouch for you.

## Pair, then sync

Pairing is the same short ceremony a phone goes through, over the same sealed
channel. Be on the station's network and next to the operator:

```sh
rrn wallet pair --url 192.168.4.1:7500     # the station's address and port, from the operator
```

The wallet prints a **10-character code** (`code: XXXXX-XXXXX`), new every
time you pair. The operator sees a code beside your address in their list of
pending requests. Compare them aloud. If they match, the operator types your
code to confirm and the wallet is paired. If they do not
match, stop: something on the network answered in the station's place.

Then:

```sh
rrn wallet sync
```

Sync pulls your nonce, the position of your outbox as the station knows it,
your balance, and any delivery receipts waiting for you. Run it whenever you
are back in range. **It is mandatory after any restore or recovery** (see
below), because a wallet that does not know how far its own history got would
sign a record the station reads as a forked identity.

## Everyday use

| You want to | Command |
| --- | --- |
| See your address, pairing, and how many records are pending | `rrn wallet status` (never unlocks the key) |
| Pay someone | `rrn wallet pay rrn1<receiver> 3.50 --memo "eggs"` |
| Confirm a payment addressed to you | `rrn wallet confirm <tx-id>` (offline: add `--from <voucher-or-bundle file>`) |
| Vote on a proposal | `rrn wallet vote <proposal-id> yes` (or `no`, `abstain`) |
| Contest a confirmed payment | `rrn wallet dispute <tx-id> --reason "…"` |
| Vouch for someone | `rrn wallet vouch rrn1<address> --statement "…" --stake <amount>` |
| Rule on an equivocation case you are seated on | `rrn wallet equivocation rule <case> confirm` (or `overturn`) |
| Your transactions, live from the station | `rrn wallet transactions` |
| Your local outbox and what happened to each record | `rrn wallet show` (add `--all` for history) |

`confirm` checks the payment before it signs. Online it fetches the payer's
signed proposal from the station; offline you give it the voucher or bundle the
payer handed you with `--from`. It then shows who pays whom. A **payment
request**, where *you* would pay, is refused unless you add `--accept-debit`,
so "confirm this id, I paid you" cannot trick you into signing a debit.

Every signing command chains the record into your **outbox**. Nothing reaches
the station until it is submitted or carried there, so the normal online rhythm
is: sign, then

```sh
rrn wallet submit
```

which bundles everything pending, sends it over the channel, and applies the
station's receipts in one go. `transactions` and `sync` read live, so they
need the station reachable. Vouching and equivocation rulings are **online
only**. You cannot queue them up offline.

Amounts are written in Commons (`3`, `3.5`, `3.50`). The debt floor, settlement
windows, and tiers work exactly as they do for a phone; see
[Pay and get paid](pay-and-get-paid.md).

## The offline loop

When the station is out of reach, sign anyway. A record signed today and
delivered next week is admitted next week; its settlement window starts when
it arrives.

```sh
# Sign. --carrier slow gives the record a two-week validity window instead of
# the normal 24 hours, so it survives a slow delivery.
rrn wallet pay rrn1<receiver> 4.00 --memo "firewood" --carrier slow

# Export what is pending, either as printable QR sheets ...
rrn wallet export qr --out ~/to-carry/
#   -> chunk_NN_of_MM.png, a captioned sheet.pdf, and bundle.txt (the raw lines)

# ... or as one raw file for a radio or USB stick.
rrn wallet export bundle --out ~/to-carry/
#   -> payload.bundle, for the operator's `rrn dtn push --bundle`
```

Hand the sheet or the file to a **courier**: anyone walking to the station. You
do not have to trust them with your money. Every record is signed by you and
re-checked by the station; a courier can lose or delay it, never alter it. They
can read it. Re-exporting and sending the same records twice is always safe.

At the station, the operator ingests the sheet at the
[courier desk](../operators/courier-desk.md) and prints your **delivery
receipts** for the return trip. When they reach you:

```sh
rrn wallet receipts apply --in ~/carried-back/receipts.txt
```

Each receipt says whether the record was admitted, was already known, or was
refused and why. Until a receipt arrives, the record stays pending in
`rrn wallet show`. A receipt is proof; the absence of one is not proof of
anything, so keep re-sending until it comes back. A refusal is not always the
end: see [When a payment is refused](#when-a-payment-is-refused).

If you come back into Wi-Fi range before the courier does, just run
`rrn wallet submit`: the station recognizes anything it already has.

## Headroom certificates

A receiver cannot see your balance, and offline no station checks the payment,
so they cannot know it will clear your debt floor. A **headroom
certificate** reserves part of your credit while you are still connected, so a
later offline payment against it is accepted on arrival. The idea is explained
in [When the network is down](when-the-network-is-down.md#before-the-storm-headroom-certificates).

```sh
rrn wallet cert request 10          # reserve 10 Commons of headroom (needs the station)
rrn wallet cert list                # what you hold, with caps and expiries
rrn wallet pay rrn1<receiver> 6.00 --cert <cert-id-or-prefix> --carrier slow \
    --voucher-out voucher.txt
rrn wallet cert return <cert-id>    # give back what you did not use (a chained record, carried like any other)
rrn wallet cert import --in card.txt   # load a certificate from an rrncert: line; its spend history is unknown, so return it, do not spend it
```

`--voucher-out` takes a file name. The wallet checks that it can write there
before it signs, so a folder, or another path it cannot write, fails with
nothing signed. To print the voucher, run
`rrn paper render --in voucher.txt --out sheets/`.

The voucher holds that one payment and the certificate, not your earlier
payments. It is not encrypted. The receiver needs an up-to-date wallet,
because an older one cannot read this voucher. Update your own wallet too: a
voucher written by an older one also carries your earlier payments on that
certificate, with their amounts and notes.

**Handing over the voucher is paying.** The receiver can deliver the payment
without you, and your time to dispute it starts when they do, even while you
are offline. If you lose this wallet, ask the receiver before you pay again.
[When the network is down](when-the-network-is-down.md#handing-over-a-voucher-is-paying)
says this in full.

The receiver checks the voucher offline, then confirms from it:

```sh
rrn paper show --in voucher.txt --station rrn1<station> --receiver rrn1<their own address>
rrn wallet confirm --from voucher.txt
rrn wallet submit
```

With no station in reach, export it for a courier instead of the last command.

Both `show` and `confirm` tell the receiver the certificate's limit, and that
you may have spent from it already. A receiver who accepts no more than the
limit from one certificate in all can lose no more than that to it.

For a payment against a certificate, `confirm --from` puts the payer's signed
payment in the receiver's outbox ahead of the confirmation. One delivery then
carries both, and the station admits one payment however many people deliver
it. Run that `confirm` right away. The records have to reach the station within
the certificate's validity plus the delivery grace (21 days from issue by
default). After the certificate has expired (7 days from issue by default),
`confirm --from` still accepts the voucher, even for the first time, and warns
that the station may refuse it. The receiver is not paid until a station receipt
says so. `rrn paper show` reports such a voucher as expired. If the receiver's
wallet says they have not been paid, they have not. If it says to show the
voucher to the operator, do that.
A payment without a certificate is not carried this way: it arrives only if the
payer delivers it.

A payment against a certificate takes no number in your sequence of records, so
delivering it early does not disturb your other payments.

Reserved headroom is idle headroom: a 10-Common certificate is 10 Commons you
cannot spend online until you return what you did not use. If you never return
it, the headroom stays reserved past its expiry, through the delivery grace
(14 days by default) and the clock-skew tolerance. Reserve before a market
day or a trip; return the remainder when you are back.

> **Never go past a certificate's limit.** Several payments from one
> certificate are fine while their total stays within it. Your wallet refuses
> to sign past the limit, or to sign a 16th payment. If a payment over the
> limit reaches the station anyway, the station refuses it and records provable
> equivocation: your standing drops to nothing and a jury case opens.

## When a payment is refused

`rrn wallet status` and `rrn wallet show` list each refused payment that the
station may still accept from another copy. Until the station settles it, the
wallet signs the same person only what cannot lead to paying twice:

| Refused | Still signed to that receiver | To settle it |
| --- | --- | --- |
| A payment without `--cert` | A payment without `--cert` that takes the same number. | `rrn wallet sync` |
| A payment with `--cert` | Nothing. | `rrn wallet submit` (or carry it again), then `rrn wallet sync` |
| Your confirmation of their payment request | That same confirmation again. | `rrn wallet sync` |

The `not signed` message says what you can do next. There is no override.

- A refused certificate payment or confirmation stays pending and is carried
  again. Do not sign it again, and do not pay it another way.
- A certificate payment is settled at the latest when the certificate can no
  longer be used, 21 days from its issue by default. The exception is a wallet
  that signed two different records at one position: the station keeps
  answering `outbox-fork`, and the block stays.
- `rrn wallet abandon` stops carrying a confirmation. It revokes nothing and
  does not lift the block.
- A confirmation refused as `outbox-fork` means another copy of your key signed
  at the same position, and the station records that against you. The wallet
  prints what to do: stop signing from more than one copy, run
  `rrn wallet sync`, then confirm again.
- A payment the station turns out to hold shows as `admitted after all`. Do not
  pay it again unless the line says it paid nothing.
- `sync` needs the wallet to be paired. A wallet that never paired keeps the
  block on anything only `sync` can settle.

The wallet cannot see every case. Ask the receiver before you pay again after
losing or restoring a wallet, while a second copy of it exists, while a payment
still shows as pending, or after you abandoned a confirmation of their request
that the station never answered. The rule is
[ADR-0041](https://github.com/railroad-network/station/blob/main/docs/adr/0041-a-certificate-backed-spend-takes-no-number.md).

## Back up the wallet

Back up with `rrn wallet backup`, into a new or empty folder outside the
wallet home. It needs no passphrase.

```sh
rrn wallet backup /Volumes/usb/rrn-wallet-backup
```

The backup holds the key file and a consistent copy of the outbox database.
A backup of the key file alone loses the chain, because the outbox, its
position, and any refused payment still on record live beside the key. Full-disk encryption on the laptop is your
responsibility: the key file is encrypted under your passphrase, but the
decrypted key is in memory while a command runs.

The backup is already marked restored, so a wallet restored from it signs
nothing until `rrn wallet sync` reaches the station. To restore, copy the
backup folder to the wallet home's path (`~/.railroad/wallet` by default), or
point `--home` at it, then sync:

```sh
cp -R /Volumes/usb/rrn-wallet-backup ~/.railroad/wallet   # the wallet home must not exist yet
rrn wallet sync                       # required before the wallet will sign anything
```

**After any restore, sync before signing.** This holds however you restore.
The wallet also notices a restore by itself. For each key it records the
latest outbox position on this machine in a small *guard* folder outside the
wallet home (`~/.local/state/rrn/wallet-guard` on Linux,
`~/Library/Application Support/rrn/wallet-guard` on macOS). A home restored,
copied, moved or rolled back no longer matches that record, and the wallet
refuses to sign until you sync. If the station has seen newer records from
your key than the restored copy holds, the wallet finds itself behind, stops,
and re-anchors at the next `sync`, so a restore can take two.

**Keep the guard folder out of your backups.** A guard restored together with
the home cannot catch that restore. On macOS the wallet excludes it from Time
Machine for you. It also puts a `CACHEDIR.TAG` file in the folder, which borg,
restic and GNU `tar` skip only when run with `--exclude-caches`. Turn that
option on, or exclude the folder by name in any other backup tool
(`$XDG_STATE_HOME/rrn/wallet-guard` when `XDG_STATE_HOME` is set on Linux).
Losing the guard costs you one `sync`. A whole-machine snapshot rolled back
with the guard in it still goes unnoticed, which is one reason the sync is
your step and not only the wallet's.

A restored wallet may not know about your latest payments. Ask the people you
paid before you pay them again.

Restore only once everything the old copy signed has reached the station.
Records still being carried on paper, radio or SMS are invisible to the station
and to the wallet. Certificates do not carry over a restore, because the backup
may not know what was spent against them. The restored wallet refuses to spend
against them, and returning one gives back nothing. A return from a wallet
that does not know the spends declares the whole cap spent. Returned or not,
the certificate keeps its cap reserved, and counts toward your certificate
limit (four by default), until its expiry plus the delivery grace (14 days by
default) and the clock-skew tolerance. A new certificate needs headroom and a
certificate slot that are still free.

If `sync` says the station has no record of your key and the restored copy has
nothing left to deliver, and nothing signed elsewhere with the key is still
being carried, run `rrn wallet sync --start-new-chain`. The same applies to a
key that has only ever been used on a phone. The chain then continues above the
positions this copy already used.

A wallet exported from the phone app restores the same way; see
[Back up and recover your keys](keep-your-keys-safe.md#restoring-from-an-export).

**One key, one device.** Do not copy a wallet directory to a second machine
and sign from both. Two records at the same outbox position are equivocation,
with the same consequence as an overspent certificate, and the software
cannot stop a determined member from doing it to themselves.

## Recover a lost key from your circle

If you set up a recovery circle on your phone and then lost the phone, you can
rebuild the key on a laptop. Gather at least three of your holders in person:

```sh
rrn wallet recover --station rrn1<the-station-address> --address rrn1<your-old-address>
```

The command prints a **request QR** and a 16-character **ceremony
fingerprint** (`XXXX-XXXX-XXXX-XXXX`). Read all four groups aloud; each holder
must see the same code on their screen before they answer, which is what stops
someone with a stolen request from tricking your holders. (Holders need app
version 1.1 or later; an older app shows a shorter code that will not match,
so they cannot confirm a laptop ceremony. See
[Keep your keys safe](keep-your-keys-safe.md).) Each holder scans the request in the app under **Shards you hold
→ Help someone recover** and shows you a response QR; paste each response line
into the waiting command. Then press Enter on an empty line, and the key is
rebuilt on your machine. Nothing touches the station.

Paste more than three responses if you can. One wrong or outdated piece does
not stop the recovery when at least three good ones are in. The wallet names
each response it did not use. Set up recovery again afterwards, because one of
those pieces is out of date or wrong.

The recovered wallet is treated as restored: it refuses to sign until
`rrn wallet sync` re-anchors it. If you recover over an existing wallet
directory, the old one is renamed aside rather than deleted. The full member-side story is in
[Back up and recover your keys](keep-your-keys-safe.md).

## Rule on an equivocation case

When two conflicting records signed by one member reach the station, the
station opens an equivocation case and seats three jurors. Two matching
ballots decide it. If you are seated, you rule from this wallet:

```sh
rrn wallet equivocation list                     # every case and where it stands
rrn wallet equivocation show <case>              # the evidence, the round, who holds a seat
rrn wallet equivocation rule <case> overturn     # or confirm
rrn wallet equivocation reseat <case>            # open the next round of a lapsed case
```

`confirm` means the evidence stands and so does the penalty. `overturn` lifts
the penalty. The station refuses a ballot from a wallet that holds no seat in
the current round and tells you so. If the round's window closes with no
majority, the case lapses and the penalty stays. Then any established member
other than the accused can open the next round with `reseat`. These commands
need the station reachable. [Disputes](../organizers/disputes.md#equivocation-cases)
explains the case itself.

## What the command-line wallet does not do yet

- **No recovery circle of its own.** The wallet can *rebuild* a key from a
  circle that was set up on a phone, but it cannot yet split its own key and
  hand out shards. Until it can, keep a current `rrn wallet backup`; that is
  this wallet's only self-made safety net. The decision record that scoped the
  wallet lists this as follow-on work.
- **No marketplace, and no proposal authoring.** The member verbs are pay,
  confirm, vote, dispute, vouch, and the equivocation-case commands. Listings, inquiries, contracts, and
  authoring or co-signing proposals are in the app, or in the operator's
  console commands for the station's own wallet.
- **No jury duty on a contested payment.** If you are drawn as a juror on a
  disputed payment, there is no wallet command to rule with yet. Equivocation
  cases are the exception (see
  [Rule on an equivocation case](#rule-on-an-equivocation-case)).
- **One device per key**, as above.

The wallet is specified by
[ADR-0028](https://github.com/railroad-network/station/blob/main/docs/adr/0028-non-mobile-member-wallet.md),
which extends the "the member device holds the keys" rule of
[ADR-0006](https://github.com/railroad-network/station/blob/main/docs/adr/0006-m1-client-architecture.md)
from phones to computers. The
[`rrn` command reference](../reference/cli/rrn.md#rrn-wallet) lists every
option.
