# Annotation Codebook

Given a raw word extracted from menu descriptions, is it an ingredient, and if so, which ingredient does it stand for?

## Instructions:

We want to turn the free-text descriptions of dishes on Wolt into structured lists of ingredients.
The descriptions of all food items from venues delivering to the Copenhagen area were lemmatised with spaCy, keeping only nouns, proper nouns and foreign words.
The remaining word was stored as a *raw ingredient*.
Your job is to manually review these raw ingredients, so that we only keep real ingredients and so that different words for the same ingredient are counted as one.

Each item consists of a raw ingredient, how often it appears in the dataset, and up to three example descriptions it was extracted from.
Items are shown with the most frequent raw ingredient first.
For each item, first decide whether the raw ingredient names an ingredient (see _Definitions_), then follow the matching section below and assign one label:

- If the raw ingredient is an ingredient, follow _Case 1: Ingredients_
- If the raw ingredient is not an ingredient, follow _Case 2: Non-ingredients_

The annotation is done with `annotate_ingredients.py`, which writes your decision to two columns of `ingredients.csv`: `ingredient_verified` and `is_ingredient`.

## Definitions:

For clarification, we use these definitions in this task:

- *Raw ingredient*: A word (or a few words) as produced by the lemmatiser, lowercased. It may be misspelled, in another language, abbreviated or wrongly lemmatised, e.g. "kyling", "chicken", "mayo" or "bønn".
- *Ingredient*: A food or a prepared component that goes into a dish and that a guest could recognise in it, e.g. "tomat", "kylling", "ris", "brød", "pesto" or "tomatsauce".
  Varieties, cuts and prepared forms of a food are ingredients of their own, e.g. "rødløg", "forårsløg", "oksekød" and "pommes frites".
- *Non-ingredient*: Any word that does not name a *specific* food, e.g.
  - units, quantities and numbers: "x", "stk", "kilo", "gram", "co2e"
  - generic categories that do not say which food it is: "fyld", "protein", "grøntsag", "topping"
  - descriptors of taste, texture or preparation: "crispy", "spicy"
  - names of dishes or dish types rather than what is in them: "nigiri", "uramaki", "burger", "menu", "pitabrød"
  - drinks, which may appear in descriptions of meal deals: "sodavand", "øl"
  - menu wording, allergen and diet information: "valg", "valgfri", "gluten", "vegan"
- *Same ingredient*: Two raw ingredients are the same ingredient if they differ only in spelling, inflection, language or abbreviation, e.g. "kyling" and "kylling", "agurker" and "agurk", "chicken" and "kylling", "mayo" and "mayonnaise".
  A variety or a cut is not the same ingredient as its parent: "rødløg" is not "løg".

## General rules:

- Base your decision on how the word is used in the example descriptions, not only on the word itself. If the examples point to different meanings, choose the meaning of the majority.
- Verified ingredients are written in Danish, in lowercase and in the singular, using standard Danish spelling, e.g. "agurk", not "agurker" or "cucumber".
- Use the same verified ingredient every time. The tool warns you when you type an ingredient that no other word maps to yet, which helps catch typos and accidental new spellings.
- If you cannot decide within a short time, skip the item rather than guess.

## Responses & Labelling:

### Case 1: Ingredients.

The raw ingredient names an ingredient. Check whether it is already written as the verified ingredient should be (see _General rules_).
Assign one of the following labels:

- *Keep*: The raw ingredient is an ingredient and is already written correctly, e.g. "tomat", "rødløg" or "pommes frites". Press [enter].
  `ingredient_verified` = the raw ingredient, `is_ingredient` = 1.
- *Correct*: The raw ingredient is an ingredient, but it is misspelled, inflected, abbreviated, in another language, wrongly lemmatised or not written as a single compound, e.g. "kyling", "chicken", "mayo" or "bønn". Type the ingredient it stands for, e.g. "kylling", "kylling", "mayonnaise" or "bønne".
  `ingredient_verified` = the typed ingredient, `is_ingredient` = 1.

### Case 2: Non-ingredients.

The raw ingredient does not name an ingredient (see _Definitions_).
Assign the following label:

- *Drop*: The raw ingredient is not an ingredient, e.g. "x", "fyld", "protein", "spicy", "nigiri" or "sodavand". Press [d].
  `ingredient_verified` = the raw ingredient, `is_ingredient` = 0.

### Notes:

The tool has no notes field. Instead you can:

- *Skip* an item with [s] if you are unsure. It stays unreviewed and is shown again the next time the tool is run.
- *Undo* the last label with [u].
- *Quit* with [q] at any time. Every label is saved immediately, and the tool continues with the most frequent unreviewed item the next time it is run.

Write down any cases that needed a decision not covered by this codebook, so that the codebook can be extended and the same decision can be applied to similar words.
