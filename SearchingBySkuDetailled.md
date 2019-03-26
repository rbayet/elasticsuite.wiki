# Searching By SKU (Detailled)

The page [Searching by SKU](SearchingBySkuBasics) in the **User's Guide** section presents what you can expect when searching a product by its SKU with Elasticsuite, in terms of results and limitations.

This page details the technical aspects behind the scenes in case you plan to tweak Elasticsuite behavior to better suit your SKU searching needs.

**Warning** : this is not a recommended read if you are not yet a bit familiar with how ElasticSearch [analysis works](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis.html) and particularly how to build [custom analyzers](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-custom-analyzer.html) using [tokenizers](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-tokenizers.html) and [token filters](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-tokenfilters.html), and how [this is done in Elasticsuite]().

The behaviors described in the [Searching by SKU](SearchingBySkuBasics) wiki page rely at 99% on the mapping of the following product index fields
- `sku` (the ElasticSearch field corresponding to the `sku` attribute)
- `search` (which collects text data of all indexed product attribute and is the default target search field when performing an exact search)
- `spelling` (which collects text data of all indexed attribute with spellcheck enabled and is the default target search field when performing a fuzzy search)

It is not possible to cover all usages and situations in the context of a single chapter of documentation, so we would recommend reading this page with a browser tab opened on a [Cerebro instance](https://github.com/lmenezes/cerebro) connected to your ElasticSearch instance with your own data, to test the behavior of the different analyzers against your own SKU data and search queries in the **analysis** screen of Cerebo which provides the *analyze by field type* and *analyze by analyzer* utilities.

You can also of course directly use the [analyze API of ElasticSearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-analyze.html).

## Table of contents

* [Mappings](#mappings)
    * [The `sku` field mapping](#the-sku-field-mapping)
        * [The `standard` tokenizer](#the-standard-tokenizer)
        * [The `reference_word_delimiter` token filter](#the-reference_word_delimiter-token-filter)
        * [The `reference_shingle` token filter](#the-reference_shingle-token-filter)
    * [The `search` field mapping](#the-search-field-mapping)
        * [The `word_delimiter` token filter](#the-word-delimiter-token-filter)
        * [The `standard` token filter](#the-standard-token-filter)
    * [The `spelling` field mapping](#the-spelling-field-mapping)
        * [The `whitespace` analyzer](#the-whitespace-analyzer)
    * [Conclusion](#mappings-conclusion)
* [Querying](#querying)
    * [TermVectors pre-analysis](#termvectors-pre-analysis)
    * [Exact match](#exact-match)
    * [Fuzzy match](#fuzzy-match)
    * [Conclusion](#conclusion)


# Mappings

## The `sku` field mapping

This is the current definition of the `sku` field in the `elasticsuite_indices.xml` file :
```xml
    <field name="sku" type="text">
        <isSearchable>1</isSearchable>
        <isUsedForSortBy>1</isUsedForSortBy>
        <isUsedInSpellcheck>1</isUsedInSpellcheck>
        <defaultSearchAnalyzer>reference</defaultSearchAnalyzer>
    </field>
```

The resulting ElasticSearch mapping of the `sku` field is the following
```json
"sku": {
    "copy_to": [
        "search",
        "spelling"
    ],
    "analyzer": "reference",
    "type": "text",
    "fields": {
        "shingle": {
            "analyzer": "shingle",
            "type": "text"
        },
        "sortable": {
            "fielddata": true,
            "analyzer": "sortable",
            "type": "text"
        },
        "whitespace": {
            "analyzer": "whitespace",
            "type": "text"
        }
    }
},
```

The `copy_to` instruction insures that any data indexed into the `sku` field is also copied into general fields `search` and `spelling`.

The base `sku` field analyzer named `reference` is declared in the XML configuration file `elasticsuite_analysis.xml`
```xml
    <analyzer name="reference" tokenizer="standard" language="default">
        <filters>
            <filter ref="ascii_folding" />
            <filter ref="trim" />
            <filter ref="reference_word_delimiter" />
            <filter ref="lowercase" />
            <filter ref="elision" />
            <filter ref="reference_shingle" />
        </filters>
        <char_filters>
            <char_filter ref="html_strip" />
        </char_filters>
    </analyzer>
```

The three important settings of this analyzer are its `standard` **tokenizer** and the two **tokens filter** `reference_word_delimiter` and `reference_shingle`.

### The `standard` tokenizer

The `standard` tokenizer splits a search query string or a string to index into a stream of *tokens* (ie distinct words) by detecting any non-alphanumerical character.

So for instance, the sku **24-MB-03** is split into three tokens : **24**, **MB** and **03**, at respective position 0, 1 and 2 in the tokens stream.
On the other hand, a sku **24MB03** would not be split and would constitute a single token.

### The `reference_word_delimiter` token filter

After the tokenizer, the different token filters are applied sequentially, amongst them the `reference_word_delimiter`.
It is a [word_delimiter](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-word-delimiter-tokenfilter.html) type of token filter which is used either to split and/or regroup (*catenate*) existing tokens, according to its configuration.

Our `reference_word_delimiter` has the following configuration
```xml
    <filter name="reference_word_delimiter" type="word_delimiter" language="default">
        <generate_word_parts>true</generate_word_parts>
        <catenate_words>false</catenate_words>
        <catenate_numbers>false</catenate_numbers>
        <catenate_all>false</catenate_all>
        <split_on_case_change>true</split_on_case_change>
        <split_on_numerics>true</split_on_numerics>
        <preserve_original>false</preserve_original>
    </filter>
```
which instructs :
* to generate word parts (`generate_word_parts = true`) base on existing intra-word delimiters (all non alpha-numeric characters)
    * so a single token **Star-Wars** would be split into two tokens **Star** + **Wars**
    * note that this setting has **no effect** in the context of the `reference` analyzer because the **`standard` tokenizer has already done this job**
* **not** to catenate words (`catenate_words = false`) inside tokens
    * so a single token made of two words **Star Wars** (or **Star-wars**) would **not** be altered to hold **StarWars**
* **not** to catenate numbers (`catenate_numbers = false`) inside tokens
    * so a single token containing **24 03** (or **24-03**) would **not** be altered to hold **2403**
* **not** to catenate all (`catenate_all = false`)
    * so a single token containing **24 MB 03** (or **24-MB-03**) would **not** be altered to hold **24MB03**
* to split tokens when the case changes (`split_on_case_change = true`)
    * a single **StarWars** token would generate two tokens : **Star** + **Wars**
    * note that this setting has **no effect** in the context of the `reference` analyzer because the previous `ascii_folding` token filter would have transformed **StarWars** into **starwars**
* to split tokens on numerics inside a token (`split_on_numerics = true`)
    * a single **MB03** token would generate two tokens, **MB** + **03**
    * a single **24MB0** token would generate three tokens, **24** + **MB** + **0**
* **not** to preserve the original token (`preserve_original = false`)
    * so for instance, after having split a position 0 token **StarWars** into **Star** + **Wars** at respective position 0 and 1, **StarWars** is **not kept** in the tokens stream

As it stands, a sku of **24-MB-03** would not be impacted by this token filter because when it reaches it, it has already been separated into 3 separate tokens by the *tokenizer* and, as the `catenate_` parameters are set to `false`, those 3 tokens are **not** regrouped into a new additional single token.

On the other hand
* a sku of **24MB03**, left unchanged by the *tokenizer*, would be split into 3 separate tokens (**24**, **MB** and **03**) because `split_on_numerics` is set to `true`
* a sku of **24-MB03**, already split in 2 separate tokens by the *tokenizer* - **24** and **MB03**, would then again be split into 3 separate tokens (**24**, **MB** and **03**) because of `split_on_numerics`

### The `reference_shingle` token filter

The `reference_shingle` filter applied after `reference_word_delimiter` builds [shingles](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-shingle-tokenfilter.html), that is *n-words tokens* out of a token stream.
Basically, its role is to combine existing isolated tokens into new tokens.

It has the following XML configuration
```xml
    <filter name="reference_shingle" type="shingle" language="default">
        <min_shingle_size>2</min_shingle_size>
        <max_shingle_size>10</max_shingle_size>
        <output_unigrams>true</output_unigrams>
        <token_separator></token_separator>
    </filter>
```
which implies that :
* a shingle/new token must be made out of at minimum 2 tokens (`min_shingle_size = 2`)
* a shingle/new token cannot be made out of more than 10 tokens (`max_shingle_size = 10`)
* * this means a shingle can be made out of between 2 to 10 tokens, with the filter generating **all** the possible combinations
* the original "single word" tokens (unigrams) are to be kept in the tokens stream (`output_unigrams = true`)
* when building a shingle, the existing tokens will be glued without a separator character (`token_separator = [empty]`)

For instance, considering a token stream of **24** + **MB** + **03** after `reference_word_delimiter`, the shingles generated will be **24MB**, **MB03** and **24MB03**.
As the original unigram tokens are to be kept, the complete output would be the following, with concurrent token positioning :
* **24** + **MB** + **03**
* **24** + **MB03**
* **24MB** + **03**
* **24MB03**

The intent of this token filter is to enhance the accuracy of exact and partial sku matching.

## The `search` field mapping

Any data indexed into `sku` is copied to the `search` field which uses a slightly different custom analyzer, `standard`.

```json
"search": {
    "analyzer": "standard",
    "type": "text",
    "fields": {
        "shingle": {
            "analyzer": "shingle",
            "type": "text"
        },
        "whitespace": {
            "analyzer": "whitespace",
            "type": "text"
        }
    }
}
```

```xml
    <analyzer name="standard" tokenizer="standard" language="default">
        <filters>
            <filter ref="ascii_folding" />
            <filter ref="trim" />
            <filter ref="word_delimiter" />
            <filter ref="lowercase" />
            <filter ref="elision" />
            <filter ref="standard" />
        </filters>
        <char_filters>
            <char_filter ref="html_strip" />
        </char_filters>
    </analyzer>
```

The `standard` analyzer uses the same `standard` **tokenizer** as the `reference` analyzer, but with a different **word delimiter**, aptly named `word_delimiter`.
It also uses a token filter named `standard` which will be either a *noop* token filter or more probably a language **stemmer** according to your store configuration.

### The `word_delimiter` token filter

Its definition implies a broad spectrum generation of changes, to generate as much tokens as possible (without relying on a later stage shingle token filter).
```xml
    <filter name="word_delimiter" type="word_delimiter" language="default">
        <generate_word_parts>true</generate_word_parts>
        <catenate_words>true</catenate_words>
        <catenate_numbers>true</catenate_numbers>
        <catenate_all>true</catenate_all>
        <split_on_case_change>true</split_on_case_change>
        <split_on_numerics>true</split_on_numerics>
        <preserve_original>true</preserve_original>
    </filter>
```

Given a **24-MB03** sku, its output will be
* **24** + **MB03** (due to `preserve_original = true`)
* **24** + **MB** + **03**
* **24** + **MB03**
* **24MB03**


### The `standard` token filter

The typology of the `standard` token filter changes according to the language associated with the store (via the store **locale**) of the data being indexed.

By default, it is a ["pass through" token filter](#https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-standard-tokenfilter.html) which does nothing.

```xml
    <filter name="standard" type="standard" language="default" />
```

For any language supported by ElasticSearch, it is a [stemmer token filter](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-stemmer-tokenfilter.html) configured for that language.

For instance, for English and French, the definition are the following
```xml
    <filter name="standard" type="stemmer" language="en">
        <language>english</language>
    </filter>
    ...
    <filter name="standard" type="stemmer" language="fr">
        <language>french</language>
    </filter>
```

On a typical supported SKU format, those stemmers do not have any impact.

## The `spelling` field mapping

Any data indexed into `sku` is also copied to the `spelling` field which uses the same `standard` analyzer as `search`.

```json
"spelling": {
    "analyzer": "standard",
    "type": "text",
    "fields": {
        "phonetic": {
            "analyzer": "phonetic",
            "type": "text"
        },
        "shingle": {
            "analyzer": "shingle",
            "type": "text"
        },
        "whitespace": {
            "analyzer": "whitespace",
            "type": "text"
        }
    }
},
```

So any data indexed into the `spelling` base field will be the same as the one indexed into the `search` base field.
Both `search` and `spelling` have a subfield named `whitespace` with a dedicated analyzer of the same name, `whitespace`.

### The `whitespace` analyzer

The `whitespace` analyzer is very similar to the `standard` analyzer, the only difference being that it does not contain a stemmer component.

```xml
    <analyzer name="whitespace" tokenizer="standard" language="default">
        <filters>
            <filter ref="ascii_folding" />
            <filter ref="trim" />
            <filter ref="word_delimiter" />
            <filter ref="lowercase" />
            <filter ref="elision" />
        </filters>
        <char_filters>
            <char_filter ref="html_strip" />
        </char_filters>
    </analyzer>
```

Given a **24-MB03** sku, its output will be the same as `standard` :
* **24** + **MB03** (due to `preserve_original = true` of `word_delimiter`)
* **24** + **MB** + **03**
* **24** + **MB03**
* **24MB03**

## Conclusion

At indexing time, given an expected SKU typology, there are only minor differences between the data indexed by `sku`, `search` and `spelling` on one hand, and `sku.whitespace`, `search.whitespace` and `spelling.whitespace` on the other hand.

# Querying

When a search is made, before any actual search request sent to ElasticSearch, a pre-analysis request is made using the [termVectors API](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-termvectors.html) of ElasticSearch.

## TermVectors pre-analysis

The target of the *termVectors* request is made against the `spelling` and `spelling.whitespace` fields.
The request is initiated by `\Smile\ElasticsuiteCore\Search\Adapter\Elasticsuite\Spellchecker::getSpellingType`.

For instance, the termVectors request for a search query of "**24-MB03**" on the default store of a Luma install would be
```
curl -XPOST http://127.0.0.1:9200/magento2_default_catalog_product/product/_termvectors -d'{
  "term_statistics": true,
  "fields": [
    "spelling",
    "spelling.whitespace"
  ],
  "doc": {
    "spelling": "24-MB03"
  }
}
'
```

The term statistics obtained are used to determine how many of those terms are either
- exactly present in the index (ie present in `spelling.whitespace` which uses the `whitespace` analyzer)
- or present in the index (ie present in `spelling` which uses the `standard` analyzer)
- or present in the index but to be considered as stop words due to their (relative) high frequency in the index
- or absent

This will determine the type of the actual search request to ensure the best relevancy
- SPELLING_TYPE_EXACT
- SPELLING_TYPE_MOST_EXACT
- SPELLING_TYPE_MOST_FUZZY
- SPELLING_TYPE_FUZZY
- SPELLING_TYPE_PURE_STOPWORDS

For instance, when searching "**24-MB03**" on Luma, the 3 generated terms/tokens **24**, **mb** and **03** are considered as **exactly present**, which is the expected behavior.

```
array (
  'stop' => 0,
  'exact' => 3,
  'standard' => 0,
  'missing' => 0,
  'total' => 3,
)
```

## Exact match

## Fuzzy match

## Conclusion
