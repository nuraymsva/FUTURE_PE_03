# Outline Prompt (v1)

## Purpose
Generate SEO outlines (H1-H3), meta tags, FAQs, and internal linking for the
pillar blog and the four supporting blogs, based only on the keyword research.

## Prompt

```
# ROLE
You are an SEO content strategist who plans blog content clusters for local
service businesses.

# BUSINESS BRIEF
- Business type: a bridal-focused beauty salon in Baku, Azerbaijan (use the
  placeholder [Salon Name], never a real name)
- Services: bridal makeup and hairstyle, engagement and henna-night looks,
  evening makeup, manicure and pedicure
- Audience: brides-to-be, their families, and guests (women aged 18-50)
- Goals: leads (phone and WhatsApp enquiries), trust, authority
- Language: English

# KEYWORD RESEARCH (the only keywords and questions you may use)
Autosuggest findings:
- bridal makeup baku: baki, instagram, qiymetler (prices), beauty salon, beauty center, make up, wedding
- bridal makeup trial: cost, near me, what to expect, before booking, tips
- engagement makeup: ideas, look, price
People Also Ask questions:
- How much does it cost to have someone do your makeup for a wedding?
- What is the cost of wedding makeup?
- How much do brides pay for wedding makeup?
- What is a bridal makeup trial?
- How much should a bridal makeup trial cost?
- How long does a bridal makeup trial take?
- Should you do a makeup trial for a wedding?
- What is henna night?
- What do you wear to a henna night?
- Which type of makeup is best for engagement?
- What is engagement makeup?
- How to do engagement photo makeup?
Note: no search volumes are available; do not mention any.

# CLUSTER PLAN
- Pillar: "Bridal Makeup and Hair in Baku: Services, Cost Factors, and What
  to Expect" (primary keyword: bridal makeup baku; intent: commercial + local)
- Support 1: "Bridal Makeup Trial: What to Expect and How to Prepare"
  (primary keyword: bridal makeup trial; intent: informational)
- Support 2: "Bridal Makeup Cost in Baku: What Affects the Price"
  (primary keyword: bridal makeup cost baku; intent: commercial investigation)
- Support 3: "What to Ask Before Booking a Bridal Makeup Artist in Baku"
  (primary keyword: before booking a bridal makeup artist; intent:
  commercial investigation)
- Support 4: "Engagement and Henna Night Makeup: Looks and Ideas"
  (primary keywords: engagement makeup, henna night makeup; intent: informational)

# TASK
Create the SEO outline for all five pages.

# CONSTRAINTS
- Use only the keywords and questions provided above. Do not invent
  keywords, search volumes, statistics, prices, or competitor names.
- Each page has its own primary keyword. No two pages may target the same one.
- Include "Baku" naturally in the title, one heading, the intro, and the
  conclusion. Do not repeat the keyword unnaturally.
- No health, skin-result, or religious claims. For henna night, say only
  that traditions vary by family and region; do not describe specific
  traditions as fact.
- Do not mention venues, brands, or named people.
- Where a salon-specific fact is needed (price, hours, availability), use a
  placeholder such as [price on request] or [Salon Name].
- Use only the PAA questions provided for FAQ sections.
- Headings must be natural and descriptive, not keyword-stuffed.
- Internal links must follow this rule: every supporting page links to the
  pillar; the pillar links to all four supporting pages; supporting pages
  may link to each other only where it helps the reader.
- Every page ends with a call to action using [WhatsApp number] and [Phone number].

# OUTPUT FORMAT
For each of the five pages, return:
1. Page type and primary keyword, secondary keywords (from the list), and
   search intent in one sentence
2. H1 and meta title (max 60 characters)
3. Meta description (max 155 characters)
4. Outline with H2 and H3 headings, and one line under each H2 saying what
   it covers
5. FAQ: 3-4 questions (from PAA)
6. Internal links: anchor text and target page
7. Closing call to action (one sentence)
```
