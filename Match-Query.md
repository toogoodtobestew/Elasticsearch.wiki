Match Query

Returns documents that match a provided text, number, date or boolean value. The provided text is analyzed before matching.

The match query is the standard query for performing a full-text search, including options for fuzzy matching.

Example Request

Top-level parameters for `match`

`<field>`

Parameters for `<field>`

`query`
(Required) Text, number, boolean value or date you wish to find in the provided <field>.

The `match` query [analyzes](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis.html) any provided text before performing a search. This means the match query can search [text](https://www.elastic.co/guide/en/elasticsearch/reference/current/text.html) fields for analyzed tokens rather than an exact term.

**How the match query works**

The `match` query is of type` boolean`. It means that the text provided is analyzed and the analysis process constructs a boolean query from the provided text. The `operator` parameter can be set to `or` or `and` to control the boolean clauses (defaults to `or`). The minimum number of optional `should` clauses to match can be set using the [minimum_should_match](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-minimum-should-match.html) parameter.

Here is an example with the operator parameter:

SCREENSHOT HERE

`analyzer`
(Optional, string) [Analyzer](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis.html) used to convert the text in the query value into tokens. Defaults to the [index-time analyzer](https://www.elastic.co/guide/en/elasticsearch/reference/current/specify-analyzer.html#specify-index-time-analyzer) mapped for the <field>. If no analyzer is mapped, the index’s default analyzer is used.

`auto_generate_synonyms_phrase_query`
(Optional, Boolean) If true, [match phrase](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query-phrase.html) queries are automatically created for multi-term synonyms. Defaults to true.

See [Use synonyms with match query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html#query-dsl-match-query-synonyms) for an example.

`boost`
(Optional, float) Floating point number used to decrease or increase the [relevance scores](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-filter-context.html#relevance-scores) of the query. Defaults to 1.0.

Boost values are relative to the default value of 1.0. A boost value between 0 and 1.0 decreases the relevance score. A value greater than 1.0 increases the relevance score.

`fuzziness`
(Optional, string) Maximum edit distance allowed for matching. See [Fuzziness](https://www.elastic.co/guide/en/elasticsearch/reference/current/common-options.html#fuzziness) for valid values and more information. See [Fuzziness in the match query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html#query-dsl-match-query-fuzziness) for an example.

**Fuzziness in the match query**
INSERT SCREENSHOT HERE

`max_expansions`
(Optional, integer) Maximum number of terms to which the query will expand. Defaults to 50.

`prefix_length`
(Optional, integer) Number of beginning characters left unchanged for fuzzy matching. Defaults to 0.

`fuzzy_transpositions`
(Optional, Boolean) If true, edits for fuzzy matching include transpositions of two adjacent characters (ab → ba). Defaults to true.

`fuzzy_rewrite`
(Optional, string) Method used to rewrite the query. See the [rewrite parameter](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-multi-term-rewrite.html) for valid values and more information.

If the fuzziness parameter is not 0, the match query uses a fuzzy_rewrite method of top_terms_blended_freqs_${max_expansions} by default.

`lenient`
(Optional, Boolean) If true, format-based errors, such as providing a text query value for a [numeric](https://www.elastic.co/guide/en/elasticsearch/reference/current/number.html) field, are ignored. Defaults to false.

`operator`
(Optional, string) Boolean logic used to interpret text in the query value. Valid values are:

- `OR`(Default)
For example, a query value of capital of Hungary is interpreted as capital
OR of OR Hungary.

- `AND`
For example, a query value of capital of Hungary is interpreted as capital
AND of AND Hungary.

`minimum_should_match`
(Optional, string) Minimum number of clauses that must match for a document to be returned. See the [minimum_should_match parameter](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-minimum-should-match.html) for valid values and more information.

`zero_terms_query`
(Optional, string) Indicates whether no documents are returned if the analyzer removes all tokens, such as when using a stop filter. Valid values are:

- `none` (Default)
No documents are returned if the analyzer removes all tokens.
- `all`
Returns all documents, similar to a [match_all](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-all-query.html) query.
- See [Zero terms query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html#query-dsl-match-query-zero) for an example.

If the analyzer used removes all tokens in a query like a stop filter does, the default behavior is to match no documents at all. In order to change that the zero_terms_query option can be used, which accepts none (default) and all which corresponds to a match_all query.

SCREENSHOT HERE

**Notes**

**Short Request Example**

You can simplify the match query syntax by combining the `<field>` and `query` parameters. For example:

