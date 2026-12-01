---
title: "I built my own invoice generator with AI (and you can too)"
slug: ai-invoice-generator
date: 2026-12-17
issue: 5
description: I asked Claude to build me a private invoice tool that numbers, saves and downloads my invoices. Here is exactly how to get one for your business.
dek: Invoicing was the one bit of admin I never got efficient at. So I asked Claude to build me a private, branded invoice generator that remembers my invoice numbers and gives me a finished PDF. It took about ten minutes. Here is how to get your own, and the exact prompt to use.
guide_title: The build-your-own invoice tool kit
guide_segment: invoice-tool-kit
guide_pitch: The full prompt I used, a checklist of what to have ready, what a UK invoice must include, and a 5-minute test so your new invoice tool is right before you send your first invoice.
guide_points:
  - The complete prompt to build your own invoice tool with Claude
  - What to have ready before you start (10 details)
  - What every UK invoice must include
  - A 5-minute test before you send your first invoice
reel_instagram:
reel_tiktok:
status: draft
---
For years, invoicing was the one part of running my business I never got efficient at.

I'd open my last invoice, duplicate it, change the client, the amount and the date, and cross my fingers I hadn't reused a number. It worked, mostly. But it was never something I looked forward to, and every month it took longer than it should.

So I asked Claude, the AI assistant I already use for most of my business admin, to build me something better. Not another subscription, not another app to log into. Just a private, branded invoice generator that lives in my own Claude account, remembers my invoice numbers, and gives me a finished PDF in seconds.

It took about ten minutes. And because so many of you asked how I did it, here's the whole thing, so you can get one for your own business.

## What my invoice tool does

- **A simple form:** client, what the invoice is for, a description and the price.
- **A VAT switch:** on or off, depending on whether you charge it.
- **A live preview** that looks like a proper invoice, in my brand colours and fonts.
- **Automatic numbering:** one button gives the invoice the next number and saves it, so I never duplicate one.
- **Download as PDF**, ready to email.
- **A history list**, so I can download any past invoice again whenever I need it.

It's private to my Claude account. Nobody else can see my invoices unless I choose to share the link, and I won't.

## Before you start: what you need

A quick, honest note first, because I checked. To build a tool like this in Claude, you need a paid Claude plan (Pro or above). The free plan can create artifacts, which is what Claude calls these little apps, but it can't save data between visits. And without saving, your tool can't remember invoice numbers or keep a history. ⚠️ Plans change, so check the current list on Claude's help pages before you start.

If you already pay for Claude, there's nothing extra to buy.

## How to build your own in 5 steps

### 1. Gather your details

Have these ready before you open Claude. It saves a lot of back and forth.

1. Your business name and address (and anything your country requires on an invoice, see step 4)
2. Your phone number and contact email
3. Your bank details, if you want them printed on the invoice
4. The currency you bill in
5. Your VAT number and rate, if you're VAT registered
6. Your payment terms, for example "payment within 14 days"
7. **Your last invoice number**, so the new tool carries on from there instead of starting at 1
8. Your brand colours and fonts, if you have them
9. Your logo, if you'd like it on the invoice
10. How you'd like numbers to look, for example INV-2026-041

### 2. Check one setting

In Claude, go to Settings and make sure **"Create and edit files"** is switched on. Claude needs this to build artifacts.

### 3. Paste in the prompt

Open a new conversation and paste this in, with your details filled in:

```Copy prompt
Please build me a private invoice generator as an artifact, for my business only.

My details:
- Business name and address: [your details]
- Phone and email: [your details]
- Bank details to print on the invoice: [or "none"]
- Currency: [£ / € / $]
- VAT: [VAT number and rate, or "I'm not VAT registered"]
- Payment terms: [e.g. payment within 14 days]
- My last invoice number was [number], in the format [e.g. INV-2026-041]
- Brand colours: [hex codes or a description] and fonts: [names, if you have them]

What it should do:
1. A form for client name and address, what the invoice is for, a description, quantity and price.
2. A switch to add VAT or not.
3. A live preview that looks like a professional invoice in my brand.
4. A "Save invoice" button that gives it the next invoice number and stores it, so a number is never used twice.
5. A button to download the invoice as a PDF.
6. A history list of saved invoices that I can open and download again.

Store the invoices privately for me only, not in shared storage. Before you build it, ask me anything you need.
```

<!--guide-->

Claude may ask you a few questions first. Answer them, and it builds the tool. Your new invoice tool appears next to the chat, and you can open it again from your artifacts whenever you need it.

### 4. Check it's legally right

An AI can make a beautiful invoice that's missing something important. In the UK, GOV.UK says every invoice needs a unique invoice number, your business name, address and contact details, the client's name and address, a clear description of what you're charging for, the date the work was done, the invoice date, the amount, VAT if it applies, and the total owed. Sole traders also need their own name on it. If you're VAT registered, there are extra rules for VAT invoices, so check HMRC's guidance. Outside the UK, check your own country's rules or ask your accountant.

### 5. Test it before you use it

Make two test invoices. Check the numbers go up by one, the VAT adds up, the PDF downloads and looks right, and both show up in your history. Then close the tool, open it again and check they're still there. Only then send it to a real client. If anything's off, just tell Claude in the same conversation: "The PDF cuts off the bank details, please fix it."

## Two things to keep in mind

**Keep it private.** If you ever share the link to a tool that stores data, other people may be able to see what's in it. For invoices, don't share it at all.

**It's an invoice maker, not accounting software.** It won't do your bookkeeping, chase payments or file your tax return. Keep your records the way your accountant recommends, and download a copy of each PDF to your own files.

## Why this matters

This isn't really about invoices. It's about the small, recurring admin that quietly costs you hours every month: too small to justify another subscription, annoying enough to dread every time. A quote calculator, a price list, a client intake form, a stock checklist. AI is now good at building exactly these: clear, repetitive and specific to you. You don't need to be technical. You just need to know you can ask.

## Your turn

This week, pick one admin task you do the same way every month. Write down what goes in and what should come out. Then hit reply and tell me what it is. I'll tell you whether I'd build a tool for it, and how. I read every email.

Next week: an AI assistant that answers questions and books appointments on your website.

Rather have this built for you? [Tell me about your business](/contact#top).
