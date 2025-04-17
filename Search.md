# Searching the SDG Commons

The SDG Commons uses two different search methods.

# Semantic search

Under the hood, a Large Language Model (LLM) scores the documents in the database based on how close they are to the search term, even if they do not contain the words actually used in the search term itself. For example, if your search term is `machines for agriculture`, the SDG Commons could return documents that contain the words "farming tech", even if they do not have the words "machine" and "agriculture" in them. 

* Access semantic search from the home tab, like this: `https://sdg-innovation-commons.org/search/all?search=machines+for+agriculture`. 

* If you want to access only a particular type of document, use the tabs that appear just above the top search results. For example, a solutions-only search URL looks like this: `https://sdg-innovation-commons.org/search/solution?search=machines+for+agriculture&page=1`

* Semantic search does not *select* documents; rather, it *ranks* them. Each search returns all documents in the database, ranked in terms of proximity to the search term. For this reason, **semantic search is not an appropriate tool to count documents in the database**. It cannot, by itself, answer questions such as "how many solutions have the Accelerator Labs mapped that involve machines for agriculture?". What it does best is answer questions of proximity. What are the documents in my database that most closely fit my query?

* Long search strings (over one sentence) can result in long processing times (minutes), and even in the semantic search engine returning no results. If this happens, try shortening the search string.

* The SDG Commons uses a semantic search algorithm that has a stochastic component. This means that running the same query twice will not necessarily yield identical results. 

# Textual search

**As of 2025-02-04 textual search is temporarily not implemented in the SDG Commons itself. However, the legacy Accelerator Labs platforms, which interact with the same database, do have textual search**.

A  regular search that returns the documents that contain the exact words in the search term. 

* Access textual search from the main menu at the top of the window:

     * Solutions => `What we see`
     * Experiments and action plans => `What we test`
     * Blogs, publications, news, press releases about the Accelerator Labs from UNDP's websites => `What we learn`

* A textual search for solutions only has URLs that look like this: `https://sdg-innovation-commons.org/see?search=machines+for+agriculture`

# Adding search results to a board

The results of a search can be added to a board. 

* To add a **single note** to a board, click on the `Add to board` button on the note. A pop-window opens. Start typing the name of the board you want to contribute to, then select the board as appropriate, then click on the `Add to board` button. If you type something that does not correspond to the title of any board, a new board with the title you typed will be created, and the note added to it, when you click on the `Add to board` button.

* To add **an entire page of search results** to a board, click on the `Options` button next to the search text box, then select `Add all to board`.