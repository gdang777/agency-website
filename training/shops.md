# AI training for local shops and restaurants

Slides: https://claude.ai/artifact/7Tv19nLbKEejCRQwkARDyk

For: Cafés, bakeries, restaurants, salons, boutiques, grocers.

Sample business: a 30-seat café and bakery in Surrey. Everything in the examples is made up. Sample answers were written for the training and not run in each tool.

## Example 1: One update, four places

**What you’d tell a regular**

```text
New this week: cardamom pear danish, $5.75. Friday to Sunday only. Out of the oven by 8, usually gone by noon. Lina came up with it.
Allergy line: Contains wheat, milk and egg. Made in a kitchen that uses nuts.
```

**Prompt**

```text
You help a small café and bakery in Surrey. From this update write: 1) an Instagram caption under 50 words, 2) a Google Business update under 40 words, 3) a counter sign under 15 words, 4) a line for staff to say at the till. Use only these facts. Put the allergy line, word for word, in 1, 2 and 3. It doesn’t count toward the word limit. Friendly, no hashtags, no exclamation marks.

Update: [paste]
```

**Sample answer**

**Instagram**

Lina’s new danish is here: cardamom and pear, $5.75, Friday to Sunday. It’s out of the oven by 8 and usually gone by noon, so come early.  
Contains wheat, milk and egg. Made in a kitchen that uses nuts.

**Google update**

New this weekend: cardamom pear danish, $5.75. Friday to Sunday, from 8 am until they’re gone.  
Contains wheat, milk and egg. Made in a kitchen that uses nuts.

**Counter sign**

Cardamom pear danish, $5.75. Friday to Sunday.  
Contains wheat, milk and egg. Made in a kitchen that uses nuts.

**At the till**

“Have you tried Lina’s new pear danish? It’s only here until Sunday.”

**Check before it goes out**

- Compare the allergy line to your recipe card, not to the AI’s answer
- Check the price and the days on all four
- Ask Lina before you put her name online

**Trainer note:** One prompt, four outputs. Ask who normally writes these and how long it takes. The allergy line is the lesson: tell the tool to copy it, then check it against the recipe card.

## Example 2: A sales sheet that talks back

**Four weeks of croissant sales (first week shown)**

```text
day, date, baked, sold
Mon, Nov 2, 48, 26
Tue, Nov 3, 48, 29
Wed, Nov 4, 48, 33
Thu, Nov 5, 48, 34
Fri, Nov 6, 48, 43
Sat, Nov 7, 48, 48
Sun, Nov 8, 48, 47
```

Full four-week sheet: [croissant-sales.csv](croissant-sales.csv)

**Prompt**

```text
This sheet shows butter croissants baked and sold each day for four weeks. For each weekday give me the average sold and the average left over. Then suggest how many to bake, with a small cushion. Show your math for one day so I can check it. Tell me what this sheet can’t tell you.

Sheet: [paste]
```

**Sample answer**

You bake 48 every day and have about 71 left over a week, most of them from Monday to Thursday.

Try **32 on Monday, 34 on Tuesday, 38 on Wednesday, 40 on Thursday, 48 on Friday and 50 on Sunday**.

Check: Mondays sold 26, 28, 25 and 29. That’s 108, divided by 4 is 27, so 48 − 27 = 21 left over.

**What I can’t tell:** you sold out every Saturday, so I don’t know how many more people wanted one.

**Check before it goes out**

- Redo one day by hand. If Monday is right, spot-check one more
- Sold out hides demand. Note the time you run out on Saturday
- Holidays, weather and events aren’t in the sheet. You know them

**Trainer note:** Give people the full sheet from the training space. The Saturday point is the one to land: a good prompt asks what the data can’t show.

## Example 3: A catering reply before close

**The inquiry, plus your price list**

```text
“Hi, do you cater? Breakfast for 40 on March 14, about $15 a person. 6 vegetarians and 2 gluten free.”

Price list: pastry tray (12) $54. Fruit platter (serves 10) $48. Coffee box (serves 10) $32. Delivery $25. Order 5 days ahead.
```

**Prompt**

```text
Draft a reply to this catering inquiry using only my price list. Suggest an order for 40 people, show quantity × price for each line, the total before tax and the cost per person. Don’t promise anything about gluten free. Say I’ll confirm by phone. Then list what I need to ask them.

Inquiry and prices: [paste]
```

**Sample answer**

Hi [name],

Yes, we’d love to do breakfast for 40 on March 14. Here’s a simple order within your budget:

4 pastry trays (48 pieces): 4 × $54 = $216  
4 fruit platters: 4 × $48 = $192  
4 coffee boxes: 4 × $32 = $128  
Delivery: $25

**Total before tax: $561, about $14 a person.**

I’ll call you to confirm the menu and talk through the gluten-free guests, because we bake with wheat in the same kitchen. We need the final order five days ahead.

**Ask them:** delivery address and time, tea or decaf, plates and cups, any allergies.

**Check before it goes out**

- Add it up: 216 + 192 + 128 + 25 = 561, and 561 ÷ 40 is 14.03
- “We bake with wheat” came from the tool, not the price list. True here, but check
- Are you open, staffed and free that morning?

**Trainer note:** Ask why the tool wrote ‘we bake with wheat in the same kitchen’. It wasn’t in the notes. It’s probably right for a bakery and it’s still a guess, so the owner confirms it.

## Your turn: write your closing list

1. **Talk.** Use your phone’s dictation. Walk through closing time in your head and say every step out loud.
2. **Ask.** “Turn this into a closing checklist by area: kitchen, front, till, doors. One line each.”
3. **Translate.** Ask for it in a second language your team reads. Have a fluent speaker check it before it goes on the wall.
4. **Test.** Hand it to the person beside you. What would they still have to ask?

## One-page policy

```text
Our AI rules
1. We use [tool] on the company account, with training turned off.
2. We never paste: customer lists, card or bank details, staff SINs, schedules with full names.
3. A person reads everything before it goes out.
4. [Name] approves new tools and answers questions.
5. If something goes wrong, tell [name] the same day.
```
