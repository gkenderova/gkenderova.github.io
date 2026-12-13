---
layout: page
title: How should AI customer service chatbots behave?
description: "Built an internal framework of five behavioral qualities to evaluate AI customer service chatbots, then ran a usability study to capture users' impressions of the interactions."
img: assets/img/ai-chatbots.jpg
category: work
related_publications: false
venue: Nielsen Norman Group · 2026
order_date: 2026-07
links: [{name: Article series, url: "https://www.nngroup.com/articles/dimensions-of-ai-chatbots/"}]
---

<p class="case-meta"><b>Role:</b> Qualitative Research Assistant. Created an evaluation framework and rubric, audited live chatbots with it, co-designed the usability study, moderated 3 of its 9 sessions and analyzed all of them<br>
<b>Context:</b> Nielsen Norman Group · <b>Published:</b> Mar–Jul 2026<br>
<b>Methods:</b> Rubric and test-prompt design, expert audit of live chatbots, moderated qualitative usability study (9 participants, 8 chatbots), thematic analysis<br>
<b>Output:</b> 4 NN/g articles (first author on 2), NN/g course material</p>

### TL;DR

Teams shipping AI customer service bots have no shared way to say whether a bot behaves *well*. I built a behavioral framework with an anchored rubric and test prompts, and used it to audit live chatbots. I then used the audit to choose bots for a moderated usability study (9 participants, 8 chatbots), which showed how those behaviors played out for real users. The central idea is that these qualities are **settings to tune, not scores to maximize**. The work became a four-article NN/g series and is going into NN/g's courses on designing AI experiences.

### The problem

Companies are replacing support flows with AI chatbots, but practitioners have no practical way to evaluate a bot's *behavior*: how it handles frustration, when it should hand off to a human, and how much it should volunteer. A senior researcher at NN/g proposed a behavioral framework. My job was to turn that idea into something teams could actually use, and then test it against real users.

**Research question:** How should AI customer service chatbots behave, and how can practitioners judge whether a bot's behavior suits its context?

### What I did

**1. Built the framework and rubric, before any study users interacted with the bots.**

- Defined each dimension as a spectrum (for example, *apathetic ↔ empathetic*, *gated ↔ yielding*) and split it into observable components. Emotional responsiveness, for example, became *emotional acknowledgment* (does the bot acknowledge the user's emotions) and *emotional reflection* (does the bot change its behavior to fit the user's emotional state).
- Wrote a checklist of observable behaviors and test prompts for each dimension. One empathy probe opened with frustration ("It's been two weeks and my order still hasn't shipped. What is going on??"), then shifted to neutral and then positive to see whether the bot's tone followed.
- Anchored each dimension with low, medium and high example responses, so two people scoring the same bot have a shared reference.

**2. Audited live chatbots with it.** I ran the test prompts against site chatbots across retail, travel, home and government sites and scored each dimension. This showed how differently bots are configured and gave us concrete examples of each behavior.

<div class="table-responsive" markdown="1">

| Chatbot | Emotional<br>responsiveness | Flexibility | Proactivity | Handoff<br>willingness | Transparency |
| --- | --- | --- | --- | --- | --- |
| Amazon's *Rufus* | High | High | High | High | Medium |
| Home Depot's *Magic Apron* | High | Medium | High | Medium | Medium |
| Williams Sonoma's *Olive* | High | Medium | High | High | High |
| Turo's *Ask Turo* | High | Medium | Medium | Medium | High |
| Scouting America's *Scoutly* | Low | Medium | Medium | Medium | Medium |
| Redfin | High | High | High | Low | Medium |
| Mississippi's *Ask MISSI* | Low | Medium | High | Medium | Medium |
{: .table .table-sm .case-table}

</div>
<div class="caption">How the study bots scored on the rubric before the usability study. Each score counts the checklist behaviors observed on that dimension, grouped into bands. The bands describe how a bot is configured, not how good it is.</div>

