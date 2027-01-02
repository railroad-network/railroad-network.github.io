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
   certificate is for. Today the phone app waits for the station; the
   command-line wallet keeps signing. [When the network is down](when-the-network-is-down.md).
7. **Offer and find things** in the marketplace, agree a price, and pay for
   what you agreed. [The marketplace](the-marketplace.md).
8. **Contest a payment** that went wrong, and respond when someone contests
   yours. The phone app cannot yet show a juror the case, so read the warning
   first. [Contest a payment](contest-a-payment.md).
9. **Take part in governance**: read the Charter, co-sign and vote on
   proposals. See the organizers' section for how it works: [How decisions get made](../organizers/how-decisions-get-made.md).
10. **Use a laptop instead of a phone** if you have no Android phone, with the
    same identity model from a terminal. [Using a computer instead of a phone](using-a-computer.md).

> **Do not use this with real value.** This is pilot software. Trade with play
> stakes until an independent security audit says otherwise. See
> [Security and audits](../project/security.md).

**If your phone or laptop is stolen,** tell your operator at once, and do not
rebuild your key until you have read [these
steps](keep-your-keys-safe.md#if-your-phone-or-laptop-is-lost-or-stolen).

## Two things that are different here

**Your balance can be negative, and that is fine.** There is no bank issuing
Commons. When you are paid, your balance rises; when you pay, it falls. A
newcomer with nothing to sell but time simply starts by going a little negative
and works it back. There is a floor (20 Commons in debt by default) below which
the software will not let you sign, so nobody can dig a hole the community
cannot absorb.

**Payments take a day or two to become final.** Confirming a payment starts a
clock. While it runs, either side can contest. When it stops, balances move.
This is on purpose: it is how the community catches mistakes and fraud without
a central authority. Do not expect instant finality, and do not worry when a
confirmed payment shows as pending.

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
