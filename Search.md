# Searching the SDG Commons

The SDG Commons uses two different search methods.

# Semantic search

Semantic search is the default search methods of the SDG Commons. Under the hood, a Large Language Model (LLM) scores the documents in the database based on how close they are to the search term, even if they do not contain the words actually used in the search term itself. For example, if your search term is `machines for agriculture`, the SDG Commons could return documents that contain the words "farming tech", even if they do not have the words "machine" and "agriculture" in them. The particular model used is Llama 3.1.

* Access semantic search from the home tab, like this: `https://sdg-innovation-commons.org/search/all?search=machines+for+agriculture`. 

* If you want to access only a particular type of document, use the tabs that appear just above the top search results. For example, a solutions-only search URL looks like this: `https://sdg-innovation-commons.org/search/solution?search=machines+for+agriculture&page=1`

* Semantic search does not *select* documents; rather, it *ranks* them. Each search returns all documents in the database, ranked in terms of proximity to the search term. For this reason, **semantic search is not an appropriate tool to count documents in the database**. It cannot, by itself, answer questions such as "how many solutions have the Accelerator Labs mapped that involve machines for agriculture?". What it does best is answer questions of proximity, like "what are the documents in my database that most closely fit my query?". 

* For this reason, semantic search always returns the entire set of documents that you are searching among. For example, typing `waste management` in the search box in the home page yields this page, with over 10,000 documents (so essentially the entire database): https://sdg-innovation-commons.org/search/all?search=waste%20management.

* Long search strings (over one sentence) can result in long processing times (minutes), and even in the semantic search engine returning no results. If this happens, try shortening the search string.

* The SDG Commons uses a semantic search algorithm that has a stochastic component. This means that running the same query twice will not necessarily yield identical results. 

# Textual search

Textual search is a regular search that returns the documents that contain the exact words in the search term. The SDG Commons switches to textual search whenever you search within a pre-filtered subsets of notes. For example, navigate to `What we test` and select the tab `Experiments`, then open the filters and, from the methods, select `Behavioral insights` and `Behavioral science`. Type `waste management` in the search box, then click on the `Search` button to yield this page: https://sdg-innovation-commons.org/test/experiment?search=waste+management&methods=450, which only has 19 hits.

Choosing the `Experiments` tab *after* searching for `waste management`, like we did above, yields instead 307 results (all of the experiments), ranked by semantic proximity to the search term: https://sdg-innovation-commons.org/search/experiment?search=waste+management&page=1. Notice that, in this case, filters will not be available, except the one for countries. So:

* Search, then filter by note type: **semantic search**.
* Search while using filters: **textual search**.


# Adding search results to a board

The results of a search can be added to a board. 

* To add a **single note** to a board, click on the `Add to board` button on the note. A pop-window opens. Start typing the name of the board you want to contribute to, then select the board as appropriate, then click on the `Add to board` button. If you type something that does not correspond to the title of any board, a new board with the title you typed will be created, and the note added to it, when you click on the `Add to board` button.

* To add **an entire page of search results** to a board, click on the `Options` button next to the search text box, then select `Add all to board`.


# Search Analytics and Tracking

The SDG Commons tracks search queries to improve the platform and understand how users discover content. This analytics system helps us make the platform more useful and relevant to the community's needs.

## What We Track

When you perform a search, the following information is recorded:

* **Search query**: The exact terms you searched for
* **Platform/context**: Where you searched (all content, solutions only, experiments, etc.)
* **Search type**: Whether it was a semantic search or textual search
* **Results count**: How many documents matched your search
* **Timestamp**: When the search was performed
* **Filters applied**: Any filters you used (country, methods, etc.)
* **Search page URL**: The full URL of your search for context

For logged-in users, we also associate searches with your user account to provide personalized insights and improve recommendations.

## How Search Data is Used

Search analytics help us:

1. **Understand trending topics**: Identify which SDG-related topics and themes are most frequently searched by the community
2. **Improve search functionality**: Discover which searches return too many or too few results, helping us refine the search algorithms
3. **Content gap analysis**: Identify areas where users are searching but finding limited content, guiding future content curation priorities
4. **Platform optimization**: Track search patterns across different platforms (Solutions, Experiments, Action Plans) to improve navigation and filtering
5. **User experience**: Analyze common search paths to streamline the user journey

## Search Insights for Administrators

Platform administrators have access to a comprehensive search analytics dashboard that shows:

* **Top search terms**: Most frequently searched queries across the platform
* **Search trends over time**: How search patterns change and evolve
* **Platform-specific searches**: Which types of content users search for most
* **Zero-result searches**: Queries that didn't return relevant results, highlighting potential content gaps
* **Visual word clouds**: Interactive visualizations of search term frequency and relationships

These insights are used solely for improving the SDG Commons and are not shared with third parties.

## Privacy and Data Protection

* Search queries are stored securely and used only for platform improvement
* Individual search histories are protected and only accessible to you and platform administrators
* Anonymous search data (without user identification) may be aggregated for reporting purposes
* You can search without logging in, in which case searches are recorded anonymously

## Search Performance Monitoring

The analytics system also helps us maintain platform performance by:

* Identifying slow or problematic searches that need optimization
* Tracking search response times across different query types
* Monitoring system health and capacity for semantic search operations

This continuous monitoring ensures that the search functionality remains fast and reliable as the database grows.