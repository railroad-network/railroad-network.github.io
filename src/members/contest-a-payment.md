# Contest a payment

Something went wrong with a trade: the goods never came, the work was not
done, the amount is not what you agreed, or you never made the payment at
all. If the payment is still in its settlement window, you can **contest**
it. This page is the member's side. The full rules are under
[Disputes](../organizers/disputes.md).

> **A jury has to act in time.** A case is decided only if two called jurors
> give the same ruling within 14 days. Otherwise the payment stands. So check
> before you accept, and if no jury decides, agree a payment back with the
> other person.

## When you can

Only while the payment is **accepted but not yet settled**: inside the
24-hour window for a Tier 1 payment or the 48-hour window for Tier 2, or inside
the [longer times](../organizers/how-decisions-get-made.md#longer-settlement-windows)
your community agreed on. After
settlement the payment is final, and the only remedy is a new payment the
other way, agreed between you.

Either party can contest: the payer or the receiver.

The time goes on running while the station is off. A charge from a [regular
service](the-marketplace.md#recurring-services) is not a payment, and cannot be
contested at all.

The window starts when the station receives the receiver's yes, not when you hand
something over. If you paid with a voucher, the seller can deliver the payment
while you are offline, and your time to contest runs all the same.

## How

In the app, open the payment from your transaction history and tap **Something
wrong? Raise a dispute**. Write a short reason, then tap **Raise dispute**. A
reason or a response holds at most 2,048 bytes, and the app says when yours is
too long.

The app offers this only once it has checked the payment's signed copy, and shows
you what that copy says before you send. If it cannot check it, there is no
button. Your station may be unreachable or too old: ask your operator. If the
app says that what your station lists doesn’t match the signed payment, take it
to your operator and an organizer before the time runs out.

From the command-line wallet it is
`rrn wallet dispute raise <tx-id> "<what went wrong>"`, then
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

Once the case closes, only the two of you can still read it. The app lists it
under **Your cases** on the Home screen for 14 days. After that the app has no
way to open it: reading it then takes the [command-line
wallet](using-a-computer.md) with your key on a computer, and `rrn wallet
dispute show <tx-id>`. So note the result within those 14 days. The records
stay in the community's history.

**Whoever runs the station sees everything,** including how each juror voted.
So does anyone who hosts a read-only copy of the station or can open a backup.
See
[What others can see](index.md#what-others-can-see).

## If someone contests yours

The app lists the case on your Home screen under **Needs you**, with the
date to answer by. With notifications and **Sync while the app is closed** on,
it can also notify you, but phones often stop that, so open the app to check.
That switch keeps a second copy of your key on the phone, which opens without
your passphrase. Read [what it
costs](../operators/keeping-phones-in-sync.md#the-per-phone-setup) before you
turn it on.
The payment shows as **Disputed** in your History too: open it and tap **View
dispute**. The app shows what each side wrote only after it has checked on your
phone that the person signed it for this payment. With the command-line wallet,
`rrn wallet sync` ends with a line for each case that waits for you.

You can file one **response**. You do not have to, but the jury is called as
soon as you answer, or after two days if you do not. Keep it factual: it is
signed by you and stays in the community's history. From the command-line
wallet it is `rrn wallet dispute respond <tx-id> "<your side>"`, then
`rrn wallet submit`.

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

Only the side the ruling went against can appeal it, to all the established
members except you two. If the jury cancels the payment, that is whoever did not
raise the dispute. If it lets the payment stand, that is whoever did.

An appeal is possible only while at least two members besides you two can vote.
Otherwise there is none to make, and the ruling stands unless two become able to
vote before your two days end.

- You have **two days** from the ruling to appeal. In the app, use **Appeal to
  the community** on the dispute screen. From the command-line wallet, look at
  the case with `rrn wallet dispute show <tx-id>`, then run `rrn wallet dispute
  appeal <tx-id>`, which signs without asking. Only the side that lost can.
- The vote runs **five days** from the appeal.
- **The ruling stands** unless more members vote against it than for it, at
  least three vote against it (two where fewer than five can vote), and those
  against are at least 30 % of everyone who can vote. A tie or no votes change
  nothing.

The payment stays frozen while this runs, up to 21 days in all.

If fewer than two members can be called for a jury, either of you can put the
dispute to the community instead, with **Ask the community** or `rrn wallet
dispute escalate <tx-id>`. Cancelling the
payment then takes the same votes, so it rarely happens. A dispute can go to
the community only once, so the station does not open the vote while fewer than
two members can vote. It refuses, and either of you can ask again before
day 14.

**The cost:** until two members can vote, neither of you can end the dispute
early, and the payment stays frozen until day 14.

Members who can vote find the case under **Needs you** in the app, or
with `rrn wallet sync`.

## If you are called as a juror

You may be called for a dispute you have nothing to do with.

- **In the app,** the case appears on your Home screen under **Needs you**,
  with the date to rule by. Open it, read what each side wrote, choose
  **Cancel the payment** or **Let the payment stand**, and confirm your choice.
  A ruling is final. A vote on an appeal works the same way.
- **With the command-line wallet,** `rrn wallet sync` and `rrn wallet dispute
  list` tell you. Read the case with `rrn wallet dispute show <tx-id>`, then run
  `rrn wallet dispute rule <tx-id> cancel` or `stand`. A vote on an appeal works
  the same way, with `vote` in place of `rule`.

[Equivocation cases](../organizers/disputes.md#equivocation-cases), where
someone spent past a certificate's limit, are different. You can rule on those
in the app and from the command-line wallet.

## Good habits

- **Look each day at the payments that have not settled** while the community is
  new. In History, they are under **All**. The window is short by design.
- **Contest, then talk.** Contesting costs you nothing, even if the dispute
  does not succeed, and it puts your complaint on record. Where no jury
  decides, the fix that works is a payment back that the two of you agree.
- **Accept carefully in the first place.** Accepting is the moment you put your
  standing behind the trade.
