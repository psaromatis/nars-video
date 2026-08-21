# CorPrecision Marketing AI Stack — Personalised

The stock 15-skill stack is written for an in-house marketing leader: direct reports
with KPIs, an exec chain to manage upward, one company, one `goals.md`. You are none
of those things. This document reworks it for how you actually operate.

## The profile this is built for

| | |
|---|---|
| **Role** | Agency operator — CorPrecision |
| **Portfolio** | 4–8 active clients. National Asset Recovery (NAR) is one |
| **Team** | You + 1–2 helpers. No reports with formal KPIs, no exec chain |
| **Accountable this quarter** | NAR new lender accounts · NAR assignment volume · CorPrecision's own client acquisition |
| **Bottleneck** | Split — trading your own growth against client delivery and losing ground on both |
| **Working context** | Gmail + Google Workspace, Slack, call recordings (Zoom / Fathom), GitHub. No Notion |
| **Biggest weekly time sink** | Content and ad copy production |

## Three structural changes before anything else

**1. `execs.md` becomes `stakeholders.md`, and it is per client.**
You do not have executives. You have people who sign invoices. The job the file does
is identical — know what this person judges you on, and what objection they will raise
before you are in the room — but there is one per client, not one per company.

**2. `team.md` is nearly empty, and that is correct.**
With 1–2 helpers there is no patch-and-KPI structure worth writing down. Keep the file
to a few lines: what each helper is trusted to ship without your review, and what they
are not. That single distinction is what actually unblocks them.

**3. CorPrecision is client zero.**
You are accountable for your own client acquisition this quarter alongside NAR's
numbers. That is a delivery target like any other, so it gets a full role-context
folder of its own — its own ICP, its own positioning, its own competitors. Agencies
that market everyone except themselves are a cliché for a reason.

## The Intelligence Layer, restructured

```
intelligence/
  personal.md                      travels with you, client names stripped
  corprecision/                    you, treated as client zero
    goals.md  icp.md  competitors.md  positioning.md  offer.md
  clients/
    nar/
      goals.md                     targets this quarter, and what counts as off track
      icp.md                       lenders, credit unions, BHPH dealers, auto finance
      competitors.md               regional recovery agents and national forwarders
      positioning.md               claims and the proof behind each
      stakeholders.md              who signs, what they judge you on
      account.md                   retainer, scope, renewal date, health
    <client-2>/ … <client-n>/      same six files
  team.md                          your 1–2 helpers: trusted to ship / not
```

`personal.md` is worth more to you than to any in-house leader. An in-house head of
marketing gets one company's worth of pattern per role. You are running 4–8
simultaneously — the same objection shape, the same channel decay, the same client
who goes quiet before churning. That is the asset the stack builds, and it is the one
thing here that survives every client you lose.

---

# Build these three first

| # | Skill | Why this one, for you |
|---|---|---|
| 1 | **Build the Intelligence Layer** (stock #13) | Nothing else works without it, and at 4–8 clients the multi-client structure has to be right on day one. Retrofitting it across eight folders later is the kind of job that never happens |
| 2 | **Voice of the Client's Customer** (stock #5) | Your time sink is ad copy. The only thing that makes ad copy fast is having the customer's exact words already on file. You have years of Fathom and Zoom calls sitting unmined, and the stock version points at G2 and Trustpilot — where B2B lenders do not review repossession vendors |
| 3 | **Claim Grader → Ad Copy** (stock #7) | This is the one that converts #2's raw material into shipped work. Rewritten so it does not stop at a score — it outputs copy in the formats you actually ship |

They chain deliberately: #1 creates the files, #2 fills `icp.md` with verbatim customer
language, #3 spends that language on `positioning.md` and turns it into copy. Build them
in order. Each one is dead weight without the one before it.

## Why not the others, yet

**Skip entirely for now — 1 Today's Priority List, 2 What Did I Miss?, 3 Blocker
Watcher, 10 The People Brief, 11 Voice of You.** Every one assumes a team with patches
and an exec chain. Their ranking rules — *blockers on my team, requests from execs* —
have no referent in your setup. `Voice of You` becomes worth building when you have
3–4 helpers making decisions without you; at 1–2 you are still faster answering directly.

**Runner-up, build fourth — 8 The Exec Feedback Panel, reframed as a Client Panel.**
Half your quarter is CorPrecision client acquisition, which means pitching. A panel
built from your recorded discovery calls, that reacts as a prospect before the real
call, hits that half directly. It needs `stakeholders.md` populated across several
clients first, which is why it waits.

**4 Custom Dashboards** is cheaper for you than for most — NAR's form posts to a Google
Apps Script endpoint, so the lead data already lives in Sheets. Worth doing once #1 exists.

**15 Record Your Way to Skills** is your day-four move, and record the ad copy process
first. It is the job you run most on instinct and the one you would find hardest to
describe from a blank page.

---

# The three prompts, rewritten

## 1 — Build the CorPrecision Intelligence Layer

```
Build me the Intelligence Layer that every other skill reads from.

I run CorPrecision, a marketing agency with 4-8 active clients. National Asset
Recovery (NAR) is one of them: repossession and asset recovery for lenders across
North and South Carolina. I have 1-2 helpers, no direct reports with formal KPIs,
and no exec chain. My working context lives in Gmail, Google Workspace, Slack,
call recordings in Zoom and Fathom, and GitHub. I do not use Notion.

Build the layer in three parts.

PERSONAL INTELLIGENCE — personal.md
What I have learned across every client. Client names, numbers and confidential
detail stripped out; only the transferable lesson stays. This file matters more to
me than to an in-house marketer, because I run 4-8 companies' worth of pattern at
once instead of one at a time. Seed it by asking me: which client engagements went
wrong, and what I would now spot earlier.

CORPRECISION — my own business, treated as client zero
  goals.md         my client acquisition target this quarter and what counts as off track
  icp.md           the kind of business I actually want as a client, and what makes one bad
  competitors.md   who prospects compare me to, including doing it in-house
  positioning.md   what I claim CorPrecision does better, and the proof
  offer.md         what I sell, at what price, on what terms
I am accountable for my own client acquisition this quarter, so this is a delivery
target like any other. Do not let me skip it because it is mine.

CLIENTS — clients/<client>/ , the same six files each
  goals.md         their targets this quarter and what counts as off track
  icp.md           who they sell to, the language those buyers use, their objections
  competitors.md   who they are, how they position, where we win and lose
  positioning.md   our claims for this client and the proof behind each
  stakeholders.md  who signs the invoice, what they judge me on, what they object to
  account.md       retainer, scope, renewal date, and how healthy the relationship is
Note the change: stakeholders.md replaces execs.md. I do not have executives, I have
people who pay me. Same job, one per client.

TEAM — team.md, deliberately thin
For each of my 1-2 helpers, one line: what they are trusted to ship without my
review, and what they are not. Nothing else. That single distinction is what
actually unblocks them.

INTERVIEW ME ONE FILE AT A TIME. Do not hand me a blank template to fill in. Ask
questions and write the answers down yourself. Where I am vague, push — especially
on numbers. "More lender accounts" is not a goal; ask me how many, by when, from
what baseline, and what I will conclude if it does not happen.

Start with NAR, because you can seed it before you ask me anything. Read the landing
page in this repository and draft NAR's positioning.md from the claims already on it:
the first-repossession-free offer, 50+ years combined experience, serving lenders
since 2006, CCRS certified agents, in-house locksmith, 2 acres of secured storage,
skip tracing, 24/7 real-time account updates, and the 65-mile radius from Charlotte,
Winston-Salem and across South Carolina. Then ask me what proof stands behind each
one. Any claim I cannot prove gets marked UNPROVEN in the file rather than deleted,
so I can see how much of our story is currently unsupported.

Then set the rules:
- Every other skill reads from here before it answers, and writes what it learns back.
- Raw records go to the client folder. Never to personal.md.
- PROMOTION RULE, and this one is specific to me: a lesson gets promoted to
  personal.md when it holds for TWO DIFFERENT CLIENTS, not when it holds for a few
  weeks. I have a portfolio, so cross-client repetition is stronger evidence than
  time is. When you promote something, strip the client name and the numbers.
- When a client leaves, their folder gets archived, not deleted. What I learned from
  a lost client is the most expensive knowledge I own.

Show me a diff of what changed every time you update a file.

Before you build this, ask me what you're missing.
```

## 2 — Voice of the Client's Customer

```
Build me a "Voice of the Client's Customer" skill. It runs per client, and it owns
clients/<client>/icp.md.

Ignore the usual review-site sources. My clients sell into markets that do not leave
public reviews — NAR sells repossession services to lenders, credit unions, BHPH
dealers and auto finance companies, and none of them post on G2 or Trustpilot about
their recovery vendor. Searching there produces nothing and wastes a run.

The real sources, in priority order:
1. Call recordings in Fathom and Zoom. Sales calls, onboarding calls, QBRs, renewal
   conversations, and any call where a customer explained a problem. This is the
   richest source I own and it is entirely unmined right now. Start here.
2. Gmail threads with the client and, where I am copied, with their customers.
3. Slack — my workspace and any shared channels with the client.
4. Whatever first-party lead data the client has. For NAR that is the Google Sheet
   the landing page form posts into, via its Apps Script endpoint.
5. Support or intake tickets, where the client gives me access.

Rewrite clients/<client>/icp.md from that evidence every run:
- The top 5 things their customers value, quoted verbatim
- The top 5 complaints and frustrations, quoted verbatim
- The exact words customers use for the category — for NAR, whether they say
  repossession, recovery, asset recovery, skip, or something else entirely, and
  which of those words we should be buying and which we should be avoiding
- Every objection raised in a sales call, and the answer that actually worked
- What changed since the last run

QUOTE THEM VERBATIM. Never paraphrase a customer — the paraphrase is where the
sellable language dies. If you are summarising rather than quoting, label it clearly
as your summary. Attach the source to every quote: which call, which date, who said it.

Because ad copy is the job that eats my week, end every run with a section called
COPY-READY, and make it genuinely ready:
- An objection-to-counter table. Left column: the objection in the customer's words.
  Right column: the response that worked on a call, in the words that worked.
- The 10 phrases customers used that I should be putting in ad copy and landing page
  headlines, marked by which are unique to this client and which are category-generic.
- The phrases we currently use that no customer has ever said. Those are the ones to
  cut first.

Then run the same process on CorPrecision itself, against my own discovery and pitch
calls. The objections prospects raise about hiring me are the ones costing me client
acquisition this quarter, and I have never written them down.

CROSS-CLIENT PATTERN. I run 4-8 clients, so watch for the same objection shape
appearing for two or more of them. When it does, strip the client names and the
numbers and promote it to personal.md. An objection that recurs across unrelated
markets is a durable lesson about buying behaviour, not a fact about one client.

Show me the diff each time. What did this client's customers start saying this month
that they were not saying last month?

Before you build this, ask me what you're missing.
```

## 3 — Claim Grader → Ad Copy

```
Build me a claim grader that ends in shippable copy, not a score.

It runs per client. Read from that client's folder:
  positioning.md   our claims and the proof behind each
  competitors.md   how each competitor positions, in their own words
  icp.md           the verbatim language their customers actually use
and read corprecision/positioning.md when I point it at my own business.

Score every claim 1-10 on:
- Is it specific, or could it be about anyone?
- THE SUBSTITUTION TEST, and weight this one heaviest: could a competing firm put
  this exact sentence on their own site with no edit but the company name? For NAR,
  the test is whether another recovery agency in Charlotte could run the line
  unchanged. If yes, the claim scores 3 or below no matter how true it is.
- Does it name a real trade-off, or is it a claim nobody would ever argue with?
- Would a buyer understand the difference in 10 seconds?
- Does it use the customer's language from icp.md, or ours?

BE HARSH. A generous grader is worth nothing to me — I am the one who wrote most of
these claims and I have stopped being able to see them. When a claim is generic, show
me the competitor making the same claim, in their words, with the URL. Do not soften
a score because a claim happens to be true. True and generic is still generic.

Apply this to NAR's current landing page first. My own read is that most of it fails
the substitution test — "results-driven recovery", "50+ years combined experience",
"rapid recovery turnaround", and the tagline about intending to amaze rather than
satisfy could all sit on any competitor's homepage untouched. Tell me if I am wrong,
and tell me which claims actually survive. My instinct is that the specific, provable
ones do: in-house locksmith so no third-party delay, 2 acres of secured outdoor
storage plus 2,000 sq ft indoors, 24-48 hour voluntary surrender recovery, 24/7
database access. Grade all of them and show me the split.

Then earn your place in my week. For every claim scoring 5 or below, give me three
sharper alternatives built only from verbatim language in icp.md — not from your own
vocabulary — and write each one in the formats I actually ship:
- A landing page H1, under 60 characters
- A Google Search headline, under 30 characters
- An email subject line, under 45 characters
Mark which icp.md quote each alternative was built from, so I can see the evidence
behind the line rather than trusting your ear.

Flag any claim marked UNPROVEN in positioning.md separately. Those are not a copy
problem, they are a legal and credibility problem, and I need to either get the proof
or drop the claim.

Write the score and the date into positioning.md every run, so the file becomes a
record of whether our positioning is actually getting sharper or just getting
rewritten. Show me the trend after three runs.

When the same weak claim pattern shows up for two different clients — and I expect
the experience-and-years-in-business claim to show up for most of them — promote the
pattern to personal.md with the client names stripped. Knowing which categories of
claim are always weak is worth more to me than fixing any single headline.

Before you build this, ask me what you're missing.
```

---

## Suggested sequence

1. Run prompt 1. Interview until NAR and CorPrecision are complete. Stub the other clients.
2. Run prompt 2 against NAR, using the Fathom and Zoom back catalogue. Then against CorPrecision.
3. Run prompt 3 against NAR's landing page. Ship the winning variants.
4. Then decide whether the Client Panel or the dashboard is worth more, with real files behind both.
