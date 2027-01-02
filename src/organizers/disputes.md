# Disputes

A payment can be contested while it is confirmed but not yet settled. This
page explains what happens next, so organizers can explain it to members and
then stay out of the way.

> **Members who use the phone app cannot rule on a contested payment yet.** The
> app today shows a juror no case. The next version will, and it is not
> published. A member with the command-line wallet is told about a case and can
> rule, appeal and vote. A decision takes two rulings. So where the called
> jurors use the phone app, expect a dispute to end with the payment standing.
> Tell your members this before they trade.

## Who can do what

| | Command-line wallet | Phone app today |
| --- | --- | --- |
| Raise a dispute, answer one | Yes | Yes, from its own payment |
| Be told that a case needs you | Yes, at `sync` | No |
| Rule as a juror | Yes | No |
| Appeal | Yes | Yes, from its own payment |
| Vote on a dispute | Yes | No |
| Rule on an [equivocation case](#equivocation-cases) | Yes | Yes |

"Today" means an app built before 2027-01-01. The next version adds the rest.
The station wallet rules and votes with `rrn dispute`, for itself only.

## Raising a dispute

Either party to a confirmed payment can contest it during its settlement
window, from the app or the command line. Contesting **freezes settlement** of
that one payment; nothing else is affected. The disputer writes a short reason
and may attach a fingerprint of evidence held elsewhere. The other party may
file one response.

From a laptop the commands are `rrn wallet dispute list`, `show`, `raise`,
`respond`, `rule`, `appeal`, `escalate` and `vote`. See [Disputes from a
laptop](../members/using-a-computer.md#disputes-from-a-laptop).

If the station is restored from a backup made before the dispute, the dispute
is lost and the payment can settle, so tell members to [check after a
restore](../operators/backups-and-key-recovery.md#backups).

## Who sees a dispute

| Who | What they see, and when |
| --- | --- |
| The two parties | The payment and what each side wrote. |
| A juror | The same, from the call until the case closes. |
| A voter in a community vote | The same, while the vote is open. Everyone in the dispute sees the running count. |
| Any other member | Nothing. The station answers as if there were no such payment. |
| Whoever runs the station | Every open case whole, including how each juror voted (`rrn dispute show`). |

While the jury is out, a juror sees their own ruling and no count. Once two
rulings agree, everyone in the dispute sees the count. No member is told a
juror's name, before or after. In a small community members can guess, and a
unanimous count then says how each ruled.

Once a case closes, the two parties can still read it with `rrn wallet dispute
show`, with the count and no juror's name. No juror or voter can. The app does
not show a closed case; the payment's own screen shows how it came out. The
records stay in the station's history, and anyone who hosts a read-replica or
can open a backup reads them all.

## Who is called

Members are called in an order drawn by lot, weighted by standing, in three
groups. A later group is called only when the earlier ones are used up. The
parties are in none.

1. **Established members with no tie** to either party.
2. **Established members with a tie.** A member is tied if they vouched for a
   party, or if a party vouched for them before they were established and they
   are not a founder.
3. **Founders who are not established members.** The station's own identity is
   never one of them while the community has three or more established
   members.

While the community has fewer than three established members, its founders
count as established here: they are called in the first two groups, they vote
on appeals, and they can re-seat a case. Every new community starts this way,
and can [fall back to it](how-decisions-get-made.md#bootstrap-grace).

## When the jury starts and ends

- **Nobody is called until the other side has answered,** or two days have
  passed.
- **Three members are called.** For each one who has not ruled after three
  days, one more is called. A late juror can still rule.
- **The first three rulings are the jury,** and two that agree decide.
- **After 14 days with no two rulings that agree,** the case lapses and the
  payment stands. There is no community vote in its place.

## What a ruling does

A juror chooses to cancel the payment or to let it stand. A cancelled payment
moves no balances.

**Only a false confirmation costs standing.** A cancelled payment counts
against the member who accepted the payment or the payment request, unless that
member raised the dispute. It never counts against the other side. At most one
such penalty a week counts between the same two members in the same roles.

Tell members the limits of that rule:

- A seller who cheats through a payment request loses the money and no
  standing.
- A member who accepted something false and disputes it before the other side
  does loses no standing either.
- Several members together, or one person with several identities, can each
  cost a member one penalty a week.
- Raising a dispute in bad faith costs nothing.

## Appeals

The side a ruling went against can appeal it to all established members other
than the two of them. The winning side cannot. The station also refuses an
appeal while fewer than two members can vote on it: there is then none to make,
and the ruling stands unless two become able to vote within the two days.

- The losing side has **two days** from the ruling to appeal, and the vote runs
  **five days** from the appeal. Both run in full whatever day the ruling came, so a
  payment can stay frozen for 21 days.
- **The ruling stands unless** the votes against it outnumber the votes for it,
  there are at least three against (two where fewer than five can vote), and
  those against are at least 30 % of those who can vote. A tie or an empty vote
  changes nothing.

Where fewer than two members can be called, either party may ask the
established members instead. Cancelling the payment then needs the same three
things, so it rarely happens. A dispute can go to the community only once, so
the station does not open the vote while fewer than two members can vote. It
refuses and records nothing, and either party can ask again until day 14.

The cost: until two members can vote, neither party can end the dispute early,
and the payment stays frozen until day 14.

**A vote reaches only some members today.** The command-line wallet lists it for
each member who can vote. The phone app does not, so where most members use it,
expect the jury's ruling to stand.

## What the rules cannot stop

- **The operator can shop for a jury.** Whoever can read the whole log, the
  operator or a replica host, can try wordings of a dispute and see which jury
  each would call. Members cannot. **Do not host a replica with a member who
  trades.**
- **Vouching can move people down the order** if it is done early.
- **Parties are not told who was called,** but in a small community they can
  guess, and can lean on whoever they guess.
- **A small group can overturn a ruling** if the others stay away: two of four
  voters, or three of ten.
- **A party who lost can delay the result** by appealing.

## Equivocation cases

One kind of case is opened by the station rather than a member: **provable
equivocation**, when records signed by one member break a promise that others
relied on: offline payments that add up to more than their headroom
certificate's limit, or past what they declared when they returned it. The
member's standing drops to nothing immediately, and a jury case opens. Two
copies of one wallet signing different records is not equivocation: it costs no
standing and opens no case.

**The case is public among members. The proof is not.**

- Every member can see who is accused, on what ground, and where the case
  stands.
- Only the accused, the members who were to be paid, and the jurors of the
  current round can read the signed records that prove it. For a decided case
  that is the round that decided it. The records are usually payments, with
  amounts and notes.
- A juror sees only their own ballot.
- A juror sees the proof before voting, in the phone app and in `rrn wallet`,
  which checks each record itself. In `rrn wallet`, tell jurors to run `show`
  first: `rule` signs without asking. For spending past a certificate's limit,
  the limit is not among the records, so they do not by themselves show that
  it was passed.

Three members are called, and one more for each who has not voted after three
days. They are called in the same order, by their ties to the accused. The
accused and the members who were to be paid are never called. There is no
response to wait for. The first three ballots are the jury,
and two that match decide it. The jury either **confirms** the evidence or
**overturns** it, which lifts the penalty. The likeliest honest case for an
overturn is a member whose two copies spent one certificate between them. If
the 14-day window closes without a majority, the case **lapses and the penalty
stands**. Any established member other than the accused can then **re-seat**
it, which calls a new jury for a new round, even though that member may not
have seen the proof.

A juror rules, and a member re-seats a lapsed case, in the app under
**Community → Equivocation cases**, or from their own wallet on a computer with
`rrn wallet equivocation`. Each signs with their own key. The command-line
wallet tells a called juror at `sync`. The phone app today does not, so ask
those members to look at the list when a case opens. The operator's `rrn dispute
equivocation` casts only the station wallet's ballot, and only if that wallet was called. It can be called only
while there are fewer than three established members and the Charter names it a
founder. After that, a ruling needs two members who rule with their own keys.
See
[Rule on an equivocation case](../members/using-a-computer.md#rule-on-an-equivocation-case).

## What organizers should do

- **Explain the window.** Most bad outcomes are a member who noticed a problem
  after settlement, when it was final.
- **Help the two people settle it.** Where jurors cannot rule, an agreed
  payment back is the remedy that works.
- **Do not lobby jurors.** Who sits is drawn by lot, and the reasoning is
  theirs.

The authoritative rules are
[ADR-0014](https://github.com/railroad-network/station/blob/main/docs/adr/0014-phase-1-dispute-resolution.md),
[ADR-0025](https://github.com/railroad-network/station/blob/main/docs/adr/0025-equivocation-dispute-cases.md),
[ADR-0043](https://github.com/railroad-network/station/blob/main/docs/adr/0043-a-jury-nobody-chooses-and-that-can-finish.md),
[ADR-0044](https://github.com/railroad-network/station/blob/main/docs/adr/0044-a-case-is-seen-by-the-people-in-it.md),
[ADR-0045](https://github.com/railroad-network/station/blob/main/docs/adr/0045-an-appeal-needs-votes-against-the-jury.md),
and
[ADR-0046](https://github.com/railroad-network/station/blob/main/docs/adr/0046-only-a-false-confirmation-costs-standing.md).
Where ADR-0014 differs from a later one, the later one applies.
