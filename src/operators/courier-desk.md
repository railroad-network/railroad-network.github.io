# The courier desk

When a member cannot reach the station by any network, a payment can still
travel on **paper**. The member signs a record on their own device, turns it
into QR codes, and someone carries the printed sheet to the station. The
station scans it in, checks it, and hands back a signed receipt for the return
trip. This page is the operator's side of that loop: the desk where sheets
arrive and receipts go out.

> **Who this serves.** The phone app cannot export an outbox or accept a
> payment offline: it needs the station in reach to send a payment or answer
> one. The members whose records a courier carries are therefore those using
> the [command-line wallet](../members/using-a-computer.md), which signs
> offline, prints its own outbox, and applies receipts.

## What a courier carries

A **courier** is anyone who physically moves records between a cut-off member
and the station: a neighbour walking to the community hall, the person who
drives to town, a bicycle. There are three kinds of thing in their pocket.

- **A delivery**, going *to* the station: one member's signed records, such as
  payments, confirmations, ballots and disputes, sealed so that only the station
  can open them. On paper it is a sheet of numbered QR codes. On a USB stick it
  is the sheet's `.txt` file. A single `.sealed` file is for a
  [radio](radio-and-sms.md).
- **Delivery receipts**, going *back* to each author. The station's signed
  answer, per record: admitted, already known, or refused and why. Each is
  sealed to its author.
- **Cards**, printed once and carried by their owner: a member's address as a
  credential card, or a headroom certificate as a wallet card.

