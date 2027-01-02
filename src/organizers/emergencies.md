# Emergencies

In a crisis a week of deliberation is too slow. An emergency lets the community
**decide some things faster** for a few days. It moves no money. It is also the
sharpest capture lever in the system, so know what it does before you use it.

> **No version of the app is published yet**, and these screens have not been
> tried on a real phone. What follows describes the app as it is built from its
> source code.

**Asking for an emergency does not call for help.** If someone is in danger,
call or go to people now. No phone rings: a member sees a request only on
opening the app. The app warns **This does not call for help.** when you ask,
and on the Emergencies screen while a request waits.

**Know this first.** Declaring an emergency decides nothing by itself. It
freezes the Charter, warns members, and lets them propose
[measures](#measures-under-an-emergency) that are decided in a day.

## Who can

**A member who can vote**: an established member, or during [bootstrap
grace](how-decisions-get-made.md#bootstrap-grace) a founder or an established
member. You can ask for an emergency, sign one, propose a measure under it, and
ask to end it in the app.

The phone must **reach the station**, on the station's own network. Nothing is
signed offline, and `rrn wallet` can do none of this. The operator can sign at
the station with the station's own key, which counts only while that key is a
voter.

## Ask for one

1. Open **Community → Charter & proposals → Emergencies**.
2. **Look at what is already there.** If somebody has asked about the same
   thing, sign that request instead.
3. Tap **Ask for an emergency**. If something is already waiting or in force,
   the app shows it first, and you tap **Ask for a different one** to go on. Say
   what is happening and what it is about, and choose how long it should last: 1
   to 7 days.
4. Tap **Review**, read the screen, and tap **Sign and ask**. Your signature
   counts as the first. You cannot take the request back.
5. **Tell the other voters, out loud or by message.** No phone rings: they see
   it only when they open the app.

A member can have two requests waiting. The words are kept for good, so write
them plainly and honestly. If the app says you have [sent as much as your
station takes](../members/index.md#a-daily-limit-on-what-you-send) for now, ask
another voter to make the request. You can still sign it.

## Sign one

Open the same screen, read the request, and tap **Sign this request**. You
cannot take a signature back.

It takes **two thirds of the people who can vote**, rounded up, the asker
included:

| People who can vote | Signatures needed |
| --- | --- |
| 3 | 2 |
| 5 | 4 |
| 10 | 7 |
| 20 | 14 |

The emergency takes force the moment the last signature needed reaches the
station. A request that has not got there **7 days** after it was made expires.

## What others see

**While it waits**, every paired member can see what is happening, who asked,
for how many days, how many have signed out of how many needed, and until when
others can sign. **Not who signed.** For a voter who has not signed, the Home
screen lists it under **Needs you**, as **An emergency is asked for** or
**Asked to end an emergency**. **Charter & proposals** says how many requests
are waiting.

**Once it is in force**, the Home and Governance screens show **Emergency in
force**, what it is about, and when it ends. The Emergencies screen shows **who
signed**.

The app sends no notification for either. Whoever runs the station can read the
names at any time.

## What it changes

- **The Charter is frozen.** No change to it can be proposed or take effect
  while the emergency lasts.
- **An emergency measure can be decided in 24 hours** instead of the usual week.
  Nothing checks that it is about the emergency, so read each one, and vote no if
  it is not. **A decision still takes at least a day.**
- Votes on such a measure use the voters as they were when the emergency took
  force. Nobody can be added in the middle of the crisis.

## What it does not change

- **No money moves.** Settlement and dispute times, the debt floor,
  certificates and standing stay as they are.
- Ordinary proposals keep their ordinary times.

## Measures under an emergency

A **measure** is a proposal with a short vote and an end date. The station takes
one only while an emergency is in force. Any member who can vote can propose one
in the app.

1. Open **Community → Charter & proposals → Emergencies** and tap **Propose a
   measure**.
2. Write a title and the text. Under **Ends**, choose when the measure stops.
   The app offers the end of each day after the vote can close, and no later
   than 7 days after the emergency is due to end. With [two in
   force](#two-at-once), that means the one that took force first.
3. Tap **Review** and read the screen. It says how many co-signers the measure
   needs, that co-signing and voting close at least a day after you send it,
   until when it is in force if it passes, and what it takes to pass.
4. Tap **Sign and send**. You cannot take it back, and you cannot co-sign your
   own.
5. **Tell the other voters at once.** No phone rings, and they have one day to
   co-sign and vote.

They find it under **Community → Charter & proposals**, marked **Emergency**,
and co-sign and vote as on any proposal. It passes with two thirds of the yes
and no votes, if at least half of the voters voted; your Charter can ask for
more of either. It takes effect when its vote closes, with no delay, and **ends
on its own date**. To make it last, pass it again the ordinary way.

The operator can also propose one at the station, while the station's own key is
a voter: the Charter [names it as a
founder](start-a-community.md#name-the-station-or-not) and the community is in
bootstrap grace. This example ends the measure three days from now:

```sh
rrn governance propose "Open the shared pump" "Anyone may draw water from it." \
    --kind emergency --expires-at $(( $(date +%s) + 3*86400 ))
```

## End one

An emergency ends by itself at the time shown. To end it sooner:

1. On the Emergencies screen, tap **Ask to end it**. That is your signature, and
   **every member sees that you asked.**
2. The others who can vote tap **Sign to end it**. Members see how many have, not
   who.

It ends as soon as two thirds of those who could vote when it took force have
signed. A measure already passed keeps its own end date.

## Two at once

Two requests can both take force. The app warns that more than one is in force,
and **ending one leaves the other**. Only the one that took force first can be
ended; the next can be ended after it. A second emergency makes the crisis
powers last longer, so sign the request that is already there.

## The limits, and what a rehearsal costs

One request lasts 7 days at most. Emergencies that follow each other closely are
counted together:

- One that takes force **less than 14 days after the last was due to end**
  follows it.
- **At most three** can follow each other.
- Their days **add up to no more than 14**.

A request that would break a limit takes no effect when its last signature
arrives. The app says **This can’t take effect. Emergencies have run too long
lately.** It says so **only to the member who signed last**. In the app, the
request just disappears for everyone else, so that member should tell the
others. If the 14 days stopped it, ask again for fewer days. Otherwise wait
until 14 days after the last one was due to end.

The station lists such a request for seven days, with who asked and when it was
stopped, and not who signed. The phone app does not show this list. The operator
reads it at the station, under `stopped by the limits`, with the times in Unix
seconds:

```sh
rrn governance emergency-status
```

An operator who signs at the station is told at once.
`rrn governance emergency-declare` and `emergency-cosign` say what came of the
signature:

| It answers | Meaning |
| --- | --- |
| `in force` | The emergency has taken force. |
| `waiting: 2 of 3 signed` | It still needs signatures. The numbers are yours. |
| `ended` | A request to end has enough signatures. |
| `stopped by the limits: too many renewals in a row` | Too many have followed each other. |
| `stopped by the limits: over 14 days of emergencies declared in a row` | Their declared days would add up to more than 14. |

A stopped request takes no more signatures. `emergency-lapse` says `the
emergency has ended` when asking was already enough to end it.

**A rehearsal is a real emergency.**

- It counts for all the days asked for, even if you end it early.
- It is one of the three.
- A real crisis in the 14 days after it was due to end is counted as following
  it.
- The Charter is frozen while it lasts, and its words and who signed are on the
  record for good.

Ask for one day, and begin the words with "Drill".

## Afterwards

An emergency that has ended leaves the app's screens. The operator runs this at
the station:

```sh
rrn governance emergency-report
```

It lists each emergency, how many signed, every measure put forward under it,
and the requests that took no effect. Each measure has its result:

| The report says | Meaning |
| --- | --- |
| `passed` | The vote carried it. |
| `did not pass` | The vote did not carry it. |
| `still open` | Co-signing or voting is not over. |
| `never opened for a vote: too few co-signers` | It closed without the co-signers it needed. |

A measure put forward while two or three emergencies were in force is listed
under each of them. It is still one measure.

Read the report out together. Nothing makes anyone do this, so make it a habit.

## Before you need it

- **Show members the screen** before there is a crisis, and agree how you will
  tell each other that a request is waiting.
- **Keep the station's clock right.** Every time limit is read from it, and a
  station more than five minutes out refuses every phone, so nobody can ask or
  sign. See
  [Keep the clock right](../operators/run-a-station.md#keep-the-clock-right).
- **Update the station.** An app newer than its station says the station has to
  be updated before emergencies work.
- **Watch for renewals.** Two in a row is a pattern, not a crisis.

The authoritative rules are
[ADR-0023](https://github.com/railroad-network/station/blob/main/docs/adr/0023-emergency-governance-modes.md),
[ADR-0027](https://github.com/railroad-network/station/blob/main/docs/adr/0027-emergency-declaration-activation-and-ttl.md),
and
[ADR-0056](https://github.com/railroad-network/station/blob/main/docs/adr/0056-a-member-starts-a-proposal-or-an-emergency-from-their-own-device.md).
