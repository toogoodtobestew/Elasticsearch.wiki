Typo is something that often happens and can reduce user's experience, fortunately, Elasticsearch can handle it easily with Fuzzy Query. Handling typos is a must if you are building an advanced autocomplete system with Elasticsearch

Additional reading --> [Create a Simple Autocomplete with Elasticsearch](https://codecurated.com/blog/create-a-simple-autocomplete-with-elasticsearch/?ref=hackernoon.com)

**What is fuzzy logic**

Fuzzy logic is a mathematics logic in which the truth of variables might be any number between 0 and 1. It is different with a Boolean logic that only has the truth values either 0 or 1. In Elasticsearch, fuzzy query means the terms in the queries do not have to be the exact math with the terms in the Inverted Index. 

**How to calculate distance using Levenshtein Distance Algorithm**

Calculaing a distance with Levenshtein Distance Algorithm is easy. You just need to compare the first and second word character by character. If the character is different, then you can add the distance between the words by one. Let's see an example, how to calculate the distance between the common typo word “Gppgle” with the correct word “Google”.

![image](https://github.com/toogoodtobestew/Elasticsearch/assets/91233939/e6d0518e-d8ee-41dd-afbe-d7cf519b491f)


After we calculate the distance between “Gppgle” and “Google” with Levenshtein Distance Algorithm, we can see that the distance is 2.

To calculate the distnace between query, Elasticsearch uses [Levenshtein Distance Algorithm.](https://en.wikipedia.org/wiki/Levenshtein_distance?ref=hackernoon.com)

**Fuzzy Query in Elasticsearch with Examples. **

https://hackernoon.com/how-to-use-fuzzy-query-matches-in-elasticsearch-dh1h3167