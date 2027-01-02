# The marketplace

The marketplace is where the economy becomes daily life: what people have,
what people need, and the conversation that turns one into the other. It is
built into the app and the command line, and like everything else it is a
set of signed records in the community's history.

## Three surfaces

| Surface | What goes there | Example |
| --- | --- | --- |
| **Goods** | Physical things, counted | Eggs by the dozen, a spare bike wheel |
| **Services** | Time and skill, one-off or recurring | An afternoon of fencing, weekly childcare |
| **Commons** | Community-pooled resources at low or no cost | The tool library, the shared hall |

A Commons listing may carry a **negative price**: a subsidy, where the
community pays members to take part. Nothing else can.

Every listing has a **category** from a fixed list (agriculture,
construction, education, food, medical, tools, transportation, other) so that
needs can be matched to offers without guessing at words.

## Offering something

A **listing** is a signed offer: a surface, a category, a title, a
description, a price in Commons, availability, and optionally requirements. Requirements let you say that only members above a certain
standing, or only members of this community, may take it up.

After publishing you can change the price, description, and availability. You
cannot change the surface, category, title, or requirements; those are what the
listing *is*. The app publishes a listing with no expiry and cannot set one, so
it stands until you close it, or until a counted stock sells out. Close a listing when it no longer applies. A
change or a close applies to later inquiries only: see
[What a change does not undo](#what-a-change-does-not-undo).

Every member can see your listing's price and requirements, and how many
vouches you have received. A stock count is not private either: members see the
units left, so a fall shows a sale. See [What others can
see](index.md#what-others-can-see).

When you edit a listing of goods, the number you give is the units you have left
now. Only sales recorded after that come off it. If a sale settled while you
were editing, check the number afterwards. A sale that settles after a listing
closed or expired still comes off its stock, and does not reopen the listing.

A listing's track record is not something you write. The count of completed
trades against it is computed from settled payments that reference it, so
nobody can claim a history they do not have.

## Looking for something

You can **browse** the listings by surface, category, words, price cap, and the
provider's minimum standing. Search takes plain words. A listing matches if its
title, description, or category has any of them, and punctuation or words such
as `OR` have no special meaning. A search holds at most 256 bytes and 32 words,
and the app says when yours is too long.

The station also keeps **needs**: a category, a quantity, the most someone will
pay, and how long the need stands, with the **matches**, the listings that
answer it. Only the operator's console can post one. The app and the members'
command-line wallet cannot.

## Agreeing a price

An **inquiry** is the conversation between a buyer and a listing's provider.
The buyer opens it, accepting the listed price or making an offer, with a
message. Either side replies, with a counter-offer or without. The provider
closes it as **agreed**, at a price, or **declined**. A message holds at most
4,096 bytes; the app says when yours is too long and does not send it.

The inquiry is the place to sort out details: when, where, how many. Nothing
moves until it is agreed. A conversation closes after seven quiet days. With
notifications and **Sync while the app is closed** on, the app can tell you
about a new message, and that a conversation closes within a day. Phones often
stop that, so also look under **Community → Inquiries**.

### What a change does not undo

An inquiry keeps the listed price, and whether offers are invited, as they were
when the buyer opened it. Once something is agreed, it stays agreed, and a
running contract keeps going, even if the listing changes or closes or either
side's standing falls. The one exception is a yes to a [regular
service](#recurring-services), which runs out.

A listing's requirements are checked once, when the inquiry is opened. A
provider can still agree with a buyer whose standing has fallen since.

## Paying for what you agreed

Once an inquiry is agreed, the buyer **settles** it. That signs a payment at
the agreed price, linked to the listing, which the provider then accepts
like any other payment. The provider can [say
no](pay-and-get-paid.md#saying-no) instead, and then nothing is paid. Once
accepted, it settles after the usual window and appears in both members' history
naming the listing it paid for. See [Pay and get paid](pay-and-get-paid.md).

Only the buyer can settle an inquiry, and not twice while a payment for it
stands. If the provider says no in the app, the buyer is told and can send it
again.

In the app, the provider's whole address appears above the button, both to pay
and to set up a contract. Check it with them before you tap.

## Recurring services

For a service that repeats, such as weekly deliveries or a standing patrol,
the buyer signs a **contract** from an agreed inquiry instead of a one-off
payment. The contract records the terms, and the station charges the buyer each
time a period falls due. Either party can end a contract early, with its notice
and any early exit fee.

**A member cannot offer a regular service.** The app has no way to write one,
and the members' command-line wallet has no marketplace. Only the operator's
console can, with `rrn list --every`. A member can sign up to one.

**Look at the notice before you sign up.** The seller chooses it, and it can be
as long as 366 days. The app shows it, with any early exit fee, on the listing
and above **Set up recurring contract**.

- **A charge is not a payment.** You do not confirm it, and you cannot contest
  it. If the service is not delivered, your way out is to end the contract.
- **You are charged through the notice**, or to the end of the contract if that
  comes first.
- **Your debt floor does not stop the charges.** It limits how far below zero
  they take you. A charge that does not fit stays owed, and is taken as you
  earn again.

The seller's **yes lasts seven days**. The buyer sets up the contract in that
time, or asks again. Until the buyer has set it up, the seller can take the yes
back. In the app you see **Sign up by** with the date, and the inquiry shows it
if the seller took the yes back.

### A removed member's listings

When the operator ends a member's enrollment, that member's listings leave the
market. Nobody can ask about them, agree to them or sign up to them, and the
removed member cannot publish new ones. If the operator enrolls the same key
again, the listings that have not closed or expired meanwhile come back.

**A removed member can still be paid.** The station does not stop a payment to
them, and they can still confirm one that is waiting. Ask your operator before
you pay someone who was removed.

### If the other person has been removed

You may end a contract **at once, with no notice and no fee**, when the other
person has been removed: the operator ended their enrollment, by retiring or
revoking their key, or the community holds proof that they went past a
certificate's limit and no jury has lifted that. Charges already due are still
owed. It works even while a notice is running.

Nothing ends by itself, and the station tells nobody. The removed person gains
nothing: if they end the contract, they still give notice and pay the fee.
Unpairing someone's phone alone does not remove them. A contract you left this
way stays ended if they are enrolled again.

If you are the one who was removed, your phone may no longer reach the station,
and then you cannot stop your own charges. Ask the other side to end the
contract.

When you may, the app says **You may end this now, with no notice and no fee**
on the contract, and why. Tap **End this contract**. The button is there on a
contract that is already under notice too.

## Rules of the road

- **Describe honestly.** A listing is signed by you and lives in the history
  forever. So does a dispute over it.
- **Link the payment.** Settling from the inquiry, rather than paying the
  provider directly, records what the payment was for. That is what a jury
  sees if it is ever contested.
- **Standing requirements cut both ways.** You can require a minimum standing
  of buyers; providers with little standing will find fewer takers.
- **Not visible across communities yet.** Listings are local until federation
  arrives.
- **Listing and messages can wait.** If you reach the [daily limit on what you
  send](index.md#a-daily-limit-on-what-you-send), listings, questions and
  messages wait. Saying yes, signing up and ending a contract still go through.

## From the command line

The operator has the marketplace at the station console, under `rrn`: `list`,
`browse`, `need`, `matches`, `inquire`, `inquiry-reply`, `inquiry-close`,
`settle-inquiry`, and `contract`. These commands act as the station's own
wallet. For a regular service that wallet offers, `rrn show-inquiry
<inquiry-id>` shows the sign-up deadline as `sign_up_by`, in Unix seconds, and
`rrn inquiry-close <inquiry-id> --outcome declined` takes the yes back. The
members' command-line wallet has no marketplace, and the app cannot post a
need. The [command reference](../reference/cli/rrn.md#rrn-list) has every
option.

The data model is locked in
[ADR-0010](https://github.com/railroad-network/station/blob/main/docs/adr/0010-marketplace-data-model.md).
