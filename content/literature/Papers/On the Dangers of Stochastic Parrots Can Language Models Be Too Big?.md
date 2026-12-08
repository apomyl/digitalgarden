---
publish: true
created: 2026-11-04T11:25:31.960Z
modified: 2026-11-05T16:14:05.289Z
tags:
  - aisafety
  - scientific-papers
---

> [!garden] Summary
> What are the dangers of the ever increasing size of LLMs and the resources they require to train?

#### Notes

Environmental and financial costs

- The author states that a large transformer model emitted $284t$ of $CO_2$ to train and that for a small increase in performance the cost was \$150,000
  - this seems miniscule to what must be emitted today
  - training now would emit ~10000-15000t of $CO_{2}$ for training but emit even more from _inference emissions_ from the continuous large-scale continuous usage.
- Marginalised groups (third world countries with climate crises) are more affected and get less benefit from these models

Unfathomable training data

- Large internet datasets amplify biases and harms
  - internet data overepresents younger populations from developed countries
  - “For instance, GPT-2’s training data is sourced by scraping outbound links from Reddit, and Pew Internet Research’s 2016 survey reveals 67% of Reddit users in the United States are men, and 64% between ages 18 and 29.”
  - “Similarly, recent surveys of Wikipedians find that only 8.8–15% are women or girls”
- Changing social views
  - social movements create new ideas that may make datasets stale,
  - "Social movements produce new norms, language, and ways of communicating. This adds challenges to the deployment of LMs, as methodologies reliant on LMs run the risk of ‘[[Value-Lock]]’, where the LM-reliant technology reifies older, less-inclusive understandings."
  - “Perhaps **fine-tuning approaches could be used to retrain LMs**, but here again, what would be required is thoughtful curation practices to find appropriate data to capture reframings and techniques for evaluating whether such fine-tuning appropriately captures the ways in which new framings contest hegemonic representations.”
    - are fine-tuning approaches being used? is the ability for LLMs to search enough?
- We need to curate datasets and document them
  - datasets need to be curated to improve the harms of bias and documented to allow for potential accountability
  - "Birhane and Prabhu note, echoing Ruha Benjamin (15), “Feeding AI systems on the world’s beauty, ugliness, and cruelty, but expecting it to reflect only the beauty is a fantasy.” (p.1541)"
  - "When we rely on ever larger datasets we risk incurring documentation debt, i.e. putting ourselves in a situation where the datasets are both undocumented and too large to document post hoc."

Harms

- “The ersatz fluency and coherence of LMs raises several risks, precisely because humans are prepared to interpret strings belonging to languages they speak as meaningful and corresponding to the communicative intent of some individual or group of individuals who have accountability for what is said.” (Bender et al., 2021, p. 8)

Solutions

- be mindful when designing datasets
  - thorough documentation
- include energy and compute efficiency as part of model evaluation
- value sensitive design
  - "working with (stakeholders) to identify their values, and designing systems that support those values"

“In summary, we advocate for research that centers the people who stand to be adversely affected by the resulting technology, with a broad view on the possible ways that technology can affect people. This, in turn, means making time in the research process for considering environmental impacts, for doing careful data curation and documentation, for engaging with stakeholders early in the design process, for exploring multiple possible paths towards longterm goals, for keeping alert to dual-use scenarios, and finally for allocating research effort to harm mitigation in such cases.” (Bender et al., 2021, p. 10)

#### References
