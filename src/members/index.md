# What you can do

As a member you hold your own key, on your own phone, and the community's
station records what you sign. Nobody can move your balance, cast your vote,
or speak in your name without that key.

Here is what the app lets you do today, in the order you will meet it:

1. **Create a wallet** and get your `rrn1…` address. [Install the app](install-the-app.md).
2. **Join a community** by pairing with its station in person. [Join your community](join-your-community.md).
3. **Pay and get paid** in Commons, with a settlement window that protects
   both sides. [Pay and get paid](pay-and-get-paid.md).
4. **Vouch** for people you know, and build your own standing through trade
   and vouches. [Vouching and standing](vouching-and-standing.md).
5. **Back up your identity** with a recovery circle and an export, so a lost
   phone need not be a lost identity. [Back up and recover your keys](keep-your-keys-safe.md).
6. **Know what happens when the network is down**, and what a headroom
   certificate is for. The phone app waits for the station; the command-line
   wallet keeps signing. [When the network is down](when-the-network-is-down.md).
7. **Offer and find things** in the marketplace, agree a price, and pay for
   what you agreed. [The marketplace](the-marketplace.md).
8. **Contest a payment** that went wrong, respond when someone contests yours,
   and judge or vote when you are asked. [Contest a
   payment](contest-a-payment.md).
9. **Take part in governance**: read the Charter and, once you can vote,
   [start a proposal](../organizers/how-decisions-get-made.md#who-can-start-a-proposal),
   co-sign, vote, ask for or sign an
   [emergency](../organizers/emergencies.md), and propose a measure under one.
   See the organizers' section for how it works: [How decisions get
   made](../organizers/how-decisions-get-made.md).
10. **Use a laptop instead of a phone** if you have no Android phone, with the
    same identity model from a terminal. [Using a computer instead of a phone](using-a-computer.md).

> **Do not use this with real value.** This is pilot software. Trade with play
> stakes until an independent security audit says otherwise. See
> [Security and audits](../project/security.md).

**If your phone or laptop is stolen,** tell your operator at once, and do not
rebuild your key until you have read [these
steps](keep-your-keys-safe.md#if-your-phone-or-laptop-is-lost-or-stolen).

## What waits for you

**In the app,** the Home screen shows your balance first, then **Needs you**:

- a request for an emergency, or to end one, that you have not signed;
- the founding Charter, if you are a founder who has not signed it;
- each payment, and each request that you pay, waiting for your answer;
- each case that asks something of you;
- each proposal to co-sign or vote on.

Emergencies and proposals are listed only for a member who can vote. A
proposal open for voting reads **Vote on a proposal, if you have not yet**. The
app cannot tell whether you have voted. It remembers only the votes cast on
this phone, until it restarts, so one you voted on can be listed again.

With nothing to list, Home says **Nothing needs you**, with the time it checked
with your station. **Not everything could be checked** means that a read
failed: pull down to try again. You see all this when you open the app. An
emergency or a proposal sends no notification.

**On a laptop,** `rrn wallet transactions` lists payments and requests under
**waiting for your answer**, and `rrn wallet sync` ends with a line for each
case that asks something of you. Neither lists emergencies or proposals.

## Two things that are different here

**Your balance can be negative, and that is fine.** There is no bank issuing
Commons. When you are paid, your balance rises; when you pay, it falls. A
newcomer with nothing to sell but time simply starts by going a little negative
and works it back. There is a floor (20 Commons in debt by default) below which
your station refuses a payment you sign, so nobody can dig a hole the community
cannot absorb.

**Payments take a day or two to become final,** or longer if your community
agreed on that. A payment starts a clock when
its receiver accepts it. While the clock runs, either side can contest. When it
stops, balances move. This is on purpose: it is how the community catches
mistakes and fraud without a central authority. Do not expect instant finality,
and do not worry when an accepted payment is still waiting.

## A daily limit on what you send

The community's history keeps everything for good, so your station takes only
so much from each member in a day. Ordinary use stays far below it: a seller
who takes 200 payments in a day uses about a sixth of one day's share. A faulty
phone or laptop that sends the same thing over and over can reach it.

When your share is used up, these **wait** until some of it has come back:

- a payment, or a request to be paid, without a certificate
- asking for a certificate
- a vouch
- publishing, changing or closing a listing
- starting a proposal
- asking for an emergency
- asking about a listing, and messages about it

These are **still taken**:

- accepting a payment, and a payment against a certificate you already hold
- raising or answering a dispute, ruling as a juror, appealing and voting
- your ruling on an [equivocation
  case](../organizers/disputes.md#equivocation-cases), a case against a member,
  and asking for a new jury on one
- saying yes or no to a buyer, taking a yes back, signing up to a regular
  service and ending a contract
- co-signing and voting on proposals, and returning a certificate
- saying no to a payment or a request, and taking a request back
- signing an emergency, and asking or signing to end one

**The app does not keep what was refused.** It says that you have sent your
station as much as it takes from one member for now, and when to try again.
Send it again yourself after that. The [command-line
wallet](using-a-computer.md#when-your-station-takes-no-more-for-now) keeps a
waiting payment until you run `rrn wallet submit` again.

Trying too early does no harm and does not make the wait longer. Accepting or
voting in the meantime does make it a little longer, because those count too. A
conversation about a listing still closes after seven quiet days, even if your
next message was waiting.

If you did nothing unusual, tell your operator: something on your phone or
laptop may be sending on its own. The rule is
[ADR-0054](https://github.com/railroad-network/station/blob/main/docs/adr/0054-a-members-daily-write-allowance.md).

## What others can see

Your balance and your payment history are private from other members. The
station answers each member about their own money only. Some things are not
private:

- **A disputed payment** is seen by the people in it: the two of you, a juror
  from the call until the case closes, and a voter while a community vote is
  open. No other member is told it exists. See
  [Who can see a dispute](contest-a-payment.md#who-can-see-a-dispute).
- **A case against a member.** Spending past a certificate's limit, or past
  what was declared when it was returned, opens one. Every member can see who
  is accused, on
  what ground and where the case stands. Only the accused, the members who were
  to be paid and the jurors can read the records that prove it, which are
  usually payments with their amounts and notes.
- **Your standing.** Others see your band, and your score rounded down to a half
  point.
- **An emergency you ask for or sign.** Every member can see who asked. While it
  waits they see how many have signed, not who. Once it is in force they see who
  signed. If you ask to end one, every member sees that you asked.
- **Your listings.** Every member sees the price, the requirements and how many
  vouches you have received. For goods with a stock count they see the units
  left, so a fall shows a sale and, at the listed price, about what it paid. For
  a sold-out listing they see when the last sale settled.
- **Some things people carry for you.** The records you send to the station by
  paper, file or radio are sealed to it, and the receipt that comes back is
  sealed to you, so a courier can read neither. A payment voucher, a payment
  note, a certificate card and a recovery piece are **not** sealed. A member who
  hands your payment to the station with their own confirmation learns whether
  the station took it, and why not. See
  [Who can read what is carried](when-the-network-is-down.md#who-can-read-what-is-carried).

**Whoever runs the station can read everything:** every balance, payment and
note, and how every juror voted. So can anyone who hosts a read-replica of it, and anyone who can open a
backup or copy its database. Ask your community who those people are.
