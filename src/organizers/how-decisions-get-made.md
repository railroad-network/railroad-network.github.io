# How decisions get made

Everything a community decides is a signed record in the same history as its
payments. There is no separate admin database and nothing an operator can
change by hand. This page is the plain-language version of the governance
design; the authoritative rules are in the decision records linked at the
bottom.

## The layers

**The Charter.** The founding document: principles, rights, founders. Changing
it is a formal amendment that chains to the version it replaces, so treaty
partners in a future federation can verify they are still dealing with the
same community. Amendments need a higher bar than ordinary rules.

**Statutes.** The community's ordinary laws, passed through the normal proposal
process. A statute cannot contradict the Charter.

**Precedent.** Jury rulings in disputes are how the rules get read in
practice. Only the people in a dispute can see it, and once it has closed only
the two sides can, so a community that wants shared precedent has to talk about
cases itself, with the consent of the people involved.

## Who decides

The electorate is the **established members**: those whose computed standing
is high enough and whose identity is anchored by vouches. Standing is derived
from the history by one formula that no community can tune, so nobody can be
minted into the electorate by fiat.

### Bootstrap grace

A brand-new community has no established members. Rather than leave it unable
to govern, the software runs a **grace**: while fewer than three members are
established, the electorate is the founders plus whoever *is* established. The
app shows a banner while grace is on.

Grace is not a stage that a community passes once. The members are counted again
each time, so grace ends when a third member is established and **comes back**
if the count falls below three. That can happen when a member's standing decays,
when a member takes a dispute penalty or goes past a certificate's limit, or
when the operator ends a member's enrollment or [ends a key as a
fake](#ending-a-key-as-a-fake).

Grace can also end with nobody doing anything new. A vouch given early [starts
to count](../members/vouching-and-standing.md#vouch-early) when its giver is
established enough, and that can make several members established at once.

While grace is back, as an organizer expect this:

- **The founders named in the founding Charter govern again.** They can co-sign,
  vote, be called to juries, and vote on appeals. That includes the station's
  own wallet, if the Charter names it.
- **Every founder counts toward the quorum,** including one who has stopped
  taking part. A founder whose enrollment you ended keeps the seat too.
- **Any member can confirm a Tier 2 payment again,** whatever their standing.

In a small community, think about this before you ask the operator to end an
enrollment. [Retiring a lost or departed member's key](../operators/pair-phones-and-wallets.md#when-a-phone-is-lost-or-a-member-leaves)
costs nobody else their place, though that member no longer counts. Revoking a
fake can also cost other members theirs, if their standing counted only through
the fake's vouches. A vote already open keeps the voters it started with, so an
ended key can still vote on it.

### Ending a key as a fake

The operator can end a key as not a real, separate person. **Every member who
vouched for it then [loses
standing](../members/vouching-and-standing.md#if-you-vouch-for-a-fake-you-lose-standing).**
In a young community most members have vouched for most others, so one ending
can take the vote from several members and founders, usually for a week or two,
and bring grace back. A vote or a jury drawn meanwhile goes on without them.

As organizers:

- **Agree beforehand how you decide that a key is a fake.** There is no appeal
  in the app. The history shows the key and the date, not the reason or the
  evidence.
- **Do not end one just before a vote opens** unless it cannot wait. Waiting has
  a price too: a vote that opens first counts the fake.
- **Tell the members it charges,** and why. Nothing else tells them.
- **A member cannot have themselves declared a fake.** Somebody who wants to
  leave is retired, which costs their vouchers nothing.
- **If you were wrong, the operator enrolls the same key again.** The cost ends,
  and members vouch for that person again.

## The life of a proposal

1. **Propose.** Someone writes a proposal: a title, a body, and a kind (an
   ordinary statute, a Charter amendment, or an emergency measure). Today that
   is harder than it sounds: see [below](#who-can-start-a-proposal-today).
2. **Co-sign.** Other members endorse it. A proposal needs enough co-signers
   before it goes to a vote; this filters noise without letting anyone veto.
3. **Vote.** Established members cast ballots during a deliberation window,
   about a week for ordinary proposals.
4. **Tally and enact.** When the window closes, the station tallies the votes
   from the history. A passed statute is in force; a passed amendment becomes
   the new Charter.

Every step is a signed record. Anyone with the history can recompute the
result, and a station cannot fake a tally it did not derive.

**Tell members when a proposal is open.** Nothing on their phones does. They
find it under **Community → Charter & proposals**.

In the app, a member co-signs or votes only after the phone has checked the
proposal's signed copy. The title, body, and kind on the screen come from that
copy. If the phone cannot check it, the app shows "This couldn’t be checked"
and offers no button to co-sign or vote.

### Who can start a proposal today

**No member can.** The app has no screen for it, and neither does the
command-line wallet.

**Nobody can propose a Charter amendment**, the operator included. No tool
writes one.

The operator can propose a statute, an administrative rule or an emergency
measure, at the station, and only while the station's own wallet is a voter:

```sh
rrn governance propose "Quiet hours" "No power tools after 9pm."
```

That needs two things: the Charter [names the station as a
founder](start-a-community.md#name-the-station-or-not), and the community is in
bootstrap grace. Founders and established members then co-sign in the app, and
vote in the app or with the command-line wallet.

So a community whose Charter does not name the station cannot start a proposal
at all. A community that does can, until three members are established, and
again whenever grace comes back.

## Which clock counts

Phones sign proposals and ballots with their own clocks, which may be wrong or
lying. The station therefore anchors every window on the **admission clock**:
the time the station admitted the record, not the time the author claimed. A
ballot that arrives after the window closed does not count, no matter what
time is written on it.

## What organizers should watch for

- **Quorum by attrition.** If members drift away, the electorate shrinks and a
  few people can pass anything. Keep vouching and trading so the established
  pool stays broad.
- **The emergency lever.** It exists to decide faster in a crisis and does
  nothing else, but it is the sharpest tool in the box. Read
  [Emergencies](emergencies.md) before you ever need it.
- **Charter creep.** If you find yourselves amending the Charter often, the
  content belongs in statutes.

## Where the rules are written down

- [ADR-0012](https://github.com/railroad-network/station/blob/main/docs/adr/0012-charter-format-and-amendments.md):
  the Charter and how it changes.
- [ADR-0015](https://github.com/railroad-network/station/blob/main/docs/adr/0015-electorate-bootstrap-grace.md):
  bootstrap grace.
- [ADR-0009](https://github.com/railroad-network/station/blob/main/docs/adr/0009-universal-reputation-algorithm.md):
  the one standing formula.
- [ADR-0022](https://github.com/railroad-network/station/blob/main/docs/adr/0022-admission-clock-time-trust.md):
  the admission clock.
