# AI training for professional offices

Slides: https://claude.ai/artifact/BBNv5XdnH2obovpgtzDPr9

For: Accounting and bookkeeping, law, notaries, real estate, insurance.

Sample business: a five-person professional office in Surrey. Everything in the examples is made up. Sample answers were written for the training and not run in each tool.

## Example 1: Chasing documents without nagging

**Your notes, client name removed**

```text
Client A, personal return. Have: T4, RRSP receipt. Still missing: daughter’s tuition slip (T2202), medical receipts, rental income and expenses for the full year, property tax notice for the rental. Asked once already. Need everything by April 9 to file by April 30.
```

**Prompt**

```text
You help a small accounting office in Surrey. Write a second reminder email for the documents still missing. Friendly and direct. Number the missing items and say in a few words what each one is. Give one deadline. No tax advice. Write [name] for the client’s name. Under 130 words.

Notes: [paste]
```

**Sample answer**

**Subject: Four items left for your tax return**

Hi [name],

Thank you for the T4 and RRSP receipt. We’re still missing four things:

1. Your daughter’s tuition slip (T2202), from her school’s student portal  
2. Receipts for medical expenses  
3. Rental income and expenses for the full year  
4. The property tax notice for the rental

Please send them by **Friday, April 9**, so we have time to prepare your return before the April 30 deadline.

If you can’t find one of these, reply and tell us which. We’ll help you track it down.

[Your name]

**Check before it goes out**

- Check the date and the weekday against a calendar
- Make sure the list matches your file, with nothing added or dropped
- Add the client’s name in your own email program, after you leave the AI tool

**Trainer note:** Point out ‘Client A’. The name never went in, and the email is just as good. April 9, 2027 is a Friday; change the dates if you run this in another year.

## Example 2: Meeting notes to next steps

**Notes from an intake call, details removed**

```text
new file, two buyers, condo, not married. closing march 19. parents gifting part of down payment, lender wants gift letter. asked re joint tenants vs tenants in common, one is putting in more money. contract signed, deposit paid. want to know what to bring + total cost. i said we’d send fee quote + ID list this week
```

**Prompt**

```text
These are rough notes from an intake call at a law office. Make: 1) a three-sentence file summary, 2) a table of actions with who does it and by when, 3) questions the lawyer needs to answer. Use only what’s in the notes. If a date or a person isn’t stated, write “not stated”. Don’t answer the legal questions.

Notes: [paste]
```

**Sample answer**

| Action | Who | By when |
|---|---|---|
| Send fee quote | Our office | This week |
| Send list of ID to bring | Our office | This week |
| Get gift letter for the lender | Buyers’ parents | Not stated |
| Confirm total cost to close | Not stated | Not stated |
| **For the lawyer:** how should title be held, given unequal contributions? | Lawyer | Before March 19 |

**Check before it goes out**

- “Not stated” is a good answer. It shows you what to ask
- The question on title goes to the lawyer, not to the tool
- “Before March 19” is the tool’s own guess from the closing date. Set the real date

**Trainer note:** The last row is planted: nobody gave a deadline for the title question, and the tool filled it in although the prompt said not to. Let the room find it before you point to the third check.

## Example 3: A listing that stays true

**Verified facts only**

```text
2 bed, 2 bath condo, 874 sq ft, built 2016, Surrey City Centre. 14th floor, faces northwest. In-suite laundry. 1 parking, 1 locker. Strata fee $468 a month. 6 minute walk to King George Station. Gym in building. Pets allowed with restrictions.
```

**Prompt**

```text
Write a listing description from these facts. About 80 words. Use only the facts given. Don’t mention views, schools, light, renovations or investment value unless they’re in the facts. No “stunning”, “luxurious” or “must see”. After the listing, name any fact a buyer would want that I haven’t given you.

Facts: [paste]
```

**Sample answer**

Two bedrooms, two bathrooms and 874 square feet on the 14th floor in Surrey City Centre. This 2016 condo faces northwest and has laundry in the suite, one parking stall and a storage locker.

King George Station is a six-minute walk. The building has a gym, and pets are allowed with restrictions. The strata fee is $468 a month.

**Missing facts:** asking price, pet limits, what the strata fee covers, rental rules, and any planned special levies.

**Check before it goes out**

- Match every number to the source document
- Run it once without the limits and count the claims it invents
- Label any photo that was altered or virtually staged

**Trainer note:** Do this one live. Run the prompt without the limits first, and let people call out each claim that isn’t in the facts. Then run the full prompt.

## Your turn: take the client out first

1. **Pick.** Choose a real email you need to write this week. Keep the file closed for now.
2. **Strip.** Write the situation with no names, addresses, file numbers or exact amounts. “Client A” is enough.
3. **Ask.** Use the five-part prompt. Say who it’s for, the limits and the shape.
4. **Check.** Have the person beside you read it. Could they tell who the client is? If yes, strip more.

## One-page policy

```text
Our AI rules
1. We use [tool] on the company account, with training turned off.
2. We never paste: client names, SINs, file numbers, financial statements, anything privileged.
3. A person reads everything before it goes out.
4. [Name] approves new tools and answers questions.
5. If something goes wrong, tell [name] the same day.
```
