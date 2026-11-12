# Annotation Codebook

Given a verified ingredient, what main category can it be labelled into?

## Instructions:

We want to label ingredients to their corresponding categories based on some specific, pre-defined categories.

The annotation is done with `annotate_ingredient_categories.py`, which writes your decision to one new column of `ingredients_verified.csv`: `category`

## General rules:

We follow the same categories as a scientific paper on "Flavor network and the principles of food pairing", where they use the following categories. The categories are considered self-explanatory. Like the ingredients, they are written in Danish; the paper's English name is given in parentheses:
- frugt (fruits)
- mejeriprodukter (dairy)
- krydderier (spices)
- alkoholiske drikkevarer (alcoholic beverages)
- nødder og frø (nuts and seeds)
- fisk og skaldyr (seafoods)
- kød (meats)
- krydderurter (herbs)
- planteprodukter (plant derivatives)
- grøntsager (vegetables)
- blomster (flowers)
- animalske produkter (animal products)
- planter (plants)
- korn (cereal)

The paper's categories were made for raw recipe ingredients, but our verified ingredients also include prepared components. We therefore add two categories of our own:
- sammensatte (composites: sauces, dressings, dips and dish-like components, e.g. "tomatsauce", "pesto", "hummus", "kebab", "falafel")
- brød, pasta og dej (bread, pasta and doughs, e.g. "brød", "burgerbolle", "tortilla", "spaghetti", "nudel")
- bælgfrugter
- ikke-alkoholiske drikkevarer

## Responses & Labelling:

Select the category in which you believe that the ingredient falls under, using your best judgement.

### Notes:

The tool has no notes field. Instead you can:

- *Skip* an item with [s] if you are unsure. It stays unreviewed and is shown again the next time the tool is run.
- *Undo* the last label with [u].
- *Quit* with [q] at any time. Every label is saved immediately, and the tool continues with the next unreviewed item the next time it is run.

Write down any cases that needed a decision not covered by this codebook, so that the codebook can be extended and the same decision can be applied to similar words.
