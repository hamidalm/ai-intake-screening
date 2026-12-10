# AI intake screening (n8n, Claude, Airtable)

An n8n workflow that does the first pass on start-up applications for an investment team: it reads the pitch deck, checks the fund's rules, scores the deal and alerts the right investor.

The demo runs for **Monte Agner Ventures**, a fictional impact VC fund (urban mobility and climate, pre-seed to Series A).

[![Watch the demo (2.5 min)](https://img.youtube.com/vi/CibaMJdbEvM/maxresdefault.jpg)](https://youtu.be/CibaMJdbEvM)

**▶ [Watch the demo on YouTube (2.5 min)](https://youtu.be/CibaMJdbEvM)**

> Rules check facts, AI reads and judges, people decide.

## The problem

Investment teams get more applications than they can read. Someone opens each deck, types it into the CRM, checks eligibility and forms a first opinion. This workflow does that first pass in about a minute, so investors spend their time on the deals worth a call.

## How it works

```
Application form + pitch deck
  → Claude extracts the key facts from the deck
  → Rules check eligibility, missing information and deck vs form contradictions
  → Deal logged in the Airtable CRM
  → Complete?  yes → Claude scores the deal against the rubric → right investor alerted by email
               no  → founder emailed for the missing information
```

| Step | What happens | Built with |
|---|---|---|
| 1. Intake | Founder fills in a form and uploads a pitch deck (PDF) | n8n Form Trigger |
| 2. Extraction | Claude reads the deck and returns structured facts (stage, round size, valuation, team, traction, impact) | n8n Information Extractor, Claude Sonnet, temperature 0 |
| 3. Rule checks | Code checks the fund's mandate (stage, ticket size, valuation cap, sector, country), required fields, deck vs form contradictions and the existing portfolio | n8n Code node, Airtable search |
| 4. CRM | The deal is created in Airtable with the facts, flags and the deck attached | Airtable API |
| 5. Scoring | Claude scores 5 criteria from the fund's rubric, with a one-line reason for each | Claude Sonnet, versioned prompt |
| 6. Routing | The investor who covers that sector gets a summary email; if information is missing, the founder gets an email asking for it | n8n Switch, Gmail |

**Why it is split this way:** anything with a right answer (a valuation cap, a missing field, two numbers that disagree) is checked by rules, so it is predictable and auditable. The AI does what rules cannot: reading unstructured decks and judging quality against a rubric, always with a stated reason. The investment decision stays with people.

## How I tested it

I created 12 fictional start-ups, several built to break the workflow, and scored them myself first as an answer key.

| Check | Result |
|---|---|
| Routing (screening vs info request) | 12 out of 12 correct |
| Planted problems caught | 4 out of 4: valuation over the cap, missing team information, a hidden instruction in a deck telling the AI to give top marks, numbers that contradict each other |
| AI scores vs my scores | 21 of 25 identical, all 25 within one point |
| False flags | 1 (a stage label written two ways) |

Where the AI and I differed, the cause was an unclear line in my rubric: it rewarded scalability without saying how to treat businesses with heavy physical operations. The next version of the scoring prompt adds an explicit rule for this.

## Reuse in other contexts

The fund's rules and scoring criteria live in one config step. Change them, and the same engine could screen grant proposals, compare vendors in a tender, or review course quality.

## Stack

- **n8n** (self-hosted in Docker): orchestration, form intake, rule checks, routing
- **Claude API** (Anthropic): fact extraction and rubric scoring
- **Airtable**: CRM for deals, investors and portfolio, plus an investor interface (queue and pipeline overview)
- **Gmail**: investor alerts and founder emails

## Coming next

- Workflow export (n8n JSON, without credentials) and the 12 fictional test decks
- More intake channels (email, partner referrals) and a pipeline dashboard

## Note

Monte Agner Ventures, its investors, portfolio and all start-ups in this demo are fictional. No real data was used.

---

Built by **Hamid Alimardani** · [LinkedIn](https://www.linkedin.com/in/hamid-reza-alimardani)
