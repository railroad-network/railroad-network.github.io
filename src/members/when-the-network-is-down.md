# When the network is down

Railroad Network was designed for the day the Wi-Fi, the internet, or the
power is gone. The rule is simple: **keep signing.** A member's device does not
need the station to sign a payment. It needs the station to *settle* one, and
that can happen later.

> **The phone app does none of this.** The design below is built on the station
> side and in the [command-line wallet](using-a-computer.md), and it is what
> the project's 72-hour outage simulation exercises. When the app cannot reach
> the station it refuses to send, accept, say no, vote, or contest, tells you
> so, and you try again when connected. Nothing is queued on the phone. It
> cannot make or accept a payment voucher, and it cannot read a payment note. A
> phone member's offline options are to wait, or to trade on paper through a
> member with a laptop. The rest of this page describes the mechanism as it
> exists, so you know what a receipt or a certificate is when you meet one.

## What actually happens

When a device cannot reach the station, anything it signs goes into an
**outbox**. It is still a real, signed record; it is just undelivered. When the
station is reachable again, by any route, the outbox drains, the station
checks each record, and sends back a **receipt** saying whether it was
admitted. Settlement windows start counting from arrival, not from when the
record was signed, so a delayed record can never shortcut the window in which
it can be contested.

Routes a record can take:

- **Wi-Fi, later.** Walk back into range and the wallet delivers it by itself
  (`rrn wallet submit` on a laptop).
- **Paper.** Export the outbox as QR codes, print or photograph them, and a
  courier carries the sheet to the station's [courier desk](../operators/courier-desk.md).
  Receipts come back the same way.
- **Radio.** Where the community has set up LoRa radios, you hand a file to
  the operator of a station with a radio, and it crosses the air with no
  infrastructure. See
  [Radio and text message](../operators/radio-and-sms.md).
- **Text message.** Designed and tested, but the physical gateway is not
  built. Do not count on it today.

You do not have to trust a courier with your money. Every record is signed by
its author and re-checked by the station. A courier can lose or delay what they
carry. They cannot forge or alter it. Sending the same record twice is always
safe: the station recognises it and never admits a payment twice.

## Who can read what is carried

**A delivery and its receipt are sealed.** A delivery is what you send to the
station: your waiting records, locked so that only the station can open them.
The receipt that comes back is locked so that only you can open it. This holds
on paper, in files, by radio and by text message. A courier, a radio listener
or a phone network cannot read who paid whom, how much or the memo.

They can still see that you sent something: how big it is, how many pages, and
when. Write your name on the **From:** line of each sheet, because the sheet
itself does not say whose it is, and the name is how the receipt finds you.

**Some things are not sealed, and whoever holds one can read it:**

| Not sealed | What it shows |
| --- | --- |
| A payment voucher or a payment note | Who pays whom, how much and the memo |
| A certificate card | The member's address and the limit |
| A piece of someone's recovery circle | Whose key it is, who holds the piece and how many are needed. The secret in it is locked to its holder. |

**One limit of the seal.** It does not protect the past if a key is stolen
later. Someone who saved your sheets and later gets the station's key can open
all of them. Someone who saved your receipts and later gets your key can open
those.

> **A receipt is proof. The absence of one is not proof of anything.** Keep
> re-sending until the receipt comes back.

## Paying a neighbour without a certificate

With the station out of reach, a payer on the command-line wallet can hand the
receiver a **payment note**, a file or QR code that holds one payment. The
receiver confirms from it without the station, and does not see the payer's
other payments.

