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
same community. Amendments need a higher bar than ordinary rules. See
[Changing the Charter](#changing-the-charter).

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

1. **Propose.** A member who can vote writes a proposal in the app: a title and
   a text, for everyone or for one area. See [Who can start a
   proposal](#who-can-start-a-proposal).
2. **Co-sign.** Other members endorse it. A proposal needs enough co-signers
   before it goes to a vote; this filters noise without letting anyone veto.
3. **Vote.** Established members cast ballots during a deliberation window,
   about a week for ordinary proposals.
4. **Tally and enact.** When the window closes, the station tallies the votes
   from the history. A passed statute is in force; a passed amendment becomes
   the new Charter.

Every step is a signed record. Anyone with the history can recompute the
result, and a station cannot fake a tally it did not derive.

**Tell members when a proposal is open.** No notification does. A member who
can vote sees it under **Needs you** on the Home screen when they open the app,
and every member finds it under **Community → Charter & proposals**.

In the app, a member co-signs or votes only after the phone has checked the
proposal's signed copy. The title, body, and kind on the screen come from that
copy. If the phone cannot check it, the app shows "This couldn’t be checked"
and offers no button to co-sign or vote.

### Changing the Charter

**No tool writes a Charter amendment today**: not the app, and no command, the
operator's included. So a community that uses these tools cannot change its
Charter once it is adopted. The community's [name](start-a-community.md#write-the-charter)
could not be changed even by an amendment.

The app can still co-sign and vote on an amendment that reaches the station. It
shows **This changes the charter**, then each change in plain words, then the
author's title and text, each marked **In the author’s words:**. The phone works
the list out itself from the signed records, so read that and not only what the
author says. Which Charter is in force is your station's word.

The app offers to co-sign or vote only when it could list the changes, the
amendment can take effect, and the Charter it was written to replace is still in
force. While it is open and one of these fails, the app says so:

| The app says | Meaning |
| --- | --- |
| `Working out what this changes…` | Wait. |
| `This app couldn’t work out what this changes, so you can’t sign it here.` | It could not compare the two Charters. |
| `This app couldn’t check which charter is in force, so you can’t sign it here.` | Your station has not said. |
| `This can never take effect.` | No vote can put it in force. |
| `The charter has changed since this was written, so it can no longer take effect, so you can’t sign it here.` | It was written to replace an earlier Charter. |

### Who can start a proposal

**Any member who can vote,** in the app: **Community → Charter & proposals →
Start a proposal**. During bootstrap grace that is the founders and the
established members. After it, the established members. The Charter must be
adopted first.

1. Write a title and the text. Leave **Applies to** empty for a rule for the
   whole community, or name the area it is for.
2. Read it as the others will see it. The app says how many co-signers it needs,
   how long it stays open, and when it starts if it passes.
3. Tap **Sign and send**. You cannot take it back, and you cannot co-sign your
   own.

A title holds 200 bytes, the text 16 KiB, and **Applies to** 200 bytes. A member
can have five proposals open at a time. A new proposal waits when the member's
[daily limit](../members/index.md#a-daily-limit-on-what-you-send) is used up.

While an emergency is in force, a member who can vote can also [propose a
measure](emergencies.md#measures-under-an-emergency), which is decided in a day.

**What members cannot start:**

- A Charter amendment. [No tool writes one](#changing-the-charter).
- Anything from `rrn wallet`, which can vote and nothing more here.

The operator can also propose at the station, with `rrn governance propose`, but
only while the station's own wallet is a voter: the Charter [names it as a
founder](start-a-community.md#name-the-station-or-not) and the community is in
bootstrap grace.

## Longer settlement windows

A community can agree to give everyone longer than 24 or 48 hours to contest a
payment, for example where power is unreliable. The community decides first: by a
statute where one can be voted, and otherwise by the founders together before
members start trading. Tell members the new times, then have the operator [set
them](../operators/run-a-station.md#longer-settlement-windows). A statute changes
nothing by itself. The defaults are the shortest a community may use.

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
