# Contest a payment

Something went wrong with a trade: the goods never came, the work was not
done, the amount is not what you agreed, or you never made the payment at
all. If the payment is still in its settlement window, you can **contest**
it. This page is the member's side; how the jury itself works is under
[Disputes](../organizers/disputes.md).

> **Do not count on a contest to get your money back yet.** A jury has to rule,
> and members cannot yet rule on a contested payment from a phone or from the
> command-line wallet. Today, expect a dispute to lapse and the payment to
> settle. Check before you confirm, and if something is wrong, agree a payment
> back with the other person.

## When you can

Only while the payment is **confirmed but not yet settled**: inside the
24-hour window for a Tier 1 payment or the 48-hour window for Tier 2. After
settlement the payment is final, and the only remedy is a new payment the
other way, agreed between you.

Either party can contest: the payer or the receiver.

The window starts when the station receives the confirmation, not when you hand
something over. If you paid with a voucher, the seller can deliver the payment
while you are offline, and your 24 or 48 hours run all the same.

## How

In the app, open the payment from your transaction history and tap **Something
wrong? Raise a dispute**. Write a short reason, then tap **Raise dispute**. A
reason or a response holds at most 2,048 bytes, and the app says when yours is
too long. From the command-line wallet it is `rrn wallet dispute`. Only the
command line lets you attach the fingerprint of evidence held somewhere else,
such as photos or a message thread, so it can be checked later.

Contesting **freezes that one payment**. Nothing else about your account
changes. It also ends that payment's privacy: while the dispute is open, and on
a read-replica afterwards too, any member can ask the station for the payment,
its note and what each side said.
See [What others can see](index.md#what-others-can-see).

## If someone contests yours

Nothing notifies you. The payment shows as **Disputed** in your History. Open
it and tap **View dispute** to file a **response**. You do not have to. The
jury sees the reason, your response if any, and the payment itself, and so can
any member who asks the station. Keep your response factual; it is signed by
you and lives in the history.

## What happens next

The software draws **three jurors** by lot from the established members,
weighted by standing and never including either party. Each rules to uphold
the dispute or reject it. Majority wins:

- **Upheld.** The payment is voided and balances do not move. The member who
  *confirmed* it loses some standing, because confirming was their claim
  that the trade happened.
- **Rejected.** The payment settles as normal.
- **Nobody rules in time.** The dispute lapses and the payment settles. Every
  path fails toward the status quo, so a dispute can never freeze a payment
  forever.

If you disagree with the ruling you can **appeal** to the whole electorate of
established members, which suspends the ruling while they vote. If no jury
can be seated at all, a party can **escalate** straight to the electorate.
Both run on bounded windows and lapse the same way.

## If you are drawn as a juror

You may be drawn for a dispute you have nothing to do with. Nothing tells you,
and you cannot yet act on it: the app opens a dispute only from your own
payments, and the command-line wallet has no command to rule with. The same is
true of a vote on an appeal or escalation. Only the station's own wallet can
rule, from the station console.

[Equivocation cases](../organizers/disputes.md#equivocation-cases) are
different. You can rule on those in the app and from the command-line wallet.

## Good habits

- **Look at pending payments each day** while the community is new. The
  window is short by design.
- **Contest, then talk.** Contesting costs nothing and preserves your
  position. Most disputes get resolved by the two people before the jury
  does anything, and a rejected or lapsed dispute has no consequence for the
  person who raised it.
- **Confirm carefully in the first place.** Confirming is the moment you put
  your standing behind the trade. Nearly every upheld dispute traces back to
  a confirmation that should not have happened.
