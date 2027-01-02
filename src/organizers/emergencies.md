# Emergencies

In a real crisis a week-long deliberation window is too slow. Emergency
governance lets the community **decide faster**, for a narrow class of
temporary measures, and deliberately does nothing else. It is the sharpest
capture lever in the system. Know exactly what it does before you touch it.

## Declaring one

An emergency does not exist because someone says so. A member signs a
**declaration** with a reason and a requested duration, and it activates only
once co-signatures from distinct members of the electorate reach **two thirds
of the electorate** (the author's own counts). One person, or a bare majority,
compresses nothing.

A declaration that never reaches the threshold expires after seven days.

### What works today

**Members cannot declare an emergency or co-sign one.** Neither the app nor the
command-line wallet can. Only the operator can sign a declaration, at the
station, with `rrn governance emergency-declare`, and with the tools that ship
the station's own signature is then the only one it can collect. The app does not
show a declaration, or that an emergency is in force.

So an emergency takes force in one setup only: [solo
bootstrap](start-a-community.md#run-the-signing-ceremony), where the station is
the sole founder and nobody ever becomes established. Anywhere else the station
refuses the declaration, or it stays pending until it expires.
Do not count on emergency powers in your community. The rest of this page
describes how they are designed to work.

## What it changes

Exactly one thing: the deliberation window for **emergency-kind proposals**
admitted while the declaration is active, compressed to **24 hours**. That is
the floor; a Charter cannot set it lower. Ordinary proposals keep their normal
window. The station takes an emergency-kind proposal only while an emergency is
in force, and only if its expiry is after its own vote closes.

Emergency-kind proposals also have a higher approval bar than ordinary ones,
and that bar does not drop.

## What it freezes and pins

- **The Charter is frozen.** No amendment and no replacement founding
  charter can be admitted or enacted while the emergency holds. The whole
  constitution, not one door.
- **The electorate is pinned** at the moment of activation. Nobody can be
  minted into it, or lose standing out of it, mid-crisis.

## What it never touches

Settlement windows, dispute windows, the debt floor, headroom certificates,
standing. A flood does not authorize economic restructuring.

## How it ends

By itself. The defaults:

| Rule | Value |
| --- | --- |
| Default duration | 72 hours |
| Longest single declaration | 7 days |
| Longest chain of renewals | 14 days, each renewal needing the full two thirds again |
| Cooldown after a chain ends | 14 days |

Every measure passed under an emergency carries an **enforced expiry**. If the
community wants it to last, it goes through the ordinary process afterwards.
The community can also lift an emergency early with the same two-thirds
threshold.

## Afterwards

The station produces an **emergency report**: who declared, who co-signed,
and every measure passed under it. Read it together when it is over. The
design relies on that review being possible, not on it being compulsory, so
make it a habit.

## What organizers should do

- **Rehearse once, if you can declare one at all.** See [What works
  today](#what-works-today). A rehearsal is a real emergency: it counts toward
  the renewals and the 14-day limit.
- **Check the station's clock first.** Every time limit is read from it. See
  [Keep the clock right](../operators/run-a-station.md#keep-the-clock-right).
- **Name the reason honestly** in the declaration. It is permanent.
- **Watch the renewals.** Two renewals back to back is a pattern, not a
  crisis.

The authoritative rules are [ADR-0023](https://github.com/railroad-network/station/blob/main/docs/adr/0023-emergency-governance-modes.md)
and [ADR-0027](https://github.com/railroad-network/station/blob/main/docs/adr/0027-emergency-declaration-activation-and-ttl.md).
