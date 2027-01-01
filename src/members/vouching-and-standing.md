# Vouching and standing

There is no sign-up form and no identity check. You become a real member of a
community the way you would in a village: someone who is already known says
they know you.

## Vouching

A **vouch** is a signed statement from one member that another member's key
belongs to a real, known person. It is recorded in the community's history
like everything else.

**A wrong vouch does not lower your standing today.** The app asks for
**Reputation to stake**, and the command-line wallet takes `--stake`. The number
is recorded with the vouch, but nothing takes it from you. If the person turns
out to be a fraud, or a second key for someone who already has one, your score
does not fall.

Vouch only for people you actually know anyway, and expect the same of others:

- **Your vouch can open the door.** Once your vouch counts, the other person's
  standing counts in full. They can then become an established member, who
  votes and sits on juries.
- **You cannot take it back.** Neither the app nor the command-line wallet can
  withdraw a vouch, and it stays in the community's history, signed by you. It
  can start to count weeks later without asking you again. If you learn that it
  was wrong, tell your operator. If the key is not a real, separate person, the
  operator can revoke it as a fake, and its vouches, both given and received,
  stop helping anyone become established.

### Vouch early

A vouch counts once you are an established member yourself. If you are not yet,
your vouch **waits and starts by itself** when you get there. Nobody has to
vouch twice. If you are established and your vouch is still waiting, it starts
with your next settled trade or vouch.

One kind of vouch never counts: **one given before both of you had joined.**
Pairing with the station is joining. Wait until the other person has paired,
then vouch. If you vouched too early, vouch again.

Once a vouch counts, it goes on counting even if your standing later falls.

The command-line wallet tells you when a vouch does not count yet, or never
will. The phone app does not say.

To vouch, meet the person:

1. In the app, open **Community → Vouch for someone**.
2. Scan the QR code on their address screen. They open it with **Request** on
   their Home screen, or **Settings → Your address**.
3. Check that the short address your app shows matches the start and the end of
   theirs.
4. Write your statement, review the vouch, and tap **Sign & vouch**.

Vouching needs the station reachable; it is one of the few things you cannot
queue up offline.

You can give the person a name that stays on your phone. If their code carries
a name, the app shows it in quotation marks and uses it only if you tap **Use
that name**. To change or remove a saved name later, open **Community →
Vouches I've made**, tap the person, and use **Save name** or **Remove name**.

## When someone loses their phone or leaves

A lost phone, a departure or a death does not cost anyone else their vote. The
operator retires that key. It can no longer vouch, and it is left out of votes
and juries that start afterwards, except a founder's seat while the founders
hold the vote. The vouches it gave that already count stand, so the people it
brought in keep their place. A vouch that was still waiting does not start, so
that person needs a vouch from someone else.

If your own phone or laptop was stolen, see
[If your phone or laptop is lost or stolen](keep-your-keys-safe.md#if-your-phone-or-laptop-is-lost-or-stolen).

## Standing

**Standing** is the score the software computes for every member from the
history: vouches received and given, trades completed, and how recently, less a
penalty
for each confirmation that a dispute showed to be false. That penalty does not
fade.
Two things about it are unusual:

- **It is never stored, only computed.** Any station can replay the history
  and arrive at the same number. There is no field an administrator can edit.
- **The formula is the same everywhere.** No community can tune it. This is a
  deliberate choice so that standing means the same thing across communities
  when they eventually connect.

Your Standing screen shows your composite score and what feeds it. Other
members see your band and your score rounded down to a half point. Standing
decays slowly if you stop taking part, so it reflects who you are now, not who
you were.

## Established members

Once your standing crosses a threshold (a composite score of 2.0) and your
identity is anchored by vouches, you are an **established member**. Established
members are the community's electorate: they vote on proposals, sit in the jury
pool for disputes, and can be recovery holders for the station.

This takes at least seven weeks, because standing counts at most one event of
each kind a week. Being paid counts as well as paying: you confirm payments
made to you, and confirming builds standing.

A community with fewer than three established members is in **bootstrap
grace**: the founders join whoever is established as the electorate, so the
community can govern itself from day one. The app shows a banner while grace is
on. It ends when a third member is established, and it comes back if the count
falls below three again.

## Limits on new members

To make it expensive to flood a community with fake people, the software rate
limits how quickly a member can vouch and how fast a new identity can gain
standing. If a vouch is refused with a velocity message, wait and try later;
it is not personal.
