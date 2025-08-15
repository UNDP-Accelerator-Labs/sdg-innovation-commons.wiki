# Data model

The SDG Commons represents reality through notes and their metadata; boards; and metaboards.

## Notes

Notes are the data proper of the SDG Commons. They come in four types:

* **Action learning plans (ALPs)** document the thinking process that the Labs use to choose a new issue (problem of opportunity) to work on. They often come in multiples, as the Labs continue to work on the issue but shifting its stance as it sees new opportunities to make way. Closing plans look back at what was learned in the process. They are created and inputted directly on the SDG platform by the Labs.
* **Experiments** document the Labs' experimental design and results; hypothesis, methodology, quantitative results and inference thereon. They are created and inputted directly on the SDG platform by the Labs.
* **Solutions** document grassroots innovation found by the Labs "in the wild". They are inputted directly on the SDG platform by the Labs, based on interviews, websites, or direct observation.
* **Blogs and publications** are articles, publication, press releases or web pages scraped from UNDP's corporate websites. These are the only notes that are added to the SDG Commons not directly by the Labs. 

## Metadata

Notes come with metadata that depend on the type of notes. 

### Countries

`Countries` is an array, as some notes might refer to multiple locations. It is available for notes of all types.

The source for countries is the `Admin 0 - Countries` file in [Natural Earth](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/). Countries map to regions according to UNDP's classification: `https://geohub.data.undp.org/api`. (**To verify upon Jeremy's return**)


### Sustainable Development Goals

One or more `Sustainable Development Goals` (SDG) are associated to each Action Learning Plan, Experiment and Solution, but not to Blogs and publications. 

For more information see the [SDGs official page](https://sdgs.un.org/goals). 

### Thematic areas

One or more `thematic areas`are associated to each Action Learning Plan, Experiment and Solution, but not to Blogs and publications. Thematic areas are element of a folksonomy: the creators of the notes enter them based on what they think others that might find the note useful might search for. 

### Data sources

Notes of types Action Learning Plan and Experiment come with a `datasources` array. The various data sources also constitute a folksonomy. 

### Methods

Notes of types Action Learning Plan and Experiment come with a `methods` array. The various methods also constitute a folksonomy.


## Boards and metaboards

See the dedicated pages in this wiki. 

# Data quality issues

* **Data structure**. The SDG Commons went through several iterations of prototyping, learning from the prototype and rolling out a new version. As a result, over the years the forms through which ALPs, experiments and solutions are collected changed: they acquired new fields and lost others, for example. This means that the data are not completely homogenous, with the older records missing some metadata.
* **Incomplete data**. Not all Labs have always submitted ALPs and (especially) solutions to the SDG platform. Some work was documented in ad-hoc repositories. Depending on the information you are trying to get to, it might be worth reaching out to individual Labs or UNDP more in general to check if they have data which is unavailable on the SDG Commons.
* **Scraping of corporate websites**. UNDP websites do not follow a strict standard as to the form of their URLs. The notes of types blog, publications, press releases etc. are created by a web scraper looking for the term "Accelerator Labs" in several languages. Given that these terms are natural language words, false positives are common. Additionally, earlier versions of the scraper scanned the entire HTML of the returned page, including sections like "Other relevant reading". So, blogs that *do not quote* the words "Accelerator Labs" at all are sometimes included, just because the scraper found those words in the previews of *other* blogs from the same UNDP office.

