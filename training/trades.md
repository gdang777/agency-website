# AI training for home services and trades

Slides: https://claude.ai/artifact/WQj3C6siPTatLzc2fwyre6

For: Plumbers, electricians, HVAC, landscapers, cleaners, renovators.

Sample business: a six-person plumbing and heating company in Surrey. Everything in the examples is made up. Sample answers were written for the training and not run in each tool.

## Example 1: Site notes to a quote

**Voice note from the van**

```text
ok hot water tank at the basement suite is leaking from the bottom, 40 gal gas, looks like 2011. venting is fine. needs an expansion tank too and the shutoff is seized so replace that. can do thursday morning. tank 1450 installed, expansion tank 180, shutoff 95, haul away the old one no charge. gst on top
```

**Prompt**

```text
You help a small plumbing and heating company in Surrey. Turn my site notes into a quote email to the homeowner. Use only what’s in my notes. List each item with its price, then subtotal, 5% GST and total. Plain words, under 150 words. If a homeowner would ask about something I left out, list it as questions for me after the email.

My notes: [paste]
```

**Sample answer**

**Subject: Quote to replace your hot water tank**

Hi [name],

Thanks for having us by. Your 40-gallon gas tank is leaking from the bottom and looks to be from 2011, so it needs replacing. The venting is in good shape.

New 40-gallon gas tank, installed: $1,450  
Expansion tank: $180  
New shutoff valve (the old one is seized): $95  
Removal of the old tank: no charge

Subtotal $1,725.00 · GST $86.25 · **Total $1,811.25**

We can do the work Thursday morning. Reply to this email to book it.

**Questions for you:** Is the gas permit included? What is the warranty? How long will the water be off? How long is this price good for?

**Check before it goes out**

- Add the total yourself: 1,450 + 180 + 95 = 1,725, plus 5% is 1,811.25
- Answer its questions before you send, above all the permit
- Make sure nothing appeared that you didn’t say

**Trainer note:** Ask the room what a homeowner would ask next. The questions at the bottom are the best part of the answer: the prompt told the tool to ask instead of guess.

## Example 2: Monday’s messages, sorted

**Five messages, 7 am Monday**

```text
1. Water coming through the kitchen ceiling since last night. I turned off the main.
2. Do you do tankless installs? Just want a ballpark, no rush.
3. Furnace is blowing cold and we have a newborn. Can someone come today?
4. Invoice says 2 hours but your guy was here for 1. Please call.
5. We can smell gas near the furnace. Is that normal?
```

**Prompt**

```text
Sort these messages for a plumbing and heating company, most urgent first. Make a table with: message number, why it matters, and the next step. The next step is either who should act or a reply of one or two sentences. Don’t promise a time or a price. If anything could be a safety risk, put it at the top and mark it CALL NOW instead of writing a reply.

Messages: [paste]
```

**Sample answer**

| Msg | Why | Next step |
|---|---|---|
| 5 | Possible gas leak | **CALL NOW.** A person phones. No text reply. |
| 1 | Active leak, water is off | “Thanks for shutting the main. We’re checking who is closest and will call you shortly.” |
| 3 | No heat, newborn at home | “We’ve marked this as a priority and will call you this morning.” |
| 4 | Billing dispute | Owner calls after checking the job sheet. |
| 2 | New lead, no rush | “Yes, we do. Could you send a photo of your current tank and its location?” |

**Check before it goes out**

- Gas smell: phone them. They leave the building, then call FortisBC at 1-800-663-9911 or 911
- “Shortly” and “this morning” are promises. Can you keep them?
- Read the originals too. Sorting is a head start, and you still decide

**Trainer note:** This is the safety slide. Pause on message 5. AI sorted it to the top because the prompt told it to. A real gas call never waits for software.

## Example 3: A two-star review

**Google review**

```text
★★ Work was good but he showed up two hours late and nobody called. I had to leave work early for nothing. Would have been five stars.
```

**Prompt**

```text
Write a public reply to this review for a small plumbing and heating company. Say sorry for the late arrival and the missing call. Don’t make excuses, don’t invent a reason, don’t offer a discount, and don’t include any details about the customer or the address. Under 60 words. Sign it from the owner.

Review: [paste]
```

**Sample answer**

Thank you for the honest review, and I’m sorry. You took time off work, we were two hours late, and nobody called to tell you. That’s on us.

I’m glad the work itself was good. I’d like to hear more about the day, so please call the office and ask for me.

[Owner’s name]

**Check before it goes out**

- Is every sentence true? Take out anything you won’t do
- Google doesn’t allow discounts or gifts in exchange for changing a review
- Never post, or ask AI to write, a review of your own business

**Trainer note:** Have someone read the reply aloud. Then ask the tool: ‘Make it sound more like me’ and paste two texts the owner has really sent. The change is usually obvious.

## Your turn: put one job in writing

1. **Talk.** Use your phone’s dictation. For two minutes, explain how a job gets closed out: photos, clean-up, walk-through, payment, paperwork.
2. **Ask.** “Turn this into a checklist a new hire could follow. Ten steps at most. Mark anything I was unclear about.”
3. **Fix.** Correct what it got wrong. Ask again until you’d hand it to a new hire.
4. **Swap.** Trade with the person beside you. Could they do the job from your list?

## One-page policy

```text
Our AI rules
1. We use [tool] on the company account, with training turned off.
2. We never paste: customer addresses, gate or alarm codes, card numbers.
3. A person reads everything before it goes out.
4. [Name] approves new tools and answers questions.
5. If something goes wrong, tell [name] the same day.
```
