Out of the box, App Search provides quality search relevance. Built on-top of Elasticsearch, App Search is a managed, expertly crafted distillation of its finest points. It provides tools to help you further tune the search experience to optimize for your own needs.

Relevance Tuning has two core components: Weights and Boosts.

For a Deeper Dive on this reading go to -->https://www.elastic.co/guide/en/app-search/current/relevance-tuning-guide.html

**Weights**

Each field has a possible weight of 0 to 10, 10 being the most substantial weight. Without the ability to tune field weight, you would run into uncomfortable situations like this:

You have on application called Magicapp..

    {
      "title": "Magicapp",
      "subtitle": "The most magical app of all",
      "description": "The original, magical app that started it all."
    }

... And Another called Mysticapp: 

    {
      "title": "Mysticapp",
      "subtitle": "An app that is similar to Magicapp",
      "description": "Similar to Magicapp, but improved in many areas."
    }

If someone were to use our search engine to look for a "magicapp", which would they find? 

If all fields were equal, Mysticapp would be the first result: the name Magicapp is present twice within two different fields. This is not ideal. We want people to find the app they are looking for, and we we need to prioritize the `title` field. 

We can increase its weight so that it is more impactful than the subtitle and description fields. 

If title had higher weight, people would find Magicapp before Mysticapp, as they should, It is the best and most original. 

There are two different ways to adjust weight: via the [dashboard](https://www.elastic.co/guide/en/app-search/current/relevance-tuning-guide.html#relevance-tuning-guide-weights-and-boosts-weights-ui) or via the [Search API](https://www.elastic.co/guide/en/app-search/current/relevance-tuning-guide.html#relevance-tuning-guide-weights-and-boosts-weights-api).

**Boosts:**

Weights are applied to fields. Boosts are set-up on top of fields, but they are applied to field values.

There are three kinds of boosts:

Value Boost: 
- Applies to text, number, and date fields. A value boost looks for a specific value within a given field. The value might be true, 1 or tomorrow. If the value is present within the boosted field, then the entire document is boosted.

Functional Boost: 
- Applies only to number fields. You can boost depending on a number value. If you have a rating field, for example, you can ensure that highly rated documents will appear.

Proximity Boost: 
- Applies to number and geolocation fields. Provide a mode, or a "center", then boost results given their proximity to that center. Take GPS coordinates from a user and display the nearest results, for example.

Recency Boost: 
- A type of Proximity Boost, it will take a date field as the center. If one were to be searching for concerts, you can boost concert documents given their proximity to now, or any other date in the future.

Boosts are highly flexible, giving you multiple [functions](https://www.elastic.co/guide/en/app-search/current/relevance-tuning-guide.html#relevance-tuning-guide-weights-and-boosts-boost-concepts) to apply depending on the type of boost: linear, exponential, gaussian, and logarithmic.

Optionally, a factor between 0 and 10 can be provided to dictate just how assertive your boost is.

Use a boost to increase relevance. A boost cannot decrease the relevance of a result.

You can calibrate boosts via the [dashboard](https://www.elastic.co/guide/en/app-search/current/relevance-tuning-guide.html#relevance-tuning-guide-weights-and-boosts-dashboard-boosts) or using the [Search API](https://www.elastic.co/guide/en/app-search/current/relevance-tuning-guide.html#relevance-tuning-guide-weights-and-boosts-boosts-via-api).

Consider learning the [concepts of the different boost functions](https://www.elastic.co/guide/en/app-search/current/relevance-tuning-guide.html#relevance-tuning-guide-weights-and-boosts-boost-concepts) before getting into practice!