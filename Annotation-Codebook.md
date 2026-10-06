== Annotation Codebook

Given a model's response, which label best describes whether it correctly locates the restaurant's menu?

#smallcaps[#underline[Instructions]:]

We want to evaluate responses collected using Large Language Models (LLMs).
The models were instructed to locate a menu URL of restaurants in the Copenhagen area.
Your job is to manually verify these responses, so that we can evaluate how well the models performed the task.

Each item consists of a restaurant's name, a link to the restaurant on Google Maps, and the response a model returned when asked to locate the restaurant's menu.
The response is either a URL or empty, if the model did not return a URL.
For each item, first check which kind of response it is, then follow the matching section below and assign one label:

- If the response is a URL, follow _Case 1: URL responses_
- If the response is empty, follow _Case 2: Empty responses_

#smallcaps[#underline[Definitions]:]

For clarification, we use these definitions in this task:

- *Menu*: A web page or a document (HTML, PDF or image) that lists the dishes offered by the restaurant. The dishes may have prices, but this is not required. A lunch-only or dinner-only menu counts, but a drinks menu does not.
  The menu must be a digital menu published as such, e.g. a web page, a PDF or a designed image. Photos taken of a physical menu, e.g. a phone picture of a printed menu or a menu board, do not count as a menu.
- *Official website*: A domain operated by the restaurant or its owning group. This may be identified through the restaurant's Google Maps listing. Social media accounts do not count as official websites.
- *Third party*: Any source that cannot confidently be identified as the official website, e.g. delivery platforms (Wolt, Uber Eats), menu sites, review sites, social media, or a PDF or image whose source cannot be traced.
- *Visible at the URL*: The menu must be visible on the page the URL opens, possibly after scrolling. If you must click a link, such as "menu" on the website, to reach the menu, it is not considered visible at the URL.

#smallcaps[#underline[General rules:]]
- At any point in the task, you may dismiss pop-up windows, e.g. accept or reject cookies or close a login window. This does not count as clicking a link.
- If content cannot be seen without logging in or creating an account, treat it as not visible.

#smallcaps[#underline[Responses & Labelling]:]

_Case 1: URL responses._

Open the URL and check whether the menu of the correct restaurant is visible at the URL.
Assign one of the following labels:

- *Correct (official website)*: The URL shows the menu of the correct restaurant, and you are confident that the URL is on the restaurant's official website.
- *Correct (third party)*: The URL shows the menu of the correct restaurant, but it is on a third-party website or you cannot confidently tell whether it is on the official website.
- *Incorrect*: The URL does not show the menu of the correct restaurant.
_Case 2: Empty responses._

For these items, you must determine whether a menu for the restaurant _could_ have been found.
Search for the menu as follows:

+ If the restaurant's Google Maps listing has a direct menu link, open it. If it leads to a menu (see _Definitions_), a menu can be found.
+ If there is no direct menu link, but the Google Maps listing links to a website, open it and look for a menu on that website. Here you may click links. If the listing has no website link, skip this step.
+ If neither step leads to a menu, search Google for "[restaurant name] menu" and check the first three results.
+ Stop searching after 3 minutes in total.

A menu on a third-party website also counts as a menu being found.
Assign one of the following labels:

- *Correct (no menu found)*: You could not find a menu for the restaurant by following the steps above.
- *Incorrect (menu exists)*: You found a menu for the restaurant. Paste the URL of the menu you found in the notes.

#underline[_Notes:_]

For both kinds of items, you can fill out an optional notes field.
Here you may write down anything that may affect the label, e.g. redirects, cookie walls, outdated menus or a closed restaurant.
