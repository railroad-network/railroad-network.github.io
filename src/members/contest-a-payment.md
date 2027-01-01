# Contest a payment

Something went wrong with a trade: the goods never came, the work was not
done, the amount is not what you agreed, or you never made the payment at
all. If the payment is still in its settlement window, you can **contest**
it. This page is the member's side. The full rules are under
[Disputes](../organizers/disputes.md).

> **Do not count on a contest to get your money back yet.** A jury has to rule.
> Today nothing tells a member that they were called to a jury, and neither the
> phone app nor the command-line wallet lets them find the case. So for now,
> expect a dispute to end with the payment standing. Check before you confirm,
> and if something is wrong, agree a payment back with the other person.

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
too long. From the command-line wallet it is `rrn wallet dispute`, then
`rrn wallet submit`: until you submit, the payment is not contested. Only the
command line lets you attach the fingerprint of evidence held somewhere else,
such as photos or a message thread, so it can be checked later.

Contesting **freezes that one payment**. Nothing else about your account
changes.

## Who can see a dispute

Only the people in it:

- **You and the other person.** You see the payment and what each of you wrote.
- **A juror,** from the moment they are called until the case closes.
- **A voter,** if the dispute is put to a community vote, while the vote is
  open.

The station tells no other member that the dispute exists.

While the jury is deciding, votes are hidden. A juror sees only their own
ruling. Once the jury has ruled, the people in the dispute see the count, but
no member is told who the jurors were or how each one ruled. In a small
community people can still guess.

Once the case closes, nobody can open it in the app. The payment's own screen
shows how it came out. The records stay in the community's history.

**Whoever runs the station sees everything,** including how each juror voted.
So does anyone who hosts a read-only copy of the station or can open a backup.
See
[What others can see](index.md#what-others-can-see).

## If someone contests yours

Nothing notifies you. The payment shows as **Disputed** in your History. Open
it and tap **View dispute**. The app shows what each side wrote only after it
has checked on your phone that the person signed it for this payment.

You can file one **response**. You do not have to, but the jury is called as
soon as you answer, or after two days if you do not. Keep it factual: it is
signed by you and stays in the community's history. Only the app can file it.
The command-line wallet has no command for a response.

## Who judges it

A jury of three members. The two of you are never on it.

**Who is called, and in what order.** Members are called in an order drawn by
lot, in which higher standing tends to come earlier:

1. Established members with no tie to either of you.
2. Established members with a tie: they vouched for one of you, or one of you
   vouched for them before they were established. A founder is not tied by your
   vouch.
3. Founders who are not established members yet.

While the community has fewer than three established members, as every new one
does, its founders count as established: they are called in the first two
groups, and they vote on appeals.

**When the jury starts.** Nobody is called until the other side has answered,
or two days have passed.

**A slow juror.** For each juror who has not ruled after three days, one more
member is called. The slow juror can still rule. The first three rulings are
the jury, and two that agree decide.

**Day 14.** If no two rulings agree within 14 days, the case closes and the
payment stands. There is no community vote instead.

## What a ruling does

- **Cancel the payment.** No balances move. The person who **accepted** the
  payment or the payment request loses some standing, because accepting it was
  their claim that the trade happened. If that person raised the dispute,
  nobody loses standing.
- **Let the payment stand.** It settles.

The same two people can cost the one who accepted at most one such penalty a
week.

**A limit to know.** If someone cheats you by sending you a payment request,
and you pay it, a cancelled payment gets your money back but costs them no
standing.

## Appeals

Either of you can appeal a ruling to all the established members except you
two:

- You have **two days** from the ruling to appeal. In the app, use **Appeal to
  the community** on the dispute screen.
- The vote runs **five days** from the appeal.
- **The ruling stands** unless more members vote against it than for it, at
  least three vote against it (two where fewer than five can vote), and those
  against are at least 30 % of everyone who can vote. A tie or no votes change
  nothing.

The payment stays frozen while this runs, up to 21 days in all.

If fewer than two members can be called for a jury, either of you can put the
dispute to the community instead, with **Ask the community**. Cancelling the
payment then takes the same votes, so it rarely happens. A dispute can go to
the community only once, so the station does not open the vote while fewer than
two members can vote. It refuses, and either of you can ask again before
day 14. The app does not yet say that this is the reason.

**The cost:** until two members can vote, neither of you can end the dispute
early, and the payment stays frozen until day 14.

**Today the other members cannot find the vote** in the app or the command-line
wallet. Expect the jury's ruling to stand.

## If you are called as a juror

You may be called for a dispute you have nothing to do with. Nothing tells you,
and you cannot yet act on it: the app opens a dispute only from your own
payments, and the command-line wallet has no command to rule with. The app's
dispute screen already asks a juror to choose **Cancel the payment** or **Let
the payment stand**, but you cannot reach it for someone else's payment. The
same is true of a vote on an appeal.

[Equivocation cases](../organizers/disputes.md#equivocation-cases), where
someone signed two things that conflict, are different. You can rule on those
in the app and from the command-line wallet.

## Good habits

- **Look at pending payments each day** while the community is new. The
  window is short by design.
- **Contest, then talk.** Contesting costs you nothing, even if the dispute
  does not succeed, and it puts your complaint on record. While jurors cannot
  rule, the fix that works is a payment back that the two of you agree.
- **Confirm carefully in the first place.** Confirming is the moment you put
  your standing behind the trade.
