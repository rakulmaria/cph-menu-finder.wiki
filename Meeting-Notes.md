# 02-12-2026

## Progress This Week

- Backbone
- Closeness + Betweenness
  - Closeness: most ingredients are equally far away from each other (from 9 to 4 steps, median 5)
- Discussion: Price ranges vs. Cuisine type, but most restaurants just fall into a solid 2

## Blockers & Challenges

- 

## Questions for Supervisor

1. How to interpret betweeenness measures
   1. Look at the top & bottom
   2. Low Degree and High Betweenness
   3. How often a ingredient is mentioned in menus (%) vs. its betweenness

## Next Steps & Action Items

- Types of cuisines vs. neighborhoods

---

*Notes from meeting:*

- Get an overview of what to add to the story
- What do we leave out using Wolt data vs what is on google maps
  - Coverage 
    - Based on price range
    - Restaurant types
    - Regions
  - How bias is Wolt compared to the rest? How is it limited?
- The LLM is a finding in itself
- Figure for the reader to get an overview of my journey, will help the text with a visualization since my path was non-traditional
- ? What The Ingredient?: <description of the title> 
- 8th to the 30th

---

# 18-11-2026

## Progress This Week

- NC backboning, reading article and trying to understand it
- playing around with different thresholds of the backbone
- writing
  
## Blockers & Challenges

- 

## Questions for Supervisor

1. how to select the threshold for the backbone?
   1. it is okay to get lower coverage and cut nodes
2. overwhelming to structure the report
   1. two tracks: the llm stuff we did in the beginning and the wolt track
   2. not sure how to structure it the best way, but maybe it is okay and then i get feedback from you after you read it? i feel like it is quite messy and all over the place and i am not sure how to narrow it down / simplify it. like what to drop and what to not drop.
3. How to interpret Cohens kappa
4. Network Analysis: how much am I expected to know. I've only had basic graph theory so I am learning this on-the-go. Am I expected to know the underlying math of NC backboning fx.

## Next Steps & Action Items

- Louvain can do overlapping communities, which is a shortcoming 
  - we don't care about overlapping communities
- find centrality in the network: what are the most central nodes
  - betweenness is a form of centrality
  - closeness 
- cheap / expensive
- high / low rated
- category
- neighbourhoods (?)
- look at cuisines and see missing ingredients
- plots:
  - c1, c2, c3, c4 and most interesting ingredient top 5/10 ingredients in cuisines
  - ratings and expensiveness
  - no. of recipes and no. of ingredients, similar to plot D

---

*Notes from meeting:*

- overall: 
- not above 50 pages (!)

---

# 11-11-2026

## Progress This Week

- i did the annotation of ingredients, stopped at 49 (incl. 50)
  - [1087 / 13556] where 625 were considered ingredients
- writing report, introduction + background
- i started to look at building a network of the verified ingredients, using networkx library
  - nodes = ingredients
  - edges = how often the ingredients are paired together in dishes
  - cheese -> tomato

## Blockers & Challenges

- I found out that what I did violates wolts terms of use. How do I go about that?
  - "13.6 The user will not (...) (vi) collect, use, copy, or transfer any information obtained from the Wolt Service without the consent of Wolt; (vii) use bots or other automated methods to use the Wolt Service; (...) (x) access the Wolt Service except through the interfaces expressly provided by Wolt, such as the Wolt App and Wolt Website."
  - in principle no need to make the data public

## Questions for Supervisor

1. 

## Next Steps & Action Items

- Extracting backbones: https://www.michelecoscia.com/?page_id=287 
- Betweenness and centrality 
- Ratings 
- Price range

---

*Notes from meeting:*

data model code.
```mermaid
// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs

Table venues {
  wolt_id string [pk] 
  name string
  slug string
  address string
  lat float
  lon float
  cuisine string
  tags string
  price_range int
  rating float
  rating_volume float
  short_description string
}

Table items {
  item_id string [primary key]
  wolt_id string [ref: > venues.wolt_id]
  venue string
  category string
  item string
  description string
  price_dkk float
}

Table item_ingredients {
  item_id string [ref: > items.item_id]
  ingredient_raw string [ref: > ingredients.ingredient_raw]
  description_raw string
}

Table ingredients {
  ingredient_raw string [pk]
  n int
  ingredient_verified string
  is_ingredient bool
}

Table ingredients_categories {
  ingredient_verified string [ref: - ingredients.ingredient_verified]
  category string
}
```


---


# 04-11-2026

## Progress This Week

- annotation of ingredients
  - from raw to ingredient
  - normalise (lower, strip, remove dots)
    - remove non-food stuff
      - drinks, juice, smoothie, lemonade, kaffe
      - dip, crust dip, dyppelse
  - an ingredient is an ingredient if it can be part of a recipe
  - use spacy to lemmatise the document
    - remove stop words (og, i, ved), punctuation, space
    - keeping nouns
  - build the data model (see image)
  - annotation, from most appeared ingredient to least appeared ingredient.
    - [762/13556] coverage 85.0%
    - 468 ingredients (294 non ingredients)
    - where to stop ?
      - continue for a bit, end up on a nice number (X)
      - end on 49 (til og med 50)

