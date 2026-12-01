---
title: Taking payments offline, such as by bank transfer
category: Payments
tags:
  - payments
  - bank transfer
  - stripe
  - bookings
order: 50
description: Show customers your bank details or other ways to pay, and run without card payments if you'd rather.
pinned: false
---

## How it works

Each payment method can be offered to customers or not. Turn it on for a method like **Bank transfer** and customers see its instructions, such as your bank details, whenever they have something to pay.

You can offer offline methods alongside card payments, or stop taking payments online altogether. If you stop, customers book without paying and pay you the way your instructions say. You then record each payment yourself when it arrives.

Card payments save you the most admin: Muddy Booking marks bookings as paid for you. With offline payments, you check your bank account and record each payment by hand.

## Showing customers your bank details

Every account starts with **Bank transfer** and **Cash** payment methods. Customers don't see them until you offer them.

1. Click **Settings** in the left-hand menu.
2. Under **Payments**, click **Payment methods**.

![The Payment methods page, listing Bank transfer, Cash, and the Stripe account](../screenshots/payment-methods-final-1796147542698.png)

3. Click **Bank transfer** **(1)**.
4. In **Instructions** **(1)**, add your bank details. Say which reference customers should use, such as their booking reference, so you can match the payment to the booking.
5. Turn on **Offer to customers** **(2)**.
6. Click **Save changes**.

![The Bank transfer edit page, showing the Instructions field and Offer to customers switch](../screenshots/bank-transfer-edit-annotated-1796147508282.png)

Do the same for any other method you want customers to see, such as **Cash** with where to leave it. To add a new method, click **Add** on the **Payment methods** page.

Vouchers can't be offered this way. Customers use them by entering a code when they book.

## What customers see

When a customer has something to pay, they see a **How to pay** section with each method you offer and its instructions, plus their **Outstanding balance**. It appears:

- In the booking confirmation email, for a booking that isn't paid yet.
- On their booking page.
- On the page their **Pay now** links open, from emails and messages.
- On the invoice payment page.

If you take card payments too, customers can still pay by card on these pages.

## Stopping card payments

If you'd rather not take payments online at all, stop offering your Stripe account to customers.

1. Click **Settings** in the left-hand menu.
2. Under **Payments**, click **Payment methods**.
3. Click your Stripe account. It shows **Primary method for Stripe**.
4. Turn off **Offer to customers** **(1)**.
5. Click **Save changes**.

![The Stripe account edit page, showing the Offer to customers switch](../screenshots/stripe-edit-annotated-1796147535464.png)

Before you do, offer at least one offline method with instructions (see [Showing customers your bank details](#showing-customers-your-bank-details)). Otherwise customers are only told to get in touch with you to arrange payment.

### What changes

- **Booking**: customers are no longer asked to pay when they book. If your **Default payment collection method** in **Payment settings** is **Upfront**, bookings are confirmed without payment instead, as if it were **Deferred**. The same goes for customer group overrides. **Invoice** works as before, and customers see how to pay on the invoice.
- **Vouchers**: a voucher that only covers part of a booking is used up, the booking is confirmed, and the customer pays the rest offline.
- **Saved cards**: Muddy Booking stops charging saved cards for invoices.
- **Shop**: your shop is hidden from customers, because shop orders, gift cards and booking passes can only be paid online. Your shop settings are kept, and the **Shop** page shows a warning. See [Setting up your shop](setting-up-your-shop.md).
- **Menu**: **Stripe setup** and **Payouts** disappear from the left-hand menu.

To take card payments again, turn **Offer to customers** back on for your Stripe account. Everything above goes back to how it was, including your shop.

> Muddy Booking doesn't chase unpaid one-off bookings or cancel them for you, so keep an eye on what's outstanding. [Recurring bookings](recurring-bookings.md) can still be reminded and auto-cancelled if you've set that up, so record payments as soon as they arrive.

## Recording a payment

When a customer's payment arrives, mark it as paid.

1. Open the booking or invoice the customer paid for.
2. In the **Transactions** section, click **Record payment**.
3. In **Payment method**, choose how they paid, such as **Bank transfer**.
4. Check the **Amount**.
5. Click **Record payment**.

The payment shows in the **Transactions** list, and the booking or invoice is no longer outstanding.
