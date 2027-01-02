# Using a computer instead of a phone

Not everyone has an Android phone. A member with a laptop or desktop can hold
their own key with the **command-line wallet**, `rrn wallet`, and take part in
the community from a terminal. It is the same identity model as the phone: the
key is created on your machine and never leaves it, the station records what
you sign, and nobody can act as you without it.

> **This is also the most capable member device when the network is down.** The
> command-line wallet can sign payments with no station in reach,
> keep them in an outbox, print them as QR sheets for a courier, and spend
> against a headroom certificate. The phone app cannot do any of that: it
> needs the station reachable to send a payment or answer one. See
> [When the network is down](when-the-network-is-down.md).

## Who this is for

- A member without a smartphone, or with an iPhone (which the app does not
  support for pilots).
- A member who wants to pay while offline. [Move your phone's wallet to the
  laptop](keep-your-keys-safe.md#restoring-from-an-export) and stop paying from
  the phone ([why](#use-one-copy-of-your-wallet)). Do not start a second
  identity beside your first: a second key for one person counts as a
  [fake](vouching-and-standing.md#if-you-vouch-for-a-fake-you-lose-standing),
  and ending it costs everyone who vouched for it.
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

### If the station address is wrong or changes

`rrn wallet station` shows the address your wallet is pinned to, and whether a
pairing, a certificate, or a receipt has proved it. If you typed the wrong
address at `init`, or your community moved to a new station, change it. You do
not need a new wallet.

```sh
rrn wallet station                          # show it
rrn wallet station rrn1<the-new-address>    # change it; it asks you to type yes
```

Get the new address from your operator **in person**, as the first time.
Whoever holds the key for that address answers as your station, and its receipts
mark your waiting records as delivered.

- Your outbox is kept, and `rrn wallet export` works at once. Export again
  anything you sent on its way before: it was sealed to the old address.
- The pairing is forgotten. Run `pair`, then `sync`, before you sign.
- The command lists the payments the old station may have admitted. Ask the
  receiver before you pay one of them again.
- Certificates that the old station issued cannot be spent at the new one.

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
below): a restored wallet may not know what it signed since its backup, so it
signs nothing until it has synced. `sync` also warns you when [another copy of
your key has signed](#use-one-copy-of-your-wallet), and ends with a line for
each case that asks something of you. It also says, once, how a payment or a
request ended with nothing paid, when it was not you who ended it.

**If the clocks disagree** by more than five minutes, the station refuses your
wallet. The message gives both times, and says which clock looks wrong or that
it cannot tell. Unless it says the station's looks wrong, check your computer's
date, time and time zone first. If they are right, tell your operator. While you
pair, it cannot say which clock is wrong: it says that the two are more than 300
seconds apart, and what time your computer has.

## Everyday use

| You want to | Command |
| --- | --- |
| See your address, pairing, how many records are pending, and which sheets have no answer yet | `rrn wallet status` (never unlocks the key) |
| Pay someone | `rrn wallet pay rrn1<receiver> 3.50 --memo "eggs"` |
| Accept a payment addressed to you | `rrn wallet confirm <tx-id>` (offline: `--from <voucher or note file>`) |
| [Say no](#say-no-to-a-payment) to a payment or a request made to you | `rrn wallet decline <tx-id>` (offline: `--from <voucher or note file>`), then `submit` |
| Take back a request for money you made | `rrn wallet take-back <tx-id>`, then `submit` |
| Hand one offline payment to its receiver | `rrn wallet note <tx-id> --out note.txt` |
| Vote on a proposal | `rrn wallet vote <proposal-id> yes` (or `no`, `abstain`) |
| Contest a confirmed payment | `rrn wallet dispute raise <tx-id> "…"`, then `submit` |
| See the [disputes](#disputes-from-a-laptop) you have a part in | `rrn wallet dispute list` |
| Vouch for someone | `rrn wallet vouch rrn1<address> --statement "…"` |
| Rule on an equivocation case you were called to | `rrn wallet equivocation rule <case> confirm` (or `overturn`) |
| Your transactions, live from the station | `rrn wallet transactions` |
| Your local outbox and what happened to each record | `rrn wallet show` (add `--all` for history) |
| See or change the station your wallet belongs to | `rrn wallet station` |

`confirm` checks the payment before it signs. Online it fetches the payer's
signed proposal from the station; offline you give it, with `--from`, the
voucher or [payment note](#pay-a-neighbour-offline-with-a-payment-note) the
payer handed you. It does not read a whole delivery, which holds every pending
record of the payer and which only their station can open. It then shows who
pays whom. A **payment
request**, where *you* would pay, is refused unless you add `--accept-debit`,
so "confirm this id, I paid you" cannot trick you into signing a debit.

When you give `confirm` the payment's id, it also says until when the payment
could be contested, before it signs: `if your station takes your yes now: yours
on … unless contested`, or `paid on …` for a request. With `--from`, it names no
time.

Vouch only for someone you know to be a real, separate person. If the operator
ends that key as a fake, [you lose
standing](vouching-and-standing.md#if-you-vouch-for-a-fake-you-lose-standing).

`pay` warns you when an earlier payment to the same person has no confirmation
your wallet knows of, and names its amount, memo and date. It signs the new one
all the same, since buying twice from one person is normal. If you use more
than one copy of your key, run `sync` first. Even then, the warning cannot show
a payment signed on a copy that never reached the station.

Every signing command chains the record into your **outbox**. Nothing reaches
the station until it is submitted or carried there, so the normal online rhythm
is: sign, then

```sh
rrn wallet submit
```

which sends everything pending over the channel and applies the station's
receipts in one go. It then prints a [line for each
record](#what-submit-tells-you). `transactions` and `sync` read live, so they
need the station reachable. Vouching and equivocation rulings are **online
only**. You cannot queue them up offline.

Amounts are written in Commons (`3`, `3.5`, `3.50`). The debt floor, settlement
windows, and tiers work exactly as they do for a phone; see
[Pay and get paid](pay-and-get-paid.md).

### What `submit` tells you

Each record gets a line that names it and says what became of it:

| The line says | What it means |
| --- | --- |
| `the station took it` | Done. |
| `the station already had it` | Done, by an earlier delivery. |
| `waiting: your station has no room for more from you for now` | It stays queued, and a later `submit` sends it. Do not pay it again. |
| `refused for now (…)`, then `It stays in your outbox` | `submit` sends it again. The exception is a payment you deliver for someone else, refused as `outbox-fork`: run `rrn wallet sync`. |
| `refused (…)` | `submit` does not send it again. A payment may still not be dead: see [When a payment is refused](#when-a-payment-is-refused). |
| `the station did not answer for it` | It stays in your outbox. |

**For a script:** `submit` fails when a record was refused and will not be sent
again. It also fails when there is nothing to send, or the station cannot be
reached. **Success does not mean that everything was taken:** a record that
waits, is refused for now, or gets no answer ends in success. One run sends at
most 512 records. With `--format json`, each record
has an `outcome`: `taken`, `already_had`, `waiting`, `refused_for_now`,
`refused` or `unanswered`.

### Say no to a payment

`rrn wallet transactions` lists, under **waiting for your answer**, each payment
and request that waits for you, with the whole id that `confirm` and `decline`
need. **Accept before you hand anything over:** run `confirm`, then `submit`,
and see that the line says `the station took it`. A payment is yours only once
your station has your yes. Offline, a seller relies on a
[voucher](when-the-network-is-down.md#handing-over-a-voucher-is-paying) instead.

```sh
rrn wallet decline <tx-id>
rrn wallet submit
```

`decline` shows who pays whom and asks you to type `say no`, or `decline` for a
request that you pay. Your no is queued. Nothing changes until the station has
it, by `submit` or by courier.

- **What they see:** the app says that you said no. With `rrn wallet`, their
  next `sync` says it once, and `transactions` shows `said no`.
- **It is final.** They would have to send it again.
- **A certificate payment:** that part of their certificate stays used.
- **Yes and no:** the first to reach the station stands. While one is queued,
  the wallet will not sign the other. Once the station has your yes, a no is
  not taken: if the yes was a mistake, [dispute the
  payment](contest-a-payment.md) before it settles.
- **From a voucher or a payment note:** use `rrn wallet decline --from <file>`.
  Your no can reach the station only after the payment has. Until then `submit`
  says the station has not received that payment, and keeps your no. Run
  `submit` again later. If nobody delivers the payment, nothing is paid.
- **After the station is restored** from a backup taken before your answer, the
  payment or request can wait again. With the station in reach, give your
  answer again by the payment's id, with `confirm <tx-id>`, `decline <tx-id>`,
  or `take-back <tx-id>`, then run `submit`. Do not use `--from` here: the
  wallet then does not ask the station, and can say that the station has your
  answer and send nothing. If this wallet sent a no and you now run `confirm`,
  it first asks `You said no to this before`, and signs only if you type
  `say yes`.

**Taking back a request.** `rrn wallet take-back <tx-id>` takes back a request
for money that you made and nobody has accepted. It needs the station in
reach, asks you to type `take back`, and is sent with `submit`. `rrn wallet`
cannot make a request: this is for one that the app signed with your key, when
you settled a listing that pays you to take part. **A payment cannot be taken
back** by the member who made it. The wallet says so, and when it runs out.

The phone app can [say no](pay-and-get-paid.md#saying-no), but it cannot take
back a request.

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
#   -> delivery-<id>.pdf to print, delivery-<id>.txt (the same as text),
#      and one chunk_NN_of_MM.png per QR code

# ... or as one file for a radio.
rrn wallet export bundle --out ~/to-carry/
#   -> delivery-<id>.sealed, for the operator's `rrn dtn push --bundle`
```

Both are sealed to the station your wallet names, so whoever carries them
cannot read them. The `<id>` is printed on every page of the sheet. Each page
also has a blank **From:** line. Write your name on it, because the sheet does
not otherwise say whose it is.

Hand the sheet to a **courier**: anyone walking to the station. To send it on a
USB stick, copy the `.txt` file. You do not have to trust the courier with your
money. Every record is signed by you and re-checked by the station; a courier
can lose or delay it, never read or alter it. Re-exporting and sending the same
records twice is always safe.

`rrn wallet export` takes `--to rrn1…` to seal to another station. Only that
station can open what it writes, so leave it out unless your operator gives you
the address.

At the station, the operator ingests the sheet at the
[courier desk](../operators/courier-desk.md) and prints your **delivery
receipts** for the return trip. Each is sealed to you. When they reach you:

```sh
rrn wallet receipts apply --in ~/carried-back/receipts.txt
```

This asks for your passphrase, to open the receipt. If the pile holds another
member's receipts, the wallet says so and leaves them alone.

Each receipt says whether the record was admitted, was already known, or was
refused and why. Until a receipt arrives, the record stays pending in
`rrn wallet show`. `rrn wallet status` lists each sheet that still has a record
waiting and whose carried answer you have not applied, by the id on its pages.
An answer that came by `sync` or `submit` names no sheet, so the sheet stays
listed until its records are finished. A receipt is proof; the absence of one is not proof of
anything, so keep re-sending until it comes back. A refusal is not always the
end: see [When a payment is refused](#when-a-payment-is-refused).

The wallet says why a record was refused, and often what to do, and `rrn wallet
show` keeps the words. Where it says the record stays pending, it is sent again at the
next `submit` or `export`. If it can never succeed, for example because the time
to vote has passed, stop sending it with `rrn wallet abandon <record>`. Rebuild
`rrn` when your station is updated: an older `rrn` rejects a whole receipt
that holds one of these newer reasons, and says `malformed delivery receipt`.

If you come back into Wi-Fi range before the courier does, just run
`rrn wallet submit`: the station recognizes anything it already has.

### Pay a neighbour offline with a payment note

To pay someone without a certificate while the station is out of reach, hand
them a **payment note**: a small file or QR code that holds this one payment.
They can confirm from it without the station, and without seeing your other
payments.

The payer signs the payment and writes the note:

```sh
rrn wallet pay rrn1<receiver> 0.50 --memo "eggs" --carrier slow   # prints the transaction id
rrn wallet note <tx-id> --out note.txt
```

Give the receiver the file, or print it with
`rrn paper render --in note.txt --out sheets/`. The receiver checks it and
confirms from it:

```sh
rrn paper show --in note.txt --receiver rrn1<their own address>
rrn wallet confirm --from note.txt --unbacked
```

Then **both of you deliver**, with `rrn wallet submit` or through a courier. The
receiver's confirmation alone is not enough. If it reaches the station first,
the station refuses it for now and the receiver's wallet keeps it. The receiver
then runs `submit` again, or carries it again, after the payer has delivered.

> **A payment note promises nothing.** No certificate backs it. The receiver is
> paid only if the payment also reaches the station and the payer has the credit
> when it does. `rrn paper show` never reports a note as `ok`. A receiver who
> hands over goods against a note is trusting the payer.

- **Agree how you will pay before you sign.** A signed payment stays signed even
  if the receiver turns the note down. Ask them to [say
  no](#say-no-to-a-payment) from the note, and still deliver your payment: their
  no takes effect once the station has both. Until `rrn wallet sync` says that
  they said no, paying another way can pay twice.
- **Whoever holds the note can deliver the payment.** It is not sealed, so
  they can also read who pays whom, the amount, and the memo.
- **If you lose your wallet, ask the receiver before you pay again.**
- The phone app cannot read a payment note.

Where a seller needs more than trust, reserve a certificate before you go
offline and pay with a voucher.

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
payments. It is not sealed, so whoever holds it can read it. The receiver
needs an up-to-date wallet, because an older one cannot read this voucher. Update your own wallet too: a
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
A receiver who does not want the payment can [say
no](#say-no-to-a-payment) with `rrn wallet decline --from voucher.txt`. The
payer still delivers their payment, and does not pay another way until `rrn
wallet sync` says that the receiver said no.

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
payer delivers it (see
[payment notes](#pay-a-neighbour-offline-with-a-payment-note)). If you need the
voucher of a pending payment again, `rrn wallet voucher <tx-id> --out <file>`
writes it.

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
> equivocation: your standing drops to nothing and a jury case opens. This
> holds when two copies of one wallet spent the certificate between them.

## When your station takes no more for now

Your station takes only so much from each member in a day. When yours is used
up, a new payment, a vouch or a certificate request waits, while confirmations,
disputes and votes still go through. See [A daily limit on what you
send](index.md#a-daily-limit-on-what-you-send).

- `rrn wallet submit` says how many records wait and after what time to run it
  again. Nothing is lost.
- `rrn wallet vouch` and `rrn wallet cert request` give the time. Run the
  command again after it.
- A receipt carried back to you, such as one that came by radio, says
  `waiting (write-limit)`. It cannot say when. Later, run `rrn wallet submit`
  or export again.

**Do not run `pay` again for a waiting payment, and do not pay it another
way.** It stays queued and can still be admitted. The wallet signs a second
payment with only a warning, and then both can go through. A waiting payment
still expires when it would have. A courier's sheet or file that your operator
takes in at the station is not counted against the limit.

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
  longer be used, 21 days from its issue by default.
- A payment refused as `nonce-gap` can mean that [another copy of your
  wallet](#use-one-copy-of-your-wallet) used its number. `rrn wallet sync` says
  when it can no longer be admitted.
- If the wallet says the station gave a reason it does not know, do not pay
  again. Update `rrn`, then run `rrn wallet submit`.
- `rrn wallet abandon` stops carrying a confirmation, or a payment without
  `--cert` once [another copy has been
  found](#use-one-copy-of-your-wallet). It revokes nothing and does not lift the
  block.
- A payment the station turns out to hold shows as `admitted after all`. Do not
  pay it again unless the line says it paid nothing.
- `sync` needs the wallet to be paired. A wallet that never paired keeps the
  block on anything only `sync` can settle.

The wallet cannot see every case. Ask the receiver before you pay again after
losing or restoring a wallet, while a second copy of it exists, while a payment
still shows as pending, or after you abandoned a payment to them, or a
confirmation of their request that the station never answered. The rule is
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
and to the wallet, so a bill you pay again can be paid twice. Certificates do
not carry over a restore, because the backup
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

`rrn wallet init --restore` also takes a file holding the text that the phone
app shows when you export your wallet. See [Back up and recover your
keys](keep-your-keys-safe.md#restoring-from-an-export).

### Use one copy of your wallet

Keep your key on one device. Using two is not an offence: the station judges
each record on its own, whichever copy signed it, and nobody loses standing for
a restored or copied wallet. It can still cost you:

- A payment can be refused, because the other copy already used its number.
- **The same bill can be paid twice,** once from each copy, if the seller
  confirms both.
- A wallet that finds records another copy signed stops until a second `sync`,
  and can then only return the certificates it holds, not spend them.
- **A certificate used from two copies can still cost your standing.**
- **A thief's copy is not frozen.** If someone else signs with your key, nothing
  stops them until the operator [ends that
  key](keep-your-keys-safe.md#if-your-phone-or-laptop-is-lost-or-stolen).

**To pay while offline, keep your wallet on the laptop,** not on the phone.
Only the laptop can spend a certificate.

`rrn wallet sync` looks for another copy when it reaches the station. When it
finds one it says `Another copy of your key has signed`. A payment from your
phone counts, so if you also pay from a phone, your laptop warns you at the next
`sync` after it. **If it was not you, someone else has your key. Tell your
operator now.**

When `sync` warns you:

1. Stop using every copy but one.
2. If it also says the wallet will not sign yet, run `sync` again. The wallet
   goes on from there, and certificates it holds can then only be returned.
3. Read the payments it lists as still queued. `submit` and `export` still send
   them. If another copy already paid one of those bills, run `rrn wallet
   abandon <hash>`.
4. Ask the person you paid before you pay them again.

About `abandon`:

- You can abandon a payment you signed once `sync` has found another copy, and
  not before.
- It never works on a certificate payment.
- A copy already handed to a courier or the station can still arrive. Until the
  station is done with it, your wallet signs that person only a payment that
  takes its number, so at most one of the two can go through.
- Payments you queued after it can be refused. The command names them.

**The warning can be missing,** so no warning does not prove there is no other
copy:

- The wallet sees only the last record the station holds and your next payment
  number. Some of what another copy did does not show in either.
- A restored or moved wallet can miss payments made before its first `sync`.
- A member who only uses paper is never warned.

An older `rrn` can stop with `UNIQUE constraint failed` when a copy falls behind
a second time. Update it and run `sync` again. The rule is
[ADR-0052](https://github.com/railroad-network/station/blob/main/docs/adr/0052-an-outbox-position-is-not-a-promise.md).

## Recover a lost key from your circle

If the old phone or laptop was stolen, [decide first whether anyone else can
open it](keep-your-keys-safe.md#if-your-phone-or-laptop-is-lost-or-stolen). If
they can, do not recover that key, except to [pay out what it
holds](keep-your-keys-safe.md#commons-left-on-a-retired-key) once it is retired.

If you set up a recovery circle on your phone and then lost the phone, you can
rebuild the key on a laptop. Gather at least three of your holders in person:

```sh
rrn wallet recover --station rrn1<the-station-address> --address rrn1<your-old-address>
```

The command prints a **request QR** and a 16-character **ceremony
fingerprint** (`XXXX-XXXX-XXXX-XXXX`). Read all four groups aloud; each holder
must see the same code on their screen before they answer, which is what stops
someone with a stolen request from tricking your holders. Each holder scans the request in the app under **Shards you hold
→ Help someone recover** and shows you a response QR; paste each response line
into the waiting command. Then press Enter on an empty line, and the key is
rebuilt on your machine. Nothing touches the station.

Paste more than three responses if you can. One wrong or outdated piece does
not stop the recovery when at least three good ones are in. The wallet names
each response it did not use. Set up recovery again afterwards, because one of
those pieces is out of date or wrong.

If the key was retired, recovering it does not let it pair as before. See
[Commons left on a retired
key](keep-your-keys-safe.md#commons-left-on-a-retired-key).

The recovered wallet is treated as restored: it refuses to sign until
`rrn wallet sync` re-anchors it. If you recover over an existing wallet
directory, the old one is renamed aside rather than deleted. The full member-side story is in
[Back up and recover your keys](keep-your-keys-safe.md).

## Disputes from a laptop

The command-line wallet can take every step of a
[dispute](contest-a-payment.md).

```sh
rrn wallet dispute list                              # the cases you have a part in
rrn wallet dispute show <tx-id>                      # the payment and both sides' words
rrn wallet dispute raise <tx-id> "<what went wrong>" # then `submit`, or a courier
rrn wallet dispute respond <tx-id> "<your side>"     # the same
rrn wallet dispute rule <tx-id> cancel               # or stand, if you are a called juror
rrn wallet dispute appeal <tx-id>                    # if the ruling went against you
rrn wallet dispute escalate <tx-id>                  # if no jury can be called
rrn wallet dispute vote <tx-id> cancel               # or stand, in a community vote
```

`raise` and `respond` can travel by courier. The rest need the station.

`show`, `rule`, and `vote` check the payment and each statement on your computer.
`rule` and `vote` show the case and then sign **without asking**, so run `show`
first and read it. They sign nothing if the payment cannot be checked. `appeal`
and `escalate` do not show the case or check the payment. The dates, the counts,
your own seat, and which statements are sent at all are the station's word.

## Rule on an equivocation case

When a member's certificate spending goes past its limit, or past what they
declared when they returned it, the station opens an equivocation case and
calls three members to judge it, and one
more for each who has not voted after three days. The first three ballots are
the jury, and two that match decide. `rrn wallet sync` tells you when you are
called, and `list` shows every case. If you were called, you rule from this
wallet:

```sh
rrn wallet equivocation list                     # every case and where it stands
rrn wallet equivocation show <case>              # the round, your own seat, and the proof
rrn wallet equivocation rule <case> overturn     # or confirm; signs without asking again
rrn wallet equivocation reseat <case>            # open the next round of a lapsed case
```

The proof is the signed records that conflict: who signed each, the amounts,
who was to be paid and what was written on them. Your wallet checks them itself
before it shows them. The station shows them only to the member accused, the
members who were to be paid and the jurors of the current round. For spending
past a certificate's limit, the limit is not among them, so they do not by
themselves show that it was passed.

**Read the proof with `show` before you run `rule`.** `rule` prints it and signs
your ruling in the same step, without asking.

`confirm` means the evidence stands and so does the penalty. `overturn` lifts
the penalty. `rule` signs nothing unless it could show you a checked proof. If
the proof does not check out and you want to vote all the same, add
`--without-proof`. You see no other juror's ballot. The station refuses a
ballot from a wallet that was not called in the current round, or once three
ballots are in, and tells you so.

If the round's window closes with no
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
- **No marketplace, and no co-signing.** The member verbs are pay, confirm,
  decline, take-back,
  vote, dispute, vouch, and the equivocation-case commands. Listings, inquiries,
  contracts and co-signing a proposal are in the app, or in the operator's
  console commands for the station's own wallet. It cannot sign a founding
  Charter either, or [start a
  proposal](../organizers/how-decisions-get-made.md#who-can-start-a-proposal).
  The app can do both.
- **One device per key** is the safe way to use it, as above.

The wallet is specified by
[ADR-0028](https://github.com/railroad-network/station/blob/main/docs/adr/0028-non-mobile-member-wallet.md),
which extends the "the member device holds the keys" rule of
[ADR-0006](https://github.com/railroad-network/station/blob/main/docs/adr/0006-m1-client-architecture.md)
from phones to computers. The
[`rrn` command reference](../reference/cli/rrn.md#rrn-wallet) lists every
option.
