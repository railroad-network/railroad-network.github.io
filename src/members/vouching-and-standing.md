# Vouching and standing

There is no sign-up form and no identity check. You become a real member of a
community the way you would in a village: someone who is already known says
they know you.

A **vouch** is a signed statement from one member that another member's key
belongs to a real, known person. It is recorded in the community's history
like everything else.

## If you vouch for a fake, you lose standing

Vouch only for someone you know to be a real, separate person. The operator can
end a member's key as a **fake**: not a real person, or a second key for someone
who already has one. Vouching for that key then costs you.

- **What you lose:** what your vouches for that key earned you, and 0.50 of
  **attestation accuracy** besides. That is the part of your standing built from
  the vouches and confirmations you sign, and 0.50 is what one upheld dispute
  costs. You lose it once for each fake, however many times you vouched for it.
- **What it can mean:** attestation accuracy is a quarter of your score, so
  0.50 of it is about 0.13 of the score that has to reach 2.0. If you drop below
  an [established member](#established-members), you are left out of votes and
  juries that start before you are back, unless you are a founder and the
  founders hold the vote. A vote already open, or a jury you were already called
  to, still counts you. A vouch of yours that is still waiting does not start
  until you are back, and outside [bootstrap grace](#established-members) you
  cannot confirm a payment of 5 Commons or more. In a young community one ending
  can do this to several members at once, usually for a week or two.
- **Who pays:** only the members who vouched for the fake key. Whoever vouched
  for you does not. A vouch that was still waiting costs the same as one that
  counted. A vouch given before both of you had joined earns nothing and costs
  nothing, and neither does one given after the key was ended.
- **When it is lifted:** only if the operator enrolls that same key again,
  because they were wrong. What your vouch earned comes back, but it no longer
  counts for the other person, so vouch for them again. The cost does not fade
  with time.
- **Nothing else that happens to the other person costs you.** A lost key that
  is retired, a key revoked without calling it a fake, and a member who goes
  past a certificate's limit cost their vouchers nothing.
- **Nobody tells you, and there is no appeal in the app.** Ask your operator,
  who can enroll the key again if they were wrong.

**Before you sign,** the app tells you to vouch only for a real, separate
person, and what a fake would cost you. The command-line wallet says what a
vouch could cost only once you have given it, so decide first there.

The rule is
[ADR-0051](https://github.com/railroad-network/station/blob/main/docs/adr/0051-vouching-for-a-fake-costs-standing.md).

## Vouching

Vouch only for people you actually know, and expect the same of others:

- **Your vouch can open the door.** Once your vouch counts, the other person's
  standing counts in full. They can then become an established member, who
  votes and sits on juries.
- **You cannot take it back.** Neither the app nor the command-line wallet can
  withdraw a vouch, and it stays in the community's history, signed by you. It
  can start to count weeks later without asking you again. If you learn that it
  was wrong, tell your operator. If the key is not a real, separate person, the
  operator can revoke it as a fake. Its vouches, both given and received, then
  stop helping anyone become established, and you [pay for having vouched for
  it](#if-you-vouch-for-a-fake-you-lose-standing).

### Vouch early

A vouch counts once you are an established member yourself. If you are not yet,
your vouch **waits and starts by itself** when you get there. Nobody has to
vouch twice. If you are established and your vouch is still waiting, it starts
with your next settled trade or vouch.

One kind of vouch never counts: **one given before both of you had joined.**
Pairing with the station is joining. Wait until the other person has paired,
then vouch. If you vouched too early, vouch again.

Once a vouch counts, it goes on counting even if your standing later falls.

The app tells you after you vouch, and under **Community → Vouches I've made**:
a vouch reads **Counts**, **Waiting to count**, **Not counting** or **Never
counts**. The command-line wallet tells you when you give a vouch that does not
count yet, or never will.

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

A lost phone, a departure or a death does not cost anyone else their vote, and
costs the people who vouched for that member nothing. The operator retires that
key. It can no longer vouch, and it is left out of votes
and juries that start afterwards, except a founder's seat while the founders
hold the vote. The vouches it gave that already count stand, so the people it
brought in keep their place. A vouch that was still waiting does not start, so
that person needs a vouch from someone else.

If your own phone or laptop was stolen, see
[If your phone or laptop is lost or stolen](keep-your-keys-safe.md#if-your-phone-or-laptop-is-lost-or-stolen).

## Standing

**Standing** is the score the software computes for every member from the
history: vouches received and given, trades completed, and how recently, less a
penalty for each confirmation that a dispute showed to be false, and for each
[fake you vouched for](#if-you-vouch-for-a-fake-you-lose-standing). Those
penalties do not fade.
Two things about it are unusual:

- **It is never stored, only computed.** Any station can replay the history
  and arrive at the same number. There is no field an administrator can edit.
- **The formula is the same everywhere.** No community can tune it. This is a
  deliberate choice so that standing means the same thing across communities
  when they eventually connect. Nothing can take your standing to another
  community yet. The history that is meant to carry it includes the disputes
  you lost and what vouching for a fake cost you, and tells its reader which
  side raised each of those disputes. It does not yet carry a penalty for going
  past a certificate's limit.

Your Standing screen shows your composite score and what feeds it. Other
members see your band and your score rounded down to a half point. Standing
decays slowly if you stop taking part, so it reflects who you are now, not who
you were.

## Established members

Once your standing crosses a threshold (a composite score of 2.0) and your
identity is anchored by vouches, you are an **established member**. Established
members are the community's electorate: they vote on proposals, sit in the jury
pool for disputes, and can be recovery holders for the station.

This takes at least seven weeks (see [Limits on new
members](#limits-on-new-members)). Being paid counts as well as paying: you
confirm payments made to you, and confirming builds standing.

A community with fewer than three established members is in **bootstrap
grace**: the founders join whoever is established as the electorate, so the
community can govern itself from day one. The app shows a banner while grace is
on. It ends when a third member is established, and it comes back if the count
falls below three again.

## Limits on new members

To make it expensive to flood a community with fake people, standing is slow to
build. It counts at most one event of each kind a week, so doing more in a week
does not raise it faster. A newcomer's score is also held down until a vouch
counts for them.