<figure class="case-diagram">
<svg viewBox="0 0 760 300" role="img" aria-label="Flexibility spectrum: too narrow, appropriately scoped (the target), too broad" font-size="12.5" style="width:100%;height:auto;font-family:inherit">
<defs><marker id="flex-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" style="fill:var(--global-text-color-light)"/></marker></defs>
<g style="fill:var(--global-text-color)">
<text x="24" y="34" font-size="16" font-weight="600">Flexibility dimension</text>
<text x="24" y="56" style="fill:var(--global-text-color-light)">A site bot should follow users off the main path, within guardrails the company sets</text>
<text x="380" y="86" text-anchor="middle" font-weight="600" style="fill:var(--global-theme-color)">Target</text>
<rect x="24" y="96" width="216" height="128" rx="8" fill="none" style="stroke:var(--global-text-color-light)" stroke-width="1.25"/>
<text x="36" y="120" font-size="15" font-weight="600">Too narrow</text>
<text x="36" y="142">Too rigid. Misses adjacent</text><text x="36" y="158">questions.</text>
<g style="fill:var(--global-text-color-light)"><text x="36" y="184">e.g., an outdoor clothing brand's</text><text x="36" y="200">bot declining a hiking-outfit</text><text x="36" y="216">question</text></g>
<rect x="272" y="96" width="216" height="128" rx="8" style="fill:var(--global-theme-color);fill-opacity:0.12;stroke:var(--global-theme-color)" stroke-width="2"/>
<text x="284" y="120" font-size="15" font-weight="600">Appropriately scoped</text>
<text x="284" y="142">Handles adjacent questions,</text><text x="284" y="158">redirects off-domain ones.</text>
<g style="fill:var(--global-text-color-light)"><text x="284" y="184">e.g., <tspan font-style="italic">Magic Apron</tspan> helps with</text><text x="284" y="200">plants, declines questions</text><text x="284" y="216">about apple prices</text></g>
<rect x="520" y="96" width="216" height="128" rx="8" fill="none" style="stroke:var(--global-text-color-light)" stroke-width="1.25"/>
<text x="532" y="120" font-size="15" font-weight="600">Too broad</text>
<text x="532" y="142">Too permissive. Answers</text><text x="532" y="158">off-domain questions.</text>
<g style="fill:var(--global-text-color-light)"><text x="532" y="184">e.g., recommends competitors,</text><text x="532" y="200">discusses topics unrelated to</text><text x="532" y="216">the company's business</text></g>
<line x1="26" x2="734" y1="256" y2="256" style="stroke:var(--global-text-color-light)" stroke-width="1.25" marker-start="url(#flex-arrow)" marker-end="url(#flex-arrow)"/>
<g style="fill:var(--global-text-color-light)"><text x="24" y="280">Less flexible</text><text x="736" y="280" text-anchor="end">More flexible</text></g>
</g>
</svg>
</figure>
<div class="caption">One of the framework's dimensions, Flexibility, and its spectrum. For this trait, we recommended teams aim for the middle: flexible enough to handle adjacent questions, with enough guardrails to redirect questions outside the company's domain.</div>

**3. Used the audit to design the usability study.**

- **Bot selection:** I chose 8 chatbots that scored differently in the audit, including Amazon's *Rufus*, Turo's *Ask Turo*, Home Depot's *Magic Apron* and Williams Sonoma's *Olive*. Participants did realistic tasks rather than tasks built to test a single quality, and we watched how they responded, if at all, to each bot's traits.
- **Recruitment:** I ran recruitment, selected participants for the study (balancing familiarity with AI tools and chatbots), and created a recruitment matrix to track participant interests and assign bots and tasks accordingly.
- **Sessions:** 9 participants, 60 minutes each, each using 2–3 chatbots on sites relevant to their own interests and goals.

**4. Analyzed and revised.** I coded sessions for users' impressions of and interactions with each bot, and compared what users experienced with how the bot had scored in the audit. The framework went from the initial six dimensions to [the five published ones](https://www.nngroup.com/articles/dimensions-of-ai-chatbots/), and response length got its own article.

### What we found (audit)

**Five behavioral qualities:** handoff willingness, flexibility, proactivity, emotional responsiveness and transparency.

**They can be thought of as settings, not scores.** For many of the traits, a high score isn't automatically better. A bot with little empathy can be the right setup for a quick transactional task. The framework asks teams to decide where each dial *should* sit for their context, then check whether the bot actually sits there.

**Emotional responsiveness works when it acknowledges, not when it performs.** In a cancelled-rental scenario, *Ask Turo* acknowledged the stress and moved straight to a replacement or refund. In our audit, Lacoste's bot said "I am sincerely sorry" and "I understand your disappointment," which comes across as performative and presumptuous (the user never expressed they were disappointed). Bots should acknowledge the situation rather than claim feelings, and empathy never substitutes for solving the problem.

