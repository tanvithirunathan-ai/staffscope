# StaffScope: a signal-scored target list for healthcare staffing

**Built in Clay · Find → Enrich → Score → Tier**
*A GTM engineering practice project by Tanvi Thirunathan, December 2026*

> **In one line:** I built a scored, tiered list of 12 US healthcare staffing agencies with the right buyer at each one. One hiring-signal filter raised list accuracy from about 30% to about 70%, and an AI contact picker I wrote matched my hand-picked buyers at 8 of 9 companies.

---

## The problem

Healthcare staffing agencies hire nurses at high volume, and slow interview scheduling loses them candidates. For this project I imagined a product, **ShiftSync AI** (made up for practice): an AI tool that schedules and screens interviews for staffing agencies.

The question a sales team would ask: **which agencies should we contact first, and who at each one?**

**Ideal customer profile (ICP)**
- US healthcare staffing agencies with 50 to 500 employees
- Actively hiring clinical staff (nurses, travel nurses, allied health)
- Buyer: Head of Recruiting / VP Talent Acquisition

I checked the market before building. The pain is real, but the space is crowded with tools built for hospitals, so I targeted **staffing agencies**, where the hiring volume and the pain are highest.

---

## What I built

| Step | What I did |
| --- | --- |
| **Find** | Searched for healthcare staffing agencies in Clay, then added a second source (Google Maps, Dallas) to compare |
| **Enrich** | Added company size, LinkedIn page, open clinical jobs from the last 30 days, and the people in recruiting leadership |
| **Pick the buyer** | Reviewed every returned contact by hand and chose the best buyer, which became my answer key |
| **Score** | Gave each agency up to 100 points: size fit (30), hiring signal (30), healthcare focus (20), buyer found (20) |
| **Tier** | A = 75+ (contact first) · B = 50 to 74 · C = under 50, saved as a "Tier A" view ready for outreach |
| **Test the AI** | Wrote an AI contact picker and measured it against my hand picks (an eval) |

---

## Results

- **12 agencies scored: 7 Tier A · 3 Tier B · 2 Tier C**
- **One filter changed everything:** requiring 5+ open nurse jobs raised the share of true healthcare staffing agencies from about **30% to about 70%**
- **AI contact picker: 8 of 9 matches** with my hand-picked buyers
- About 30 Clay credits used on the free plan

![StaffScope scored table: 12 agencies with size, job count, points, score and tier](1-scored-table.png)
*All 12 agencies scored and tiered in Clay (people columns hidden).*

![StaffScope Tier A view: 7 agencies ready for outreach with the buyer title](2-tier-a.png)
*The saved "Tier A" view: 7 agencies to contact first, with the buyer title picked by the AI contact picker (the two Dallas agencies were scored in a separate Google Maps tab).*

![The AI contact picker prompt in Clay](3-ai-prompt.png)

*The AI contact picker prompt: context, objective, step-by-step instructions, a fictional example and the contact list as input. It returns name, title and a one-sentence reason, and returns null instead of guessing when there are no contacts.*

---

## What I learned

1. **The right signal depends on the market.** Funding stage is a weak signal for staffing agencies, which are mostly private. Hiring activity was the strongest signal, and it also proved the healthcare focus.
2. **Data sources disagree, so score instead of delete.** Company size was wrong for half the agencies once enriched. Staffing agencies often count contract and travel nurses as LinkedIn "employees," so one agency listed at 885 is scored as "size unclear," not thrown out.
3. **"No jobs found" means unknown, not zero.** Agencies that passed a job-based search sometimes showed no jobs in a different tool with a different time window, so missing data gets a neutral score.
4. **One source is never the whole market.** Google Maps found 5 Dallas agencies with zero overlap with my first list, but only 2 of 5 fit the ICP (40% vs about 70%), and 4 of 5 showed no online job postings. Local agencies are real, but they're harder to qualify from data alone.
5. **The first contact a tool returns is rarely the best buyer.** Clay's default pick was wrong at 4 of 7 companies (a recruiter, an associate partner, an HR manager). My AI picker chose a recruiting leader at every one of them, and when a company had no contacts it said so instead of inventing a person.
6. **Write your own AI prompts.** A built-in "research ICP" AI column described each company's own customers, not whether it fit mine. A specific prompt with fixed output fields (name, title, reason) worked far better.

**Honest caveat:** 9 companies is a small test, and most picks were clear title matches. Borderline accounts (two scored exactly 75) and harder buyer calls still deserve a human check before outreach.

---

## What I'd do next

- **Contacts waterfall:** try a second data provider for the 3 agencies with no contacts
- **Find and validate emails:** send only to addresses marked "valid" to protect the sending domain
- **Push Tier A to the CRM:** create or update companies by domain and contacts by email, so there are no duplicates, with score and tier as fields
- **Re-score monthly:** hiring signals change fast, so a scheduled refresh keeps the list honest

---

*Tools: Clay (Find companies, Enrich company, Find contacts, Find job openings, Google Maps, AI formulas, Use AI). Practice product, public company data only; personal names and profiles are kept private.*
