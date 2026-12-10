---
layout: page
title: How should AI customer service chatbots behave?
description: A framework of five behavioral qualities for judging whether a site's AI chatbot behaves right for its context.
img: assets/img/ai-chatbots.jpg
category: work
related_publications: false
venue: Nielsen Norman Group · 2026
order_date: 2026-07
links: [{name: Article series, url: "https://www.nngroup.com/articles/dimensions-of-ai-chatbots/"}]
---

<div class="row">
<div class="col-sm-12">
<p><b>Role:</b> Qualitative Research Assistant. I developed the framework and co-authored the four-article series with Maria Rosala and Tanner Kohler · <b>Context:</b> Nielsen Norman Group · <b>Published:</b> Mar–Jul 2026<br>
<b>Methods:</b> Moderated qualitative usability study, behavioral coding, rubric design · <b>Output:</b> 4 NN/g articles (first author on 2), NN/g course material</p>
</div>
</div>

### TL;DR

Teams shipping AI customer service bots have no shared way to say whether a bot is behaving *well*. I ran a moderated usability study of 8 live chatbots, coded the sessions for behavioral failures and turned the results into an evaluation framework of five behavioral qualities with anchored rubrics. The key reframe is that these qualities are **settings to tune, not scores to maximize**: more emotional responsiveness or flexibility isn't automatically better. The framework is published as an NN/g article series and is being added to NN/g's courses on designing AI experiences.

### The problem

Companies are replacing support flows with AI chatbots, but practitioners have no practical way to evaluate a bot's *behavior*: how it handles frustration, when it should hand off to a human, how much it should volunteer. A senior researcher at NN/g proposed the idea of a behavioral framework. My job was to turn that idea into something teams could actually use.

**Research question:** How should AI customer service chatbots behave, and how can practitioners judge whether a bot's behavior suits its context?

### What I did

- **Study design:** A moderated qualitative usability study built around realistic scenarios with emotional stakes: damaged goods, time pressure, refunds and account problems.
- **Keeping conversations natural:** Participants saw only the scenario. Facilitators held separate backup prompts, so the conversations didn't follow a script.
- **Screening:** I balanced chatbot familiarity, checked that participants could put their experience into words, and excluded professional participants and people working in the industry.
- **Sample:** 9 participants using 8 live chatbots, including Turo, Williams Sonoma's Olive, Amazon's Rufus and Magic Apron.
- **Analysis to rubric:** I coded the sessions for behavioral failure patterns, then wrote a rubric with anchored low, medium and high examples for each dimension.
- **Grounding:** I connected the framework to prior HCI work on mixed-initiative interaction and conversational agents (Horvitz; Ashktorab et al., CHI '19; Følstad et al.; Liao et al., CHI '20).



### What I found

**Five behavioral qualities:** handoff willingness, flexibility, proactivity, emotional responsiveness and transparency.

**They're settings, not scores.** A high score isn't automatically better. A bot with little empathy can be the right setup for a quick transactional task. The framework asks teams to decide where each dial *should* sit for their context, then check whether the bot actually sits there.

**Emotional responsiveness works when it acknowledges, not when it performs.** When a Turo host cancelled and a participant was left waiting for a car, Ask Turo acknowledged the stress and moved straight to a replacement or refund. Lacoste's bot said "I am sincerely sorry" and "I understand your disappointment," which came across as presumptuous. Bots should acknowledge the situation, not claim feelings, and empathy never substitutes for resolving the problem.

**A failure mode: proactivity outrunning capability.** Some bots offered help they couldn't deliver. Williams Sonoma's Olive asked for a ZIP code as if it could check stock, then admitted it couldn't.

**Narrow scope can be a choice, not a gap.** Bots fall on a spectrum from *too narrow* to *appropriately scoped* to *too broad*. Home Depot's Magic Apron answered plant-care questions but declined an off-topic question about apple prices, which is the right call for its context.

**Transparency has four parts:** identity, capability, rationale and privacy. These line up with the disclosure requirements in Article 50 of the EU AI Act.

**Users want answers, not conversation.** Participants treated site chatbots like search bars: short queries, quick skimming. That led to a "truncated pyramid" response structure, with the answer first and detail on request.

### What came out of it

- **A four-article series** for NN/g's international practitioner audience:
  - [The 5 Qualities of Site-Specific AI Chatbots](https://www.nngroup.com/articles/dimensions-of-ai-chatbots/) (first author, Jul 2026)
  - [10 Guidelines for Designing Your Site's AI Chatbots](https://www.nngroup.com/articles/ai-chatbots-design-guidelines/) (first author, Apr 2026)
  - [Less Chat, More Answer: Site AI Chatbots Need to Get to the Point](https://www.nngroup.com/articles/less-chat-more-answer/) (Apr 2026)
  - [What Is Your Site's AI Chatbot for? Users Can't Tell](https://www.nngroup.com/articles/site-ai-chatbot/) (Mar 2026)
- **Course material:** the framework is being added to NN/g's courses on designing AI experiences.
- **A tool teams can use three ways:** to diagnose a bot that feels off, to decide how a new bot should be configured, and to adjust a live one.

### Why it matters

This is evaluation design for AI behavior. I broke a fuzzy quality ("the bot feels wrong") into measurable dimensions, wrote anchored rubrics and test scenarios, and framed the output as decisions a team can act on rather than a single score to maximize.