## Blockers & Challenges

- i did the langdetect for a sample of vesterbro but spotted that it also makes mistake
- didn't do it again because it takes a looong time and does it even add value ?
  - discard

## Questions for Supervisor

1. 

## Next Steps & Action Items

- main findings
  - finding the backbone of the network
    - desserts?
    - main dishes? fx
    - the venue type
    - areas, vesterbro, nørrebro, amager
  - more annotation on the type, jordbær -> fruit
- pipeline for extracting the data
- what would be an interesting finding?
- prices?
- location?
- cuisine?
- with number of ingredients?
- how expensive is a restaurant vs. how often it appears ?
  - betweenness: how central is the ingredient

- extract the ingredients for each things and look into the network
- annotate a bit more, end on a nice number
  
- understand ingredients across restaurants in copenhagen
  - this is the stepping stone to that

---

*Notes from meeting:*

Data Model (code):

```
// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs

Table venues {
  wolt_id string [pk] 
  name string
  slug string
  address string
  lat float
  lon float
}

Table items {
  item_id string [primary key]
  wolt_id string [ref: > venues.wolt_id]
  venue string
  category string
  item string
  description string
  price_dkk float
}

Table item_ingredients {
  item_id string [ref: > items.item_id]
  ingredient_raw string [ref: > ingredients.ingredient_raw]
  description_raw string
}

Table ingredients {
  ingredient_raw string [pk]
  n int
  ingredient_verified string
  is_ingredient bool
}
```

---

# 28-10-2026

## Progress This Week

- Manual verification done
  - 150 restaurants from the "disagreement" categories (diff url, or one model)
  - Terra performs a bit better than Luna (71.3% correct vs. 57.3% correct)
  - Incorrect menu links were broken URLs, closed restaurants, drink menus, special offers, wrong restaurants
- I was introduced to Logistic Regression analysis and performed it on the dataset, looking at what made a menu easier/more difficult to find
  - I looked at multiple hypothesis before performing the analysis
- `fetch_menus.py` data   --> very raw
- Wolt script + Wolt data --> more streamlined
- Spacy

## Blockers & Challenges

- 

## Questions for Supervisor

