# AI Build Log: Working Capital Brain

**Razorpay Product Mission, Track 1: Recover and Grow with AI**

Every idea and the final choice were mine. I used AI to check data, test my hypotheses, score my ideas and do the repetitive build work.

---

## 1. AI tools and models used

| Tool | Model / version | What I used it for |
|---|---|---|
| Claude app (agent mode, with web search, code execution, file tools and a browser) | Claude Opus 5.5 | Checking data, testing my hypotheses, RICE scoring table, coding the prototype, building the deck, keeping numbers consistent, trimming the demo video |
| Figma AI | Figma's built-in AI | A second prototype design, which I compared with mine; I kept mine and took over its best visual ideas |

---

## 2. Key prompts, workflow and agent setup

**Workflow:** my idea → AI checks the data → my 3 gates → RICE → prototype → I test as a shop owner → I correct → AI rebuilds and re-tests → repeat.

**Agent setup:** one Claude agent session with tools to search the web, write and run code, and render files. It built the prototype as one HTML page (cash forecast engine + screens), ran automated tests in a headless browser after each change, and built the deck with a PowerPoint script. I reviewed every output before using it.

| # | What I asked AI (short version) | What AI did | My decision |
|---|---|---|---|
| 1 | "My hypothesis: merchants skip supplier discounts because they can't see next week's cash. Check the data and what RazorpayX offers." | Found that the Cashflow Forecaster warns of shortfalls, but nothing decides the fix | Kept the problem: Razorpay warns, nobody decides |
| 2 | "Here are my 10 ideas. Check each against data and tell me if Razorpay already has it." | Flagged which ideas Razorpay already covers | Ran my 3 gates: new for Razorpay? feasible and legal? truly needs AI? |
| 3 | "Build a table and score my finalists on RICE." | Put late-payment reminders on top (score 20) | Dropped reminders: no AI needed. Changed the scale to 1–5 with a reason per score |
| 4 | "Build a working prototype of my idea in RazorpayX style, in English and Hindi." | Built a first version | Tested it as a shop owner and found the gaps |
| 5 | "Don't pay the supplier first. Ask shops first, pay only when the money is covered, and give fallbacks." | Rebuilt the plan logic | Key decision 1: collect first |
| 6 | "If shops pay only part, pay the mill part early for part of the discount. Don't ask suppliers for time; reputation matters." | Added part payment and reputation to the scoring | Key decision 2: profit, cash safety and reputation together |
| 7 | "Add a block where the owner can type or speak their own plan and see how good it is." | Built "Try your own plan" | The owner can test their own idea, not just accept ours |

**Ideas I tested and rejected**

| My idea | My call, and why |
|---|---|
| Settle unpaid-invoice disputes | Rejected: works only if customers reply; small problem |
| Late-payment reminders | Rejected: a simple reminder works; no AI needed |
| Win back customers who stop ordering | Rejected: Razorpay already has tools for this |
| Cut cash-on-delivery returns | Rejected: Razorpay already has a product for this |
| Check a supplier's GST before paying | Rejected: Razorpay already has a GST checker |
| **Working Capital Brain** | **Chosen:** passed all 3 gates; best RICE score among ideas that need AI |

---

## 3. One AI output I rejected and improved, and why

**AI's first plan:** pay Kota Oil Mill early on 15 Jan to get the ₹4,800 discount, then ask shops to pay early to fill the gap.

**Why I rejected it:** if the shops did not pay, the business would already have spent the money and would be short when GST and salaries are due. That is the exact risk the product is meant to remove.

**What I changed:**
- Ask 3 shops first (9 Jan, pay by 12 Jan), count the money on 12 Jan, borrow the rest from the credit line (cheaper than discounts), and pay the mill only on 15 Jan, once the money is covered.
- If still short, pay the mill part early for part of the discount, instead of asking a supplier for more time (reputation).
- Asking a supplier for time scored higher on profit (~₹3,500 vs ~₹3,000), but I ranked plans on profit, cash safety and reputation together, so it is offered only as an option.
- I also added a buffer: any message to a supplier goes on 12 Jan with a reply needed by 14 Jan, not on the day of payment.

---

## 4. What AI did vs what I decided or built

| AI did | I decided or built |
|---|---|
| Searched and checked data against my hypotheses | The problem, the 10 ideas and the 3 gates |
| Built the RICE table | The 1–5 scale, the scores' reasons and the final choice |
| Wrote and re-wrote the prototype code, Hindi text, deck slides | The plan logic: collect first, part payment, reputation, timing buffer |
| Ran automated tests after every change | Every screen tested as a shop owner; what to cut to keep it simple |
| Kept numbers consistent across prototype, deck and note; trimmed the video | The script, the demo and the story |

AI made the loops fast: a logic change that would take a day by hand took minutes, so I went through 6 versions of the prototype and 4 of the deck.

---

## 5. Known limitations, risks and verification

**Limitations**
- Annapurna Foods and all numbers are made up. Shop acceptance chances, the 60% chance a supplier agrees to more time, the 70% chance the mill accepts part payment and the 18% credit cost are my sample assumptions, to be measured in a pilot.
- The prototype runs on sample data, with no real Razorpay APIs. WhatsApp messages and payouts are simulated.
- Voice input in "Try your own plan" works in Chrome only.

**Risks and how the product handles them**
- **A wrong forecast could leave the merchant short:** cash buffer, borrowing as a standby, and nothing paid until the money is counted on 12 Jan.
- **Pressuring customers or hurting supplier relationships:** discount cap, shops short of cash are never asked, no supplier asked for time by default.
- **AI acting on its own:** every message, credit draw and payout needs the owner's approval and OTP, and one tap pauses everything.

**How I verified**
- Re-calculated the ₹3,000 average by hand from the outcomes (e.g. +₹3,250 = ₹4,800 discount − ₹1,300 to shops − ₹250 interest).
- Automated checks after every change: every plan, English and Hindi, mobile layout, no broken or empty numbers.
- Checked that the prototype, deck and product note show the same numbers (₹3,000 average, +₹4,600 for the fortnight).
- Opened the public prototype link in an incognito window before submitting.