**A payment note promises nothing.** The receiver is paid only if the payer's payment
also reaches the station and the payer has the credit for it then. The payment
stays signed even if the receiver turns the note down, so agree how you will pay
before you sign. [Using a computer](using-a-computer.md#pay-a-neighbour-offline-with-a-payment-note)
gives the commands.

## Before the storm: headroom certificates

Here is the one problem offline cannot solve by itself. The person you pay
cannot see your balance, and offline no station is there to check the payment,
so they cannot know whether it will clear the debt floor when it finally
arrives.

A **headroom certificate** fixes that. While you are still connected, you ask
the station to reserve part of your credit headroom, say 10 Commons. The
station signs a certificate saying so. Later, offline, you pay against it: the
receiver checks that the certificate is genuine and is yours, that this
payment fits its limit, and that it has not expired. The station set that
credit aside, but the receiver cannot tell [how much of it you have
used](#what-a-seller-can-and-cannot-see). The command-line wallet requests,
holds, and spends against certificates and writes a **spend voucher** the
receiver can verify without the station; the operator can also print a
certificate as a wallet card.

The trade is that reserved headroom is idle headroom. A 10-Common certificate
is 10 Commons you cannot spend online until you return what you did not use.
Left unreturned, it stays reserved past its expiry, through the delivery grace
(14 days by default) and the clock-skew tolerance. So the habit is: reserve before a market day, a storm warning, or a trip up the
valley; return what you did not use when you are back.

Defaults a community can change (see [Configuration](../reference/configuration.md)):

| Rule | Default |
| --- | --- |
| Most one certificate can reserve | 10 Commons |
| Live certificates one member may hold | 4 |
| How long a certificate can be spent against | 7 days |
| How late a spend against it may arrive and still count | 14 days |

A payment against a certificate stands on its own. If it reaches the station
before your earlier payments do, they are not affected.

## Handing over a voucher is paying

When you pay against a certificate, your wallet can write a **voucher** for the
seller. Handing it over is the same as handing over the money. A voucher holds
this one payment and the certificate. It is not sealed, so whoever receives,
finds or photographs it can read who paid whom, how much and the memo.

- **The seller can finish the payment without you.** A seller who uses the
  command-line wallet sends your signed payment to the station along with their
  own yes. That works even if you never connect again.
- **Your time to dispute starts then.** You have 24 hours, or 48 for a larger
  payment, or longer if your community agreed on that, from the moment the station receives the seller's confirmation. The
  time runs even while you are offline. When it runs out, the payment settles.
- **If you lose your wallet, ask the seller before you pay again.** A new or
  restored wallet may not know about the voucher, so you could pay twice.
- **The seller can say no instead,** from the voucher with the command-line
  wallet. Their no
  reaches the station only after your payment does, and that part of your
  certificate stays used. Deliver your payment too, and do not pay another way
  until `rrn wallet sync` says that they said no. See [Say no to a
  payment](using-a-computer.md#say-no-to-a-payment).

If you are the seller, confirm from the voucher right away. Your confirmation
has to reach the station, directly or by courier, within 21 days of the day the
certificate was issued, by default. The certificate itself is valid for the
first 7 of those days. After that your wallet still lets you confirm, but warns
that the station may refuse the payment. You are not paid until a receipt from
the station says so.

**To pay while offline, keep your wallet on the laptop,** not on the phone. Only
the laptop can spend a certificate, and [two copies of one
wallet](using-a-computer.md#use-one-copy-of-your-wallet) can pay one bill twice.

The phone app can do none of this. It cannot make a voucher, or accept or
refuse a payment from one. A seller who has only a phone is paid only when the
buyer delivers the payment. The app can then accept it, or say no.

## When the station refuses a payment

A refusal is not always the end. Someone may still hold a signed copy of the
payment, such as a courier, and the station may accept that copy later. Until
the station settles what happened, the command-line wallet stops you from
paying the same person twice.

| What the station refused | What you can still sign for that person |
| --- | --- |
| An ordinary payment | Only an ordinary payment that takes its place, so at most one of the two can go through. |
| A payment against a certificate | Nothing, until the station accepts it or refuses it for good. This can take up to 21 days by default. |
| Your confirmation of their payment request | Only that same confirmation again. |

There is no way to override this. You can still pay other people. Some
refusals are final, such as an expired payment, and then nothing is blocked.
[Using a computer](using-a-computer.md#when-a-payment-is-refused) gives the
commands that settle a refused payment.

A payment without a certificate can also **wait** because you have sent your
station a lot lately. The receipt says `write-limit`, and the station has not
examined the payment. Your wallet keeps it. Run `rrn wallet submit`, or export
and carry it again, before the payment expires. **Do not sign it again:** the
wallet does not stop you, and then both payments can go through. See [A daily
limit on what you send](index.md#a-daily-limit-on-what-you-send).

The wallet can only protect you from what it remembers. Ask the person you paid
before you pay again if you have lost or restored your wallet, if you keep a
second copy of it, or if your first payment still shows as pending.

## What a seller can and cannot see

A seller who gets a voucher sees this payment and the certificate's limit. They
do not see whom else you paid, or what is left of the certificate. The voucher
does carry the number of payments you made on that certificate before this one,
and nothing else about them.

> **If you are the seller,** assume the payer may have spent from the
> certificate already. Never accept more than its limit from one certificate in
> all, counting everything you have taken against it. Then you can lose no more
> than the limit to that certificate.

The station never admits more than the limit against one certificate. A payment
that would go over it is refused and recorded against the payer as **provable
equivocation**: their standing drops to nothing, they can get no new
certificates, and a jury case opens.

The station also refuses every payment past the 15th on one certificate, and
records nothing for it.

The command-line wallet refuses to sign either kind of payment. Someone who
changes the software, or gets two copies of one wallet past its checks, can
sign one anyway, and nothing offline can stop that. Going over the limit has a
price. Going past the 15th payment does not. The rules are locked in
[ADR-0021](https://github.com/railroad-network/station/blob/main/docs/adr/0021-escrowed-offline-spending-certificates.md),
[ADR-0025](https://github.com/railroad-network/station/blob/main/docs/adr/0025-equivocation-dispute-cases.md)
and
[ADR-0040](https://github.com/railroad-network/station/blob/main/docs/adr/0040-certificate-backed-spends-cannot-be-voided-by-their-signer.md).

## What the station does meanwhile

While the station is off, nothing is recorded or settled: it is the one thing
that writes the community's history, by design
([ADR-0020](https://github.com/railroad-network/station/blob/main/docs/adr/0020-single-writer-log-dtn-submission.md)).

**Time limits do not stop.** The time to [contest a
payment](contest-a-payment.md), to appeal, to judge and to vote goes on
running. A payment whose time to contest ran out while the station was off
settles about half a minute after it starts again, and can no longer be
contested. A payment nobody confirmed in time expires. If you were about to
contest a payment and the station went off, tell your operator, and agree a
payment back with the other person if it settles.

The command-line wallet keeps what has no receipt yet, and delivers it when the
station comes back. How a community rehearses all this is
[Running an outage drill](../organizers/outage-drill.md).

## After the station is restored

If the station's computer fails, your operator may restore the station from a
backup. **Everything that happened after that backup is gone from it.** Ask your
operator for the date of the backup. The app does not tell you about a restore.

The station takes nothing from you until the operator has checked who can act.
Until then no payment settles, no dispute closes and no regular service is
charged. When the operator confirms, every payment still waiting to settle gets
its whole time again: 24 hours, or 48 for a larger one, or longer if your
community agreed that. You can [contest](contest-a-payment.md) it during that
time. Charges for regular services start again 24 hours after the operator
confirms, or later if your community agreed longer times.

Then do this:

1. **If you joined or paired after the backup, pair again first.** Nothing below
   works until you have.
2. **On a laptop, sync before you sign anything.** Run `rrn wallet submit` if
   anything still waits, then `rrn wallet sync`. Without the sync the station
   refuses your next payment (`nonce-gap`), and your wallet then may not let you
   pay that person again until the refused payment expires: usually a day, or two
   weeks if you signed it with `--carrier slow`. A payment that was already
   waiting can be refused the same way. If it is, sync again and do what the
   wallet says.
3. **Check your History.** What you did after the backup may have to be done
   again. Before you pay anyone again, agree with them. `rrn wallet submit` does
   not send again what it already has a receipt for.
4. **Answer again what waits again.** A payment or a request that you answered
   after the backup can be waiting for you once more. Accept it, say no, or
   take it back again. On a laptop, run `confirm`, `decline`, or `take-back`
   again with the payment's id, then `rrn wallet submit`. The wallet asks first
   before a yes to what it said no to. The app does not ask, so check what you
   answered before you tap **Accept**.
5. **If you paid with a voucher, look for that payment first**, with `rrn wallet
   transactions`. If it is there, do not pay again. If it is still waiting, the
   person you paid only has to accept it. If it is not there, do not pay again
   yet: they can still deliver it, by running `rrn wallet confirm --from` with
   the voucher, then `rrn wallet submit`. Look again afterwards. Pay again only
   if it is still not there, after they have tried or because they cannot: they
   no longer have the voucher, or they have only a phone. Otherwise you can pay
   twice.
6. **Do not spend or accept a certificate issued after the backup.** The station
   no longer knows it and refuses the payment (`cert-unknown`), although the
   certificate still looks genuine and your wallet still lists it. The wallet
   does not show when a certificate was issued, so if you are not sure, ask for a
   new one.
7. **If you contested a payment after the backup, contest it again** while the
   new time runs. The dispute is gone, and the payment it froze is waiting.
8. **If you ended a regular service after the backup, it is running again.** End
   it again, best within that day, before anything is taken. You are still
   charged for every period up to the new ending, the ones after your first
   ending included. Ask the provider to pay those back with an ordinary payment.
   The station does not do it, and you cannot contest a charge. A provider who
   ended a service has to wait until charges start again.

Some things do not start again:

- A dispute that was already in the backup keeps its own time limits, and one
  whose time has run out closes as soon as the operator confirms. If the result
  is wrong, the two of you can agree a payment back.
- A payment that nobody had accepted keeps its own expiry date.
- A vote keeps its closing time. A ballot you cast after the backup is gone, so
  vote again if the vote is still open.
