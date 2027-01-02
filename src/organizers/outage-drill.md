# Running an outage drill

The software's version of a 72-hour outage runs in seconds, in a test that
stands up a real station and about twenty simulated members, cuts the network,
trades over couriers, paper, and a lossy radio model for three simulated days,
and checks that everything reconciles. The community's version takes a
half-day and real people, and it is the only way to learn where *your*
community actually breaks: which holders cannot be found, which courier gets
lost, which merchant will not take an offline payment. Run it before you need
it. This page is for the person facilitating.

> **What the phones can and cannot do.** The runbook this drill comes from
> assumes members sign offline on their phones. The phone app cannot do that:
> it needs the station reachable to send a payment or answer one, and it
> has no outbox, no certificates, and no paper export. The only member device
> that does all of that is the
> [command-line wallet](../members/using-a-computer.md) on a laptop. So during
> the cut, offline trade happens on laptops and on paper at the
> [courier desk](../operators/courier-desk.md), and phone members play the
> part of the people who were out of range and come back when the network
> does. That is still most of the drill, and it is an honest picture of a
> pilot. A merchant who takes a payment voucher needs the command-line
> wallet too: the phone app cannot accept from one.

## Why drill

The mechanisms that carry a community through an outage are all things people
do: reserve a certificate before the storm, carry a sheet to the steward,
confirm a fingerprint out loud, keep re-sending until the receipt comes back.
None of them is exercised by ordinary trading on Wi-Fi. A drill is the only
time they get practised, and the debrief is where the community writes down
what surprised it.

## What you need

- The station on a UPS or battery, backed up that morning (`station backup`).
- A printer and a phone with any QR-scanner app, at the courier desk.
- At least one or two members with `rrn wallet` on a laptop, set up and paired
  **before** the day. Two is better: they can pay each other.
- A spare laptop and a throwaway identity, if you drill the two-copy spend.
- Optionally a LoRa pair, if the community has brought radios up.
- Paper and pens for the log sheet.
- About 8 to 20 members and four hours.
- Play stakes. This is pilot software.

If you shorten the settlement window for the drill so settlements land the
same afternoon, do it in the station's configuration beforehand and put it
back afterwards; see [Configuration](../reference/configuration.md). A shorter
window reaches every payment that is waiting, and every payment made until you
put it back. Outside a drill a community never goes below the defaults. Do this
only while no real payment is waiting, tell everyone that only drill payments may
be made, and put it back the same day.

## Roles

Assign before the day:

| Role | Does |
| --- | --- |
| **Facilitator** | Runs the clock, calls the phases, keeps the log sheet. |
| **Steward** | At the station console the whole time: ingest, export receipts, status. Usually the operator. |
| **Two couriers** | One on foot; one "slow", who deliberately delays and reorders what they carry. |
| **Laptop members** | One or two people with the command-line wallet. They are the offline economy. |
| **A merchant and a customer or two** | Trade for real, with real goods. Lunch works. |
| **A holder quorum** | If the station runs the encrypted profile, the key-holders who unlock it. |
| **One adversary** | Briefed privately; see below. |
| **Everyone else** | Phone members who transact while online, vote, watch the banners, and try to break things. |

## Timeline