1. Do you offer feedback on the draft report? When? 2-4 weeks
   1. 1st of december(ca) or before (doesn't need to be done!)

## Next Steps & Action Items

- google translate package: googletrans 4
- langdetect: package to detect language
- extract the description into igredients and see if we can infer them from dtu's dataset

---

*Notes from meeting:*

---

# 07-10-2026

## Progress This Week

### Dataset on menulinks done

- Queried gpt-luna and gpt-terra for the full dataset after filtering out restaurant types and non-operational restaurants
- Cost ~$75 (19 + 56) for all restaurants
  - luna spend less on input and output and doesn't reason as much as terra (due to its intelligence)
  - terra spends most of its cost on processing the input 
  - they spend roughly the same amount on web-searching (16 vs 18)
- The menus mostly come from "official_website" sources, and most are labelled in HTML structure
  - For 2707 restaurants, the models completely agree on `hasFoundMenu`
  - Whereas 1627 of them are *exactly* the same URL (after normalising)

### Manual verification - annotation codebook

- I created an annotation codebook and a script so I can run it on 10% of the data where models disagree on the menu URL (not hasFoundMenu)
- This is totally 1498 restaurants that need manual verification
- Annotation codebook:
  - Two labelling cases.
  - Case 1: model found a URL, so it must be checked
    - Correct (official website)
    - Incorrect (third party)
  - Case 2: only one model found a URL, while the other didn't
    - Correct (no menu to be found)
    - Incorrect (able to find a menu)

## Blockers & Challenges

- 

## Questions for Supervisor

1. Look through annotation codebook definitions together ? 
2. Query LLMGateway with the menu URL and ask it to return the menu in structured JSON ?
3. Can I cite a lecture that I had in DITW on annotation codebooks ? 
   1. prefer to reference something they have access to
4. Can I cite my previous research project (that is unpublished)? I can add the report to the GitHub repo from spring
   1. add it to github

## Next Steps & Action Items

- plot for if there was a website or not to see patterns
- for all restaurants where models agree on the same link
  - or one found one
  - download that using requests or bs or something like that
- open source models for extracting that
- but how to do it properly, how to break down a dish into ingredients etc.
- use itus copilot fx. and what to use
- settle on the ingredient

---

*Notes from meeting:*

---

# 30-09-2026

## Progress This Week

- manual inspection of 10% sample test
- i think we should run it with gpt terra and/or luna
    - for example, do luna first and if not found menu, try terra
  - luna pricing: 2.83$ on 10% = 28$
    - (luna-5.6 0.2$ in 1.2$ out -- while luna-6 is 50% less)
  - terra pricing: 8.53$ on 10% = 85$
    - (2$ in 12$ out)


## Blockers & Challenges

- 25% disagreement between the GPT models, leaves us with roughly 1000 restaurants to manually inspect
- Idea: use crowdsourcing annotation for inspecting these 1000 restaurants?
  - i'd build the crowdsourcing platform myself and distribute it

## Questions for Supervisor

1. 

## Next Steps & Action Items

- Remove unwanted restaurants before prompting next time (see cleaning notebook)
- 

---

*Notes from meeting:*

- filter out dummy restaurants
- pass through models
- select 100-200
- agree on how to label them
- plot types X correct %

---

# 21-09-2026

## Progress This Week

- 10% sample test
- Claude was very expensive. Caching is opt-in on Claude, possibly it? Thinking is also default.
- Tested Claude with explicit caching, ~50% cheaper (46%)
- `hasFoundMenu`
  - Agreement matrix: ~75% agreement
  - Fleiss' kappa: 0.538 (moderate agreement = 0.41 - 0.6)
- Not sure how to do text normalisation
  - `thefuzz` package: string comparisons using levenshtein distance: https://en.wikipedia.org/wiki/Levenshtein_distance
  - using regex before to remove https:// and www. etc.
  - what else?

## Blockers & Challenges

- 

## Questions for Supervisor

1. 

## Next Steps & Action Items

- do some data cleaning, remove non-restaurant types from the data
- manually inspect 100 restaurants
- inspect where models agree and disagree regarding restaurant type and/or price

---

*Notes from meeting:*

- figure out what restaurants are highly unplausible to predict
- maybe take only restaurant_types = restaurant (discard kebabplaces, low-end pizza places, gas stations etc.)
- look at restaurant types and non restaurant types
- 100 restaurants
- disable thinking, enable caching
- where do the models agree on types
- take a step back and do some data cleaning
- agree rate vs. restaurant type and/or price
- michele's students name: Lasse Buschmann Alsbirk

---

# 14-09-2026

## Progress This Week

- Prompt Engineering
- Manual runs: 20 restaurants. overall results (3 tries, 2 models)
  - correct: ~0.7%
  - suboptimal: ~0.08%
  - incorrect: ~0.22
  - overall, claude did better at finding correct results while copilot has more incorrect results and no suboptimal
- Considering TDD instead of trial and error? but it costs
  - `promptfoo` and `deepeval`

## Blockers & Challenges

- 

## Questions for Supervisor

1. Writing from research project, how much to re-use?
2. My goal is to hand-in pre-christmas, is that doable

## Next Steps & Action Items

- Try to see if we can get menu information in structured JSON from the menu links we have now
- Dishes or ingredient level?
- LLM Gateway: run it for 400 restaurants -- 3 models

---

*Notes from meeting:*

---


# 09-09-2026

## Progress This Week

- Worked on a bit of prompt engineering + reading up on the topic
- Collected data using my prompt, and using the mini-box
- Used [AI Models Directory](https://llmgateway.io/models?view=table&filters=1&webSearch=true&vision=true&sortField=provider&sortDir=asc&category=reasoning) to figure out what LLMs to choose
- Read article about flavour networks
- [What's on the menu? project](https://clickhouse.com/docs/get-started/sample-datasets/menus)

## Blockers & Challenges

- I really need a plan with some deadlines
- Since menu data is so unavailable, thinking about just building a platform where we can systematically collect it
  - Have restaurants upload images of their current menu
- How to evaluate LLMs response? When do I know that a menu is correct or not?
- Already hit API usage limit. Managed to get from 5 models, wanted 7

## Questions for Supervisor

1. How can I know how "well" LLM's respond?
2. "Inter-annotator agreement" such as Krippendorff’s Alpha ?
3. why is prompt repeated N times? is it to see if responses are the same or to check for hallucination or what?
4. Maybe it would be better to just ask for getting the data in the same structured format? Because right now I just get a link to a possible menu, which can be HTML PDF JPG etc., and getting it from there to structured is a complicated process
5. 

## Next Steps & Action Items

- Pick one model and use it, or two
- next week: settle on prompt
- try for all of CPH
- C40s: https://www.c40.org/ 
- data ready in 1 month!

1. Extract the menu and save it
2. Extract ingredients from the menus
3. Use two models, have them do the same work, see if they agree

- Avoid japanese, chinese and arabic restaurants. Focus on european / USA

---

*Notes from meeting:*

---

# XX-11-2026

## Progress This Week

- 

## Blockers & Challenges

- 

## Questions for Supervisor

1. 

## Next Steps & Action Items

---

*Notes from meeting:*

---