**A courier needs no trust with anyone's money.** Every record is signed by
its author and the station re-checks every signature. A courier can lose,
delay, or duplicate what they carry. They cannot forge or alter it. A sheet
holds no key: losing one is a delay, never a loss of funds. This is the whole
design of the offline path, locked in
[ADR-0020](https://github.com/railroad-network/station/blob/main/docs/adr/0020-single-writer-log-dtn-submission.md)
and
[ADR-0047](https://github.com/railroad-network/station/blob/main/docs/adr/0047-a-delivery-and-its-answer-open-only-to-their-reader.md).

## What a courier can read

| Carried | What others can see |
| --- | --- |
| A delivery | Its size and page count, and the id printed on it. Only the station opens it. |
| A receipt | Its size, and which sheet it answers. Only its member opens it. |
| A **voucher** or a **payment note** | Who pays whom, how much and the memo. Whoever holds a note can also deliver the payment. |
| A certificate card | The member's address and the limit. |
| A credential card | The member's address, and their name if you gave one with `--name`. |
| A piece of a recovery circle | Whose key it is, who holds it and how many are needed. |

A seller's delivery can carry the buyer's signed payment along with the
seller's confirmation, when the seller confirmed a certificate payment from a
voucher. The station judges that payment by the buyer's signature, and the
couriers cannot read it.

The seal does not protect what was carried if the key is stolen later. Someone
who saved sheets and later gets the station's key can open them all, and someone
who saved receipts and gets a member's key can open that member's.

**Write names on sheets.** A delivery says nothing of whose it is. Each page has
a **From:** line: when you take a sheet, make sure the member's name is on it,
so that its receipt, or a sheet the station cannot open, finds its way back.
Fold a voucher, a note or a card and seal it in an envelope, and let the member
choose a courier they are content to show it to.

## What you need at the desk

- **A printer.** Any monochrome laser is plenty.
- **A QR scanner app**, on any phone, or a webcam scanning tool. The `rrn`
  command line does **not** read camera images: a headless station has no
  camera. Scanning produces *text*, one QR payload string per line, saved to a
  file. That file is what you feed the station.

A payload string starts with a short prefix that says what it is: `rrnp:` for
one chunk of a multi-part sheet, `rrncert:` for a certificate, `rrnspend:`
for an offline spend voucher, and a bare `rrn1…` for an address. The formats
are pinned in the
[QR payload spec](https://github.com/railroad-network/station/blob/main/docs/spec/qr-payloads.md).

## A sheet arrives

Scan every QR on the sheet into a text file, one line each, in any order.
Then:

```sh
# Look before you ingest. Works with the daemon stopped. Pass your station's
# address so certificates are checked against it.
rrn paper show --station rrn1<your-station> --in scanned.txt

# Ingest: reassemble, submit to the station, print whose each delivery was and
# each record's outcome, and write the sealed receipts for the return trip.
rrn paper ingest --in scanned.txt --out carryback/
```

`show` classifies every payload, verifies every signature it can, and reports
which chunks are missing from an incomplete group. A certificate is reported
verified only when your station signed it: without `--station`, `show` says the
signer was not checked and reports `verified: false`, because anyone can sign a
well-formed certificate with a key of their own. Of a delivery it can say only
that it is one, and of a receipt only which sheet it answers, because both are
sealed. Use it when a sheet looks damaged or a courier is unsure what they were
handed.

`ingest` is where you learn whose each delivery was. It prints the member's
address, then one line per record with its outcome:

| Outcome | Meaning |
| --- | --- |
| **admitted** | New, valid, now on the log. The settlement window starts from this moment. |
| **known** | The station had it already, from an earlier sheet or another route. Nothing double-counted. |
| **refused** | Rejected, with a reason. The record never touched the log. |

**Re-ingesting is always safe.** Scan the same sheet twice, or receive the
same delivery from two couriers, and the station recognises it and returns the
same receipt. Nothing is admitted twice.

Every sheet's QR codes are labelled with the payload's short id and their
index, `3 of 7`, so a dropped page can be spotted by eye. Chunks of two
different payloads mixed together are refused as a group rather than combined
into nonsense, and a clean re-scan rebuilds the set.

### A sheet `ingest` does not take

`ingest` says why, takes the other sheets in the same pile, and ends with an
error. The member's wallet still holds the records, so nothing is lost but the
trip. The name on the **From:** line tells you whom to tell.

| What `ingest` says | What to do |
| --- | --- |
| The station cannot open it: sealed to another station, or altered on the way | The member runs `rrn wallet status`, compares the station address with yours, corrects it with `rrn wallet station` if it differs, and exports again. |
| Not sealed: made by an older wallet | The member updates `rrn` and exports again. |
| Damaged, or missing pages | Scan the sheet again, every page of it. If that does not help, the member prints or exports again. |
| A form your station does not read | Update the station. If the sheet was damaged, the member exports again. |
| This station was restored from a backup | Keep the sheets. Take them in once the operator has [reviewed who can act](backups-and-key-recovery.md#after-a-restore). |

### Reading a refusal

The commonest reasons, and what to tell the courier to tell the member:

| Reason | What it means | What to do |
| --- | --- | --- |
| `nonce-gap` | An earlier payment from this member has not arrived yet, or another copy of their wallet used this payment number. | Wait. The earlier one may be on its way, or was lost and needs re-sending; re-ingest this sheet afterwards. If the member's `rrn wallet sync` says the payment can no longer be admitted, they ask the seller whether another copy already paid this bill, and pay again only if it did not. |
| `debt-floor` | The payment would have taken the payer below the debt floor, and no headroom certificate backed it. | The payer needs a certificate before going offline next time. See below. |
| `bad-signature` | The record does not match its own signature. A scan error shows as a damaged sheet instead, so scanning again will not help. | Have the member update `rrn` and export again. If it repeats, report it. |
| `cert-expired`, `cert-overspent`, `cert-returned`, `cert-unknown` | A certificate-backed spend failed one of its checks. On a spend, `cert-returned` means the payer had already returned the certificate, and this spend takes the total past what the return declared. | The receiver checks only the one payment, so they cannot see a total over the cap or a returned certificate. A spend past the certificate's cap, or past what its return declared, is recorded as equivocation, which costs the payer their whole standing. A payment past the 15th on one certificate is refused as `rejected`, and nothing is recorded. |
| `read-replica` | You are at a replica, not the community's writer. It takes no delivery. | Carry the sheet to the writer. If the writer cannot open it, the member's wallet names the wrong station: see the table above. |
| `not-enrolled` | The signer is not enrolled here, so they can spend only what they hold. | Have them pair, or, for a member who never pairs, run `station enroll <address>` after the same in-person check. The same record can then be carried again. |
| `expired` | The record arrived after its expiry. | The member signs a new one. |
| `not-proposed` | A confirmation or a no for a payment the station has not received yet. | Nothing is lost. Carry it again after the payment has arrived. |
| `tx-closed` | The payment or request is no longer waiting: it has settled, is disputed, or ended unpaid (a no, a take-back or a cancellation). | Nothing more to send. `rrn wallet transactions` shows which. Do not pay again before looking. |
| `not-confirmed` | A dispute of a payment the station has nothing to dispute: it is not confirmed yet, is already disputed, or has settled or been cancelled. | If it is not confirmed yet, carry the dispute again after it is. Otherwise the member stops sending it with `rrn wallet abandon`. |
| `not-disputed` | An answer to a dispute that is not open at the station. | If the dispute is still on its way, carry the answer again after it. If the dispute is over, the member abandons the answer. |
| `dispute-closed`, `voting-closed`, `cosign-closed` | The time to dispute, vote or co-sign has passed. | Nothing is left to send, and the member abandons it. If the time should not have passed, check the station's clock. |
| `already-answered`, `already-voted`, `already-cosigned` | The member's first answer, vote or co-signature stands. | Nothing more to send. |
| `not-a-voter`, `not-a-cosigner` | The member could not vote or co-sign when the proposal's voters were decided. | Nothing more to send. |
| `tx-confirmed` | The payment had already been confirmed, so a second yes, or a no, was not taken. | `rrn wallet sync` then `rrn wallet transactions` shows where it stands. If the yes was a mistake, they dispute it before it settles. |
| `text-too-long` | A reason or answer is over 2,048 bytes. | They send a shorter one. |
| `write-limit` | The member has reached their [daily limit](run-a-station.md#when-a-members-writes-run-out). Sheets you take in are not limited, so you do not see this at the desk for paper. It comes by radio. | Nothing is lost. Later they run `rrn wallet submit` or export again. They do not run `pay` again. |

The station gives the reasons from `not-confirmed` to `write-limit` only for a
record signed by the member whose delivery it is. For another member's record
in the same delivery, it answers `rejected`, or `tx-closed` for a confirmation.

**A refusal is not always final.** For reasons such as `nonce-gap`,
`debt-floor`, `not-enrolled`, or `write-limit`, the station can still accept the
same signed record later. Do not tell a courier that a refused payment is dead. The
member's wallet tracks it and says what they can sign next.

## Receipts go back

The station holds a signed receipt for the records it has processed until the
author's own device confirms it has seen it. The exception is a radio delivery
whose author had reached their [daily
limit](run-a-station.md#when-a-members-writes-run-out): that answer goes back at
once and is not kept. Sending receipts home:

```sh
# Receipts for a member who is about to walk home:
rrn paper export-receipts --author rrn1<member> --out receipts/

# Or the whole pending queue, for a courier doing the rounds:
rrn paper export-receipts --out receipts/
```

Your screen lists the sheet id and member each receipt answers. The printed
receipts name neither member, so write the names on them, or export one member
at a time with `--author`. A member who is handed another's receipt can do
nothing with it: their wallet says it is not theirs.

Exporting never marks a receipt delivered. Only the author's device does that,
when it applies the receipt. So it is safe to export the same receipts twice,
and if a receipt sheet goes missing, run the export again.

> **Tip.** Tell members the rule plainly: **a receipt is proof; the absence of
> a receipt is proof of nothing.** A member whose device has not seen a receipt
> should keep re-sending. Re-sending is always safe.

## Cards

Two things are printed once and kept:

```sh
# A member's credential card: their address as a QR, with a name on it.
rrn paper credential --address rrn1<member> --name "Jordan" --out cards/

# A headroom certificate as a wallet card, for the station's own wallet.
rrn paper cert --request 10 --out cards/        # reserve 10 Commons and print it
rrn paper cert --cert-id <hex> --out cards/     # print an existing live one
```

A **credential card** is just the member's address. It is how a courier or a
merchant scans a payee without typing a long string, and how a member reads
their own address off paper when rebuilding a lost key.

A **headroom certificate** is the station's signed reservation of part of a
member's credit headroom, made while connected so that a later offline payment
against it is accepted on arrival. The card carries the certificate as a
single QR with the member, the cap, and the expiry printed beneath. The
station's own wallet requests one with `rrn cert request`; a member on the
command-line wallet requests theirs with `rrn wallet cert request` and can
import a printed one with `rrn wallet cert import`. The rules are in
[When the network is down](../members/when-the-network-is-down.md) and locked
in [ADR-0021](https://github.com/railroad-network/station/blob/main/docs/adr/0021-escrowed-offline-spending-certificates.md).

## What is in an output directory

Every `--out` directory gets the same three things. A delivery sheet written by
`rrn wallet export qr` is named for its id, `delivery-<id>.pdf` and
`delivery-<id>.txt`, and carries the **From:** line.

| File | What it is |
| --- | --- |
| `chunk_NN_of_MM.png` | One PNG per QR code, numbered. |
| `sheet.pdf` | Every QR on captioned pages: payload id, index, and count under each one. Print this. |
| `*.txt` | The raw payload strings, one per line. The no-printer path: copy this file to a USB stick instead, or read it back with `rrn paper render`. |

`rrn paper render --in some.txt --out sheets/` turns any saved text file back
into a printable sheet. It is the primitive the other commands use.

## Limits worth knowing

- A paper payload is at most 64 chunks, which is about 80 payments with short
  memos. A larger delivery can go only by [radio](radio-and-sms.md). A member on
  paper can export fewer with `--max-entries`. It takes the oldest waiting
  records, so the rest wait until the member has applied that sheet's receipt.
  A payment held back by the daily limit can give up its place to a record that
  was never sent.
- A payment signed for a slow carrier should carry a long validity window. The
  command-line wallet's `--carrier slow` sets two weeks instead of one day, so
  the record survives the trip.
- A certificate-backed spend can arrive up to fourteen days after the
  certificate expires and still be admitted, so a courier who is late does not
  strand the receiver.

## The routine

At a market day or during an outage, the desk runs like this:

1. Couriers arrive with sheets. Check that each has a name on it, `ingest`,
   and tell each member their own outcomes. Do not read them out: a refusal can
   say that a member is at their debt floor.
2. Before each courier leaves, `export-receipts` for the members they are
   heading back toward, and print the sheet.
3. Members who reach Wi-Fi again pick up their receipts themselves; the paper
   ones are for those who will not.
4. Keep the `carryback/` directories. They are proof of what left the desk.

The end-to-end walkthrough, with real binaries and a simulated phone, is the
`demo-phase-2-paper.sh` script in the `station` repo. The same loop with a
laptop member is `demo-phase-2-wallet.sh`.