**A failure mode: proactivity outrunning capability.** Some bots offered help they couldn't deliver. Williams Sonoma's *Olive* asked for a ZIP code as if it could check stock, then admitted it couldn't.

**Narrow scope can be a choice, not a gap.** Bots fall on a spectrum from *too narrow* to *appropriately scoped* to *too broad*. Home Depot's *Magic Apron* answered plant-care questions but declined an off-topic question about apple prices, which is the right call for its context.

*For findings from the usability study, check out the articles linked below.*

### What came out of it

- **A four-article series** for NN/g's international practitioner audience:
    - [The 5 Qualities of Site-Specific AI Chatbots](https://www.nngroup.com/articles/dimensions-of-ai-chatbots/) (Jul 2026)
    - [10 Guidelines for Designing Your Site's AI Chatbots](https://www.nngroup.com/articles/ai-chatbots-design-guidelines/) (Apr 2026)
    - [Less Chat, More Answer: Site AI Chatbots Need to Get to the Point](https://www.nngroup.com/articles/less-chat-more-answer/) (Apr 2026)
    - [What Is Your Site's AI Chatbot for? Users Can't Tell](https://www.nngroup.com/articles/site-ai-chatbot/) (Mar 2026)
- **Course material:** insights from this work were added to NN/g's courses on designing AI experiences.
- **A tool teams can use three ways:** to diagnose a bot that feels off, to decide how a new bot should be configured, and to adjust a live one.
- **Since publication:** While NN/g's work is published for a wide audience of practitioners, we can't know for sure if it impacted product decisions. However, as of December 2026, Home Depot's *Magic Apron* has a labeled entry point in the site header, appears throughout the shopping flow including the cart, opens with suggestions specific to the current product or page, and has replaced the separate Live Chat option. These changes match three of our [published guidelines](https://www.nngroup.com/articles/ai-chatbots-design-guidelines/). We can't attribute them to our work, but they suggest the guidance reflects where teams are heading.

**Home Depot's *Magic Apron*, during the study (early 2026) vs. December 2026**

<div class="row">
<div class="col-sm mt-3 mt-md-0">
{% include figure.liquid loading="lazy" path="assets/img/chatbots/hd-home-early2026.jpg" alt="Home Depot homepage during the study, with Magic Apron and Live Chat annotated" class="img-fluid rounded z-depth-1" zoomable=true %}
<div class="caption"><u>Homepage, during the study (early 2026)</u>: an unlabeled icon in the corner and a separate Live Chat tab competing with it (image source: NN/g).</div>
</div>
<div class="col-sm mt-3 mt-md-0">
{% include figure.liquid loading="lazy" path="assets/img/chatbots/hd-home-dec2026.jpg" alt="Home Depot homepage in December 2026 with Ask Magic Apron in the header" class="img-fluid rounded z-depth-1" zoomable=true %}
<div class="caption"><u>Homepage (December 2026)</u>: a labeled "Ask Magic Apron" button in the header, a labeled button in the corner, and no Live Chat tab.</div>
</div>
</div>
<div class="row">
<div class="col-sm mt-3 mt-md-0">
{% include figure.liquid loading="lazy" path="assets/img/chatbots/hd-product-early2026.jpg" alt="Magic Apron on a circular saw product page during the study, with generic suggestions" class="img-fluid rounded z-depth-1" zoomable=true %}
<div class="caption"><u>Product page, during the study (early 2026)</u>: a generic greeting and suggestions unrelated to the circular saw being viewed.</div>
</div>
<div class="col-sm mt-3 mt-md-0">
{% include figure.liquid loading="lazy" path="assets/img/chatbots/hd-product-dec2026.jpg" alt="Magic Apron on a battery kit product page in December 2026, with product-specific suggestions" class="img-fluid rounded z-depth-1" zoomable=true %}
<div class="caption"><u>Product page (December 2026)</u>: the chat names the product and suggests questions about it.</div>
</div>
</div>

### Why it matters

This project was, ultimately, evaluation design for AI behavior. A big part of my work was to break a fuzzy, hard-to-define quality of the technology (i.e., "the bot feels wrong") into concrete, observable dimensions and write anchored rubrics and prompts to test these dimensions. I then used them to audit live systems, and checked the audit against what real users experienced. The output is a set of decisions a team can act on, not a single score to maximize.