The emergency step is optional and happens before the cut, because phones can
sign only while they reach the station. It is a **real emergency**: read [what a
rehearsal costs](emergencies.md#the-limits-and-what-a-rehearsal-costs) and agree
to it before the day.

| Time | Phase | What happens |
| --- | --- | --- |
| Day before | Prepare | Laptop members reserve a headroom certificate (`rrn wallet cert request`) while online. The steward prints credential cards for anyone who wants one and a certificate card for the station's own wallet. The facilitator briefs the adversary. |
| 0:00 | Normal | Fifteen minutes of ordinary trade on Wi-Fi, phones included. The steward notes a few balances and the length of the log. |
| 0:05 | Emergency (optional) | One member [asks for a one-day emergency](emergencies.md#ask-for-one) in the app, beginning the words with "Drill". Two thirds of the voters sign on their own phones, and everyone opens the app to see the warning. Then one member asks to end it and two thirds sign again. Leave [measures](emergencies.md#measures-under-an-emergency) out: each is a real vote that closes a day later and cannot be taken back. |
| 0:15 | **Cut** | Turn off the Wi-Fi access point. Announce it. Phones now show offline; their members note what they *would* have done and stop. |
| 0:15 to 2:15 | Outage | Laptop members trade offline: a certificate-backed payment to the merchant, a plain payment or two, a confirmation. They export to QR sheets and write their name on each **From:** line. Couriers carry sheets to the steward, who ingests them and hands back receipt sheets. The slow courier holds one sheet back deliberately. One laptop "dies" (close the lid) after signing. If you have radios, push at least one delivery over LoRa. |
| 2:15 | Power loss (encrypted profile only) | Pull the station's power. Convene the holders and run the unlock ceremony; read the fingerprint aloud. Time it. See [Encrypted at rest](../operators/encrypted-at-rest.md). |
| 2:45 | **Reconnect** | Wi-Fi back on. Phones sync and their members make the payments they were holding. Laptop members run `rrn wallet submit`. The slow courier finally delivers. |
| 3:00 | Reconcile | The steward tells each member their receipt outcomes: admitted, known, or refused and why. The adversary reveals what they tried. |
| 3:30 | Settle and debrief | Wait out the settlement window if you shortened it, or read the pending list. Debrief. |

## The adversary's brief

Choose two or three. The software should catch every one; the drill is to see
whether the people notice.

1. **Pay from two copies of one wallet**, with a throwaway identity. It costs
   no standing, and the drill shows that a payment number still holds. Set it up
   before the cut:
   1. On the first laptop, the throwaway makes one payment and runs
      `rrn wallet submit`.
   2. Put a copy of its `member.rrnwallet` file on the second laptop.
   3. On the second laptop, run
      `rrn wallet init --station rrn1<station> --restore <copy>`, then
      `rrn wallet pair --url <host:port>`. The operator confirms the pairing.
      Then run `rrn wallet sync`.

   During the outage, sign exactly one payment on each laptop and get both to
   the station. Expect each to be judged on its own. Both used the same payment
   number, so the one that arrives second is refused `nonce-gap`. The
   throwaway's standing does not change and no case opens. `rrn wallet sync` on
   that laptop then says another copy of the key has signed, and it signs again
   after a second `sync`. Going over a certificate's limit, which is still
   punished, cannot be drilled this way, because `rrn wallet` refuses to sign
   it.

   The throwaway is a second key for whoever drills it, so nobody vouches for
   it. Unpair it and retire it afterwards
   (`station enroll <address> --retire-key`).
2. **Lose one member's sheet on the way,** or drop one page of it. Expect the
   other sheets to land, that member's `rrn wallet status` still to list the
   sheet, and the member to export again.
3. **Scan the same sheet twice.** Expect the same receipt and nothing
   double-counted.
4. **Edit one character near the end of a QR payload line** in one sheet before
   ingest. Expect that sheet to be called damaged and not taken, and the others
   to be.

## The log sheet

Record, per event: the time, who, what carrier, and the receipt outcome.
Afterwards verify with the steward:

- **Every value is conserved.** Balances across members still sum to zero.
  The software test checks exactly this; you check it on paper.
- **No record was silently lost.** Everything on the log sheet has a receipt
  or a known re-send.
- **The two-copy payment cost nobody their standing**, if you planted it, and
  no case was opened for it (`rrn dispute equivocation list`).
- **No settlement happened before its window elapsed** from *arrival* at the
  station, not from when the record was signed.
- **The unlock ceremony completed** with the holders you actually had, in the
  time you actually took.

## What you are really testing

Not the software. You are testing whether everyone knows how to reserve a
certificate; whether the couriers can find the steward; whether the holders
answer the phone; whether the merchant trusts an offline payment from a
laptop they cannot check against the station; whether phone members
understand that "offline" means "wait", not "lost". Write down what surprised
you and fix the people-side before the storm.

## The debrief

Sit down together while it is fresh:

- Count up the refusals. Keep each member's own outcomes private unless they
  offer them.
- If you ran the emergency step, read the [emergency
  report](emergencies.md#afterwards) aloud.
- For every refusal, ask whether the person understood why at the time.
- For every delay, ask who was waiting and what they did in the meantime.
- Decide one thing to change: a second courier, a printed "how to reserve"
  card, a UPS, a holder who lives closer.
- Put the settlement window and any other drill settings back, take a fresh
  backup, and schedule the next drill. Once a season is about right.

The software's own simulation, what it verifies, and what it deliberately
leaves to a drill like this one are described in
[the 72-hour outage simulation](https://github.com/railroad-network/station/blob/main/docs/phase-2-exit-evidence.md).
The steward's fuller checklist, with the exact console commands, is Part 6 of
[the operator runbook](https://github.com/railroad-network/station/blob/main/docs/community-setup.md).
