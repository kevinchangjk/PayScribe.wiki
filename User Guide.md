# PayScribe User Guide

Welcome to **PayScribe**!

Here, we will take a look at the various ways that **PayScribe** can help you when it comes to payment tracking.

## Table of Contents

1.  [Using the Bot](#using-the-bot)\
    a. [Adding into Chats](#adding-into-chats)\
    b. [Interacting with the Bot](#interacting-with-the-bot)
2.  [Commands](#commands)\
    a. [Start](#start)\
    b. [Help](#help)\
    c. [Add Payment](#add-payment)\
    d. [Pay Back](#pay-back)\
    e. [View Payments](#view-payments)\
    f. [Edit Payment](#edit-payment)\
    g. [Delete Payment](#delete-payment)\
    h. [Balances](#balances)\
    i. [Total Spendings](#total-spendings)\
    i. [Settings](#settings)\
    j. [Cancel](#cancel)
3.  [Payments](#payments)\
    a. [Payment Details](#payment-details)\
    b. [Splitting the Total](#splitting-the-total)
4.  [Group Balances](#group-balances)\
    a. [Mechanism](#mechanism)\
    b. [Currency](#currency)
5.  [Bot Settings](#bot-settings)\
    a. [Time Zone](#time-zone)\
    b. [Default Currency](#default-currency)\
    c. [Currency Conversion](#currency-conversion)
6.  [FAQ](#frequently-asked-questions)
7.  [Appendices](#appendices)\
    a. [Supported Time Zones](https://github.com/kevinchangjk/PayScribe/wiki/Time-Zones)\
    b. [Supported Currencies](https://github.com/kevinchangjk/PayScribe/wiki/Currencies)

## Using the Bot

**PayScribe** can be found at [@PayScribeBot](https://t.me/PayScribeBot).

**PayScribe** is designed to be used in group chats, in isolation from other chats.
That means that if you use **PayScribe** in two different group chats, **PayScribe** will have no memory of what one group chat is doing while it is assisting you with the other group chat.

Like other Telegram bots, you can start by adding the bot into a group chat of your choice, then interacting with the bot through its commands, or by addressing the bot in your messages.

### Adding into Chats

You can directly add the bot into any group chat by entering the group chat profile, and adding the Telegram username "@PayScribeBot".

Otherwise, you can also message "@PayScribeBot", click on the bot profile, and add the bot into your group chat.

#### Admin Rights

**Note**: **PayScribe** is not meant to have admin rights in a group. You can still enable admin rights for the bot, but this will likely not be a desired result.

Do note that by default, Telegram bots will have <a href="https://core.telegram.org/bots/features#:~:text=Privacy%20mode%20is%20enabled%20by,this%20change%20to%20take%20effect" target="_blank">Group Privacy</a> enabled, which means that they can only access messages that are directed towards them in some way. To interact with the **PayScribe**, users will have to call the bot's commands, or directly reply to the bot's messages.

If you notice that **PayScribe** is responding to every message sent in the group, that means that the bot has been given admin rights, and can thus access every message in the group. Revoke the bot's admin rights for normal usage.

#### Direct Message Chat

You can also talk to **PayScribe** in the DMs. The bot will be able to perform the same functionality.

However, if you are keeping track of payments with other people who are also using Telegram, it is highly recommended to simply add the bot into a group chat with all the involved persons. This would keep all records shared and transparent for your group.

### Interacting with the Bot

There are two main ways of interacting with the bot:

1. Call a bot command. These are detailed below.
2. Reply to the bot's messages. By default, **PayScribe** cannot read a message in a group chat unless the message is addressed to the bot.

Therefore, when entering information for your payments, settings, etc. take note that you have to reply to the bot for the bot to read your message.

## Commands

### Start

`/start`

This starts the bot. However, there is no actual setup involved, so calling this command will have **PayScribe** give a nice self-introduction.

### Help

`/help`

The help command contains basic guidance on how to use the various commands, as well as overall usage.

Additionally, it contains a link to this User Guide, for whenever you need to refer to this page again.

### Add Payment

`/addpayment`

This is the main command used to add a new payment record to the chat.

In accordance to the components that make up a payment record, **PayScribe** will ask you for details on each component, and at the end, you can choose to go back and edit the details, or to confirm.

Once the payment is confirmed, the balances in the chat will be re-calculated and sent to the chat. You can also view the new payment under `/viewpayments`.

At any point in time, you can also use `/cancel` to cancel the operation.

### Pay Back

`/payback`

After oweing other users in the group, you may want to pay them back.
This is a simplified command used to record down that act of paying back someone else.

In essence, this functions the same as the "Add Payment" command right above, but it varies in the following ways:

- The description is provided by default to be "User paid back!"
- The payer can only be you (the one calling the command)
- Specifying the amounts paid is done only by exact amounts

As such, the Pay Back command is a special command meant to be used as a way for users to record down that they themselves have paid exact amounts to others.
Of course, after the payment has been confirmed, you can also edit any of the details, as with any other payment record.

At any point in time, you can also use `/cancel` to cancel the operation.

### View Payments

`/viewpayments`

With this command, **PayScribe** will retrieve all payment records for the chat, and display them to you in a paginated format.

Currently, the bot displays 5 at a time. You can navigate forward and backward by clicking on the buttons presented.

### Edit Payment

`/editpayment`

This command can only be called after the "View Payments" command.

When calling this command, **PayScribe** will ask for which payment to edit, and this is dependent on the payments currently displayed after calling "View Payments" and navigating the pages.

When editing the payment details, you can choose to edit zero, all, and any of the details, so long as you confirm the changes at the end.

At any point in time, you can also use `/cancel` to cancel the operation.

### Delete Payment

`/deletepayment`

This command can only be called after the "View Payments" command.

When calling this command, **PayScribe** will ask for which payment to delete, and this is dependent on the payments currently displayed after calling "View Payments" and navigating the pages.

The payment details will be displayed, and you can choose to cancel or to confirm the deletion.

At any point in time, you can also use `/cancel` to cancel the operation.

### View Balances

`/viewbalances`

With this command, **PayScribe** calculates and displays the most updated balances for the group.

### Total Spendings

`/totalspendings`

This command displays a summary of the current total spendings, comprising of the following items:

**Total Group Spending**: The total amount of money that the whole group has spent
**Total Individual Spending**: The total amount of money each user has spent, out of the **total group spending**
**Total Amount Paid per Individual**: The total amount of money each user has paid on behalf of the group

**Note**:

To clarify, the **total individual spending** is the portion of the **total group spending** that each user has used, and represents the amount that the user is supposed to have expensed.
On the other hand, the **total amount paid per individual** is the amount of money that the user has actually paid out, and represents the amount that the user has already expensed.

Then, the current balance of each user is the **total amount paid** minus the **total individual spending**.
If you have paid more than your share of the group spending, you are owed money by others.

#### Currencies

As **PayScribe** supports multiple currencies, the bot will display the summary in multiple currencies.

The default summary is dependent on your group settings, notably, whether **Default Currency** is set, and whether **Currency Conversion** is enabled.

- If **Currency Conversion** is enabled, then the default summary will have all currencies combined and converted into the default currency.
- If **Currency Conversion** is disabled, but **Default Currency** is set, the default summary will show the default currency.
- If neither setting is on, then the default summary will show the spendings for "No Currency".

Regardless, you can always switch around to the other currencies after the first summary has been displayed, with the buttons below the message.

Do note that the option for a summary converted to a single currency is only available if **Default Currency** is set.

### Settings

`/settings`

You can use this command to configure the [bot settings](#bot-settings).
These settings will be reflected and active for all users in the group chat.

At any point in time, you can also use `/cancel` to cancel the operation.

### Cancel

`/cancel`

The cancel command stops whatever ongoing operation there is (if there is one), and returns the bot to the normal state.

You can use the cancel command at any point while performing these operations:

- Add payment
- Pay back
- Edit payment
- Delete payment
- Settings

Outside of these operations, **PayScribe** will not recognise there being anything to cancel.

## Payments

Payment records are what **PayScribe** tracks in order to function.

### Payment Details

A payment comprises of the following items:

- **Datetime**: The date and time of the payment. This is affected by the bot setting: [Time Zone](#time-zone).
- **Description**: A text description of the payment.
- **Payer**: The Telegram username of the user who made the payment. This does not need to be the sender.
- **Total**: The currency and total amount of the payment. The currency can be left blank, if you do not wish to specify.
- **Split**: The distribution of the total amount of the payment.

Take note that one payment can only be in a single currency.

### Splitting the Total

When specifying the split of the payment, there are three provided methods of doing so:

1. **Split by Equal Amounts**

This divides the total amount equally among the users who are specified.
If the payer is involved as well, the payer's username should be included in the list.

This is the most straightforward method of splitting amounts, good for situations such as fairly splitting purchases or costs.

**Example**:

Alice, Bob, and Charles buy $20 tickets to a show.
Alice pays for all three of them, and when it comes to splitting, she decides to split by equal amounts.

For the users sharing the cost, she enters:

@Alice\
@Bob\
@Charles

This splits the $60 total evenly among the 3 of them, giving each of them $20 of the cost.

2. **Split by Exact Amounts**

With this, you specify exactly who is sharing the cost, and what amount they share.

If the payer is involved as well, you can include the payer's username and amount.
Even if you don't, the payer is assumed to be covering any leftover amount.

**PayScribe** will notify you if the sum of the amounts given exceeds the total.

**Example**:

Alice, Bob, and Charles make $20, $10, and $5 purchases at a market respectively.
Alice pays for all three of them, and when it comes to splitting, she decides to split by exact amounts.

She then enters:

@Alice 20\
@Bob 10\
@Charles 5

She could also have entered:

@Bob 10\
@Charles 5

This would have resulted in the same outcome, as **PayScribe** would automatically assign the remaining $20 to Alice, the payer.

3. **Splitting by Proportions**

This is a slightly more complicated method, though much more powerful.

With this method, you specify which users are sharing the cost, and what proportion of the total amount they share.

If the payer is involved as well, the payer's username and portion should be included.

The total amount will then be split among the specified users according to the relative proportions they are assigned to.

**Example (Sharing uneven number of items)**:

Alice, Bob, and Charles buy 20 apples at a grocery store for $10.
Alice keeps 10, Bob keeps 7, and Charles keeps 3 of the apples.
Alice pays for all three of them, and when it comes to splitting, she decides to split by proportions.

She then enters:

@Alice 10\
@Bob 7\
@Charles 3

**PayScribe** will sum up the proportions, recognise that there are 20 "portions", and calculate that each "portion" is worth $0.50.
Then, Alice will be given 10 "portions" of $0.50, or $5, Bob will be given 7 "portions" of $0.50, $3.50, and so on.

**Example (Payment involving taxes/tips)**:

Alice, Bob, and Charles have dinner at a restaurant, their meals being $10, $12.50, and $15 respectively.
Alice pays for all three of them, leaving a 15% tip as well.
When it comes to splitting, Alice knows that she can split by exact amounts, but she doesn't wish to calculate the addition of the 15% tip herself.

Alice chooses to split by proportions and enters:

@Alice 10\
@Bob 12.5\
@Charles 15

**PayScribe** will sum up the proportions, thus calculating the original subtotal of the meal.
Given the grand total of the meal (including the 15% tip), **PayScribe** can then assign each person their fair share of the grand total according to their original meal costs.

## Group Balances

Balances are representations of how much each user owes one another in the group.

### Mechanism

The balances are updated with every new payment entry, every amendment to a previous payment entry, and every pay back.

When such a change occurs, **PayScribe** will calculate the new balances from the most recently computed balances, using an algorithm to simplify the number of debts in total.
Thus, you may notice that **PayScribe** says you owe someone you didn't owe before.

That is a very common occurrence. Please trust in the algorithm, and that the balances are correct.

### Currency

By default, balances for different currencies are kept separate. This includes balances without currency specified.

However, with [Currency Conversion](#currency-conversion), you can configure **PayScribe** to calculate balances in a single currency, thus simplifying your debts even further.

## Bot Settings

Currently, there are three bot settings that can be configured per chat. These settings are group chat wide, and apply for every user in the chat.

### Time Zone

You can set a common time zone for everyone in the group.

This mainly helps with the display of the payment datetime, making it local to the group.

In order to set the time zone, you would need to enter a tag corresponding to your time zone.
To find the correct tag, please refer to the [list of supported time zones in the appendix](https://github.com/kevinchangjk/PayScribe/wiki/Time-Zones).

### Default Currency

**PayScribe** [supports multiple currencies](https://github.com/kevinchangjk/PayScribe/wiki/Currencies).

Usually, when making payment records, you can specify the currency of the cost explicitly by using the ISO 4217 code of the currency.

However, you can also choose to leave it out, thus working with amounts that do not have a particular currency.

**PayScribe** thus offers the option to set a default currency for the group.
With this option enabled, whenever an amount is given without the currency, **PayScribe** will assume it uses the default currency.

**Note**: When changing the default currency (or disabling it), it will only affect future payments. All past payments made with default currency will not be changed.

### Currency Conversion

**PayScribe** [supports multiple currencies](https://github.com/kevinchangjk/PayScribe/wiki/Currencies).

When calculating the balances for a group, with multiple currencies involved, it can be a lot simpler to convert all currencies to a single currency.
This makes it much easier to pay back one another.

**PayScribe** thus offers the option to enable currency conversion, and automatically convert to a common currency when calculating balances.

**Using Default Currency**

The common currency is taken to be the "Default Currency", and so the setting for "Default Currency" must be enabled with a valid currency.

By default, the setting for "Default Currency" is disabled, and "Currency Conversion" is also disabled.
If "Default Currency" is disabled while "Currency Conversion" is enabled, "Currency Conversion" will automatically be disabled.

**Conversion Rates**

**PayScribe** fetches hourly updates on the exchange rates between currencies.
If you turn on currency conversion, you may notice that your debts fluctuate slightly even though no changes have occurred.

## Frequently Asked Questions (FAQ)

**Why isn't the bot responding to me?**

Have you checked that you are replying to the bot directly? By default, Telegram bots cannot access messages that are not directed to them. In this case, to get **PayScribe** to read your text, you will have to reply to the bot's messages.

**Why is the bot responding to everything?**

If you are facing this issue, chances are, you have given the bot admin rights! You can simply check your group settings, and revoke admin rights for **PayScribe**.

**Why does the bot say that I owe User XXX? They never paid for me.**

**PayScribe** uses an algorithm to simplify the debts of everyone in the group chat. You might see certain situations like this pop up, but they are very much expected.
This is how the bot helps to minimise the number of transactions you would need to pay back everyone.

## Appendices

- [Supported Time Zones](https://github.com/kevinchangjk/PayScribe/wiki/Time-Zones)
- [Supported Currencies](https://github.com/kevinchangjk/PayScribe/wiki/Currencies)
