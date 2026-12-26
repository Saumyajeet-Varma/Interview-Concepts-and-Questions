# Elasticsearch

Elasticsearch is a distributed, open-source search and analytics engine built on top of Apache Lucene.

It stores data in a document-oriented format and allows us to perform fast, full-text searches, filtering, aggregations and analytics across large datasets.

Unlike traditional databases that primarily focus on structured data retrieval, Elasticsearch is optimized for searching text based on relevance, meaning, and matching patterns.

Key characteristics
- Distributed architecture
- Full-text search
- Near real-time search
- Horizontal scalability
- Document-oriented storage
- Relevance-based ranking
- Aggregations and analytics
- REST API-based interaction

Elasticsearch consists of:

| Component | Description                                            |
|-----------|--------------------------------------------------------|
| Cluster   | Collection of Elasticsearch nodes working together     |
| Node      | Individual Elasticsearch server                        |
| Index     | Logical collection of documents                        |
| Document  | Individual JSON record                                 |
| Shard     | Partition of an index                                   |
| Replica   | Copy of a shard for availability and read scaling      |
| Mapping   | Schema describing document fields and their data types |
| Analyzer  | Processing pipeline for text indexing and search       |

# Why use Elasticsearch ?

Imagine an e-commerce application with 10 million products.

Users want to search for:
- Samsung mobile
- Samsng mobile (typo)
- Affordable Android phones
- Mobile phones under ₹50,000
- Samsung phones with 256 GB storage

A traditional database can handle exact matches, structured filters and many text queries, but building sophisticated relevance-based search, typo tolerance and language-aware matching can be difficult.

Elasticsearch provides these capabilities through its indexing and search infrastructure.

### Fast text search

Search large amounts of text efficiently using an inverted index.

### Relevance-based ranking

Results are ordered according to how well they match the query, rather than simply whether a value equals a condition.

### Typo tolerance

Can find relevant results even when the user misspells a word.

### Flexible schema

JSON documents and dynamic mappings allow evolving data structures.

### Distributed search

Large indexes can be split into shards and distributed across nodes.

### Analytics

Provides aggregations such as counts, averages, histograms and grouping.

### Near real-time availability

Newly indexed documents generally become searchable after a refresh, commonly within about one second under typical settings.

# Traditional Database Search vs Elasticsearch

## Traditional database search

Traditional database search usually relies on structured queries, exact matching, filtering and relational operations.

Example using SQL:
```sql
SELECT *
FROM products
WHERE name LIKE '%Samsung%'
ORDER BY price ASC;
```

This query retrieves products whose names contain Samsung and sorts them by price.

However, SQL `LIKE` does not automatically provide advanced relevance ranking, typo tolerance or linguistic matching.

Databases can support full-text search and sophisticated indexing too, so these capabilities are not exclusive to Elasticsearch.

## Elasticsearch search

Elasticsearch can return documents based on their text relevance and rank the best matches higher.

Example:
```json
GET products/_search
{
  "query": {
    "match": {
      "name": "Samsung mobile"
    }
  }
}
```

## Comparison

| Feature                | Traditional SQL Search                                  | Elasticsearch                                         |
|------------------------|----------------------------------------------------------|-------------------------------------------------------|
| Exact Matching         | Excellent                                                | Supported                                             |
| Structured Filtering   | Excellent                                                | Supported                                             |
| Joins and Transactions | Strong                                                   | Not designed as a relational replacement              |
| Full-Text Search       | Depends on database capabilities                         | Core capability                                       |
| Relevance Ranking      | Usually requires additional logic or full-text features  | Built-in scoring                                      |
| Typo Tolerance        | Requires additional implementation or extensions         | Supported through fuzzy queries                       |
| Linguistic Analysis    | Database-dependent                                       | Rich analyzer ecosystem                               |
| Search Suggestions     | Requires additional implementation                      | Supported through search patterns                     |
| Aggregations           | Excellent                                                | Excellent for search-oriented analytics               |
| ACID Transactions      | Native in relational databases                          | Not equivalent to relational transactional guarantees |
| Search at Scale        | Depends on database and workload                         | Designed for distributed search                       |

**Important**: Elasticsearch is usually not a replacement for a replacement for your primary database.

A common architecture is:
- MySQL or PostgreSQL: source of truth
- Elasticsearch: search and retrieval layer
- Kafka or another messaging system: synchronization pipeline

The database stores authoritative business data, while Elasticsearch maintains a search-optimized representation of that data.

# Apache Lucene

Apache Lucene is a high-performance information retrieval library written in Java.

It provides the core building blocks for:
- Full-text indexing
- Inverted indexes
- Text analysis
- Query processing
- Relevance scoring
- Search result ranking

Elasticsearch uses Lucene internally to index and search data.

Relationship:
```
Application
    |
    v
Elasticsearch REST API
    |
    v
Elasticsearch cluster
    |
    v
Apache Lucene
    |
    v
Inverted index + search algorithms
```

## Elasticsearch vs Lucene

| Elasticsearch             | Apache Lucene                            |
|---------------------------|------------------------------------------|
| Distributed search engine  | Search library                           |
| REST API                  | Java API                                 |
| Cluster management        | No built-in cluster management           |
| Sharding and replication  | Index-level search primitives            |
| Distributed aggregations  | Core indexing and retrieval capabilities |
| Built on Lucene           | Powers Elasticsearch search              |

# How Elasticsearch Stores and Searches Data

## Inverted Index

An inverted index is a data structure that maps each term to the documents containing that term.

Traditional approach:
```
Document 1: Java Redis Kafka
Document 2: Java Spring Boot
Document 3: Redis Elasticsearch
```

Inverted index:
```
Java          -> Document 1, Document 2
Redis         -> Document 1, Document 3
Kafka         -> Document 1
Spring        -> Document 2
Boot          -> Document 2
Elasticsearch -> Document 3
```

When a user searches for Redis, Elasticsearch looks up Redis in the inverted index and finds matching documents without scanning every document's full text.

How indexing works
1. Receive a JSON document.
2. Apply the field mapping.
3. Analyze text fields.
4. Convert text into tokens.
5. Build inverted index structures.
6. Store document data and indexing metadata.
7. Make the indexed data searchable after refresh.

## Forward Index

A forward index stores the terms associated with each document.

```
Document 1 -> Java, Redis, Kafka
Document 2 -> Java, Spring, Boot
Document 3 -> Redis, Elasticsearch
```

A forward index answers: *"What terms are present in this document ?"* </br>
An inverted index answers: *"Which documents contain this term ?"*

> Search engines primarily use inverted indexes for efficient term-based retrieval.

# Elasticsearch Indexes: Creating and Managing Them

An Elasticsearch index is a logical collection of documents that share a search configuration and mapping.

Example:
```
products
    |
    |-- Document 1
    |-- Document 2
    |-- Document 3
```

A relational dtabase analogy:

| SQL         | Elasticsearch                                         |
|-------------|-------------------------------------------------------|
| Database    | Cluster or collection of indexes, depending on design |
| Table       | Index                                                  |
| Row         | Document                                               |
| Column      | Field                                                  |
| Primary Key | Document `_id`                                         |
| Index       | Inverted index and other search structures             |

This analogy is useful but not exact because Elasticsearch has a different storage and query model.

## Create an index

```json
PUT products
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1
  },
  "mappings": {
    "properties": {
      "product_id": {
        "type": "keyword"
      },
      "name": {
        "type": "text"
      },
      "description": {
        "type": "text"
      },
      "brand": {
        "type": "keyword"
      },
      "price": {
        "type": "float"
      }
    }
  }
}
```

### Explanation
- number_of_shards: partitions the index into primary shards.
- number_of_replicas: number of replica copies per primary shard.
- text: analyzed field used for full-text search.
- keyword: exact-value field suitable for filters, sorting and aggregations.

## Insert a document

```json
POST products/_doc/101
{
  "product_id": "101",
  "name": "Samsung Galaxy S24",
  "description": "Premium Android smartphone",
  "brand": "Samsung",
  "price": 75000
}
```

## Retrieve a document

```json
GET products/_doc/101
```

## Update a document

```json
POST products/_update/101
{
  "doc": {
    "price": 70000
  }
}
```

## Delete a document

```json
DELETE products/_doc/101
```

## Bulk indexing

Bulk indexing is useful when inserting thousands or millions of records

```json
POST _bulk
{"index":{"_index":"products","_id":"101"}}
{"name":"Samsung Galaxy S24","price":75000}
{"index":{"_index":"products","_id":"102"}}
{"name":"Apple iPhone 16","price":80000}
```

Instead of making one HTTP request per document, bulk API groups multiple operations into one request.

**Best practice**: Use bulk indexing for large ingestion workloads and tune batch sizes based on throughput, latency and memory.

# Analyzers

An analyzer is a text-processing pipeline that converts raw text into tokens for indexing and searching.

Example input:
```
Input:
"The Quick Brown Foxes are Running!"
```

Example output (possible):
```
quick
brown
fox
run
```

An analyzer commonly consists of:
1. Character filters
2. Tokenizer
3. Token filters

## Character filters

Character filters preprocess raw text before tokenization.

Example:
```
Input:
I love <b>Java</b>

After HTML stripping:
I love Java
```

## Tokenizer

A tokenizer divides text into individual tokens.

Example:
```
Input:
Java Spring Boot

Tokens:
Java
Spring
Boot
```

## Token filters

Token filters modify tokens after tokenization.

| Filter        | Purpose                         |
|---------------|---------------------------------|
| Lowercase     | Convert text to lowercase       |
| Stop Words    | Remove common words             |
| Stemmer       | Reduce words to their root form |
| Synonym       | Expand equivalent words         |
| ASCII Folding | Normalize accented characters   |

Example:
```
Input:
Running Quickly

Lowercase:
running quickly

Stemmer:
run quick
```

## Standard analyzer

The standard analyzer is a commonly used default analyzer.

It generally:
- Splits text at word boundaries.
- Applies lowercase normalization.

Example:
```
Input:
"Java AND Spring Boot"

Output:
java
and
spring
boot
```

Stop words are not automatically removed by the standard analyzer.

## Custom analyzer

```json
PUT products
{
  "settings": {
    "analysis": {
      "analyzer": {
        "custom_product_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": [
            "lowercase",
            "asciifolding",
            "stop"
          ]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "name": {
        "type": "text",
        "analyzer": "custom_product_analyzer"
      }
    }
  }
}
```

## Index-time vs search-time analyzer

| Index-Time Analyzer                       | Search-Time Analyzer                     |
|-------------------------------------------|------------------------------------------|
| Processes text when documents are indexed | Processes user queries                   |
| Builds tokens in the index                | Converts query into tokens               |
| Changes may require reindexing            | Can often be changed without reindexing  |
| Determines searchable token representation | Must be compatible with indexed tokens  |

Example:
```
Indexed document:
"Running Shoes"

Indexed tokens:
run
shoe

User query:
"Running Shoe"

Search tokens:
run
shoe
```

The query matches because the analyzer normalizes both sides consistently.

**Important**: Changing an index-time analyzer usually requires rebuilding the index to apply the new analysis to existing documents.

# Relevance Scoring: BM25

## Relevance

Relevance is the degree to which a document matches the user's search intent.

Suppose a user searches: `Java distributed systems`

Elasticsearch finds:

| Document | Content                           |
|----------|-----------------------------------|
| A        | Java distributed systems tutorial |
| B        | Distributed systems in Python     |
| C        | Java programming basics           |

Document A should generally rank above B and C because it matches both terms.

Elasticsearch calculates a relevance score called `_score`.

Higher scores generally indicate stronger relevance for the current query.

## BM25

BM25 stands for **Best Matching 25**

It is a probabilistic information retrieval ranking function used by Elasticsearch through Apache Lucene.

It determines document relevance using factors such as:
- Term frequency
- Inverse document frequency
- Document length
- Query terms

BM25 improves upon basic TF-IDF by introducing term-frequency saturation and document-length normalization.

## Term Frequency (TF)

Term frequency measures how often a search term appears in a document or field.

Search query: `Java`

Documents:
```
Document A:
Java Java Java Spring

Document B:
Java Spring

Document C:
Spring Boot
```

| Document | TF of Java |
|----------|------------|
| A        | 3          |
| B        | 1          |
| C        | 0          |

Document A may get a higher relevance score because Java appears more frequently.

However, BM25 does not increase the score linearly forever.

### Why term frequency saturation ?

Consider:
```
Document A: Java appears 1 time
Document B: Java appears 5 times
Document C: Java appears 100 times
```

100 occurrences do not necessarily make Document C 100 times more relevant than Document A.

BM25 limits the additional benefit of repeated terms.

This is called term frequency saturation.

## Document Frequency (DF)

Document frequency measures the number of documents in a collection containing a particular term.

Example:
```
Total documents: 1000

Java:
Appears in 700 documents

Kubernetes:
Appears in 100 documents

Elasticsearch:
Appears in 20 documents
```

| Term          | DF  | Interpretation |
|---------------|-----|----------------|
| Java          | 700 | Common         |
| Kubernetes    | 100 | Less Common    |
| Elasticsearch | 20  | Rare           |

A rare term can be more informative than a common term.

For example, a document containing Elasticsearch may be more specifically relevant to an Elasticsearch query than a document containing only Java.

## Inverse Document Frequency (IDF)

IDF measures how informative a term is based on its rarity across the document collection.

Conceptually:

$$
IDF(t) \propto \log\left(\frac{N}{DF(t)}\right)
$$

Where:

- \(N\) = number of documents
- \(DF(t)\) = number of documents containing the term

Higher document frequency generally means lower inverse document frequency.

BM25 uses a smoothed IDF formula:

$$
IDF(t)=\log\left(1+\frac{N-DF(t)+0.5}{DF(t)+0.5}\right)
$$

## Document Length

Document length is the number of indexed terms in a field.

Example:
```
Document A:
Java Redis Kafka

Document B:
Java Redis Kafka Python Go Rust C++ Kubernetes
```

If both contain Java, the shorter document may be considered more focused on Java.

Without length normalization, longer documents could receive unfairly high scores simply because they contain more words.

BM25 accounts for field length relative to the average field length.

## BM25 formula

A simplified BM25 formula for a query term is:

$$
\operatorname{Score}(t,d)=
IDF(t)\cdot
\frac{TF(t,d)(k_1+1)}
{TF(t,d)+k_1\left(1-b+b\frac{|d|}{avgdl}\right)}
$$

Where:

| Variable    | Meaning                                |
|-------------|----------------------------------------|
| TF          | Term frequency in the document         |
| IDF         | Inverse document frequency             |
| \(k_1\)     | Controls TF saturation                 |
| \(b\)       | Controls document length normalization |
| \(|d|\)     | Document length                        |
| \(avgdl\)   | Average document length                |

For a query containing multiple terms, their contributions are generally combined.

### BM25 parameters

| Parameter           | Default | Meaning                                                      |
|---------------------|---------|--------------------------------------------------------------|
| `k1`                | 1.2     | Controls how much repeated occurrences add to score           |
| `b`                 | 0.75    | Controls length normalization                                 |
| `discount_overlaps` | true    | Whether overlapping tokens are ignored in field length norms |

**Understanding k1**
- Lower k1: term frequency saturates sooner.
- Higher k1: repeated occurrences continue contributing more.

**Understanding b**
- b = 0: no document length normalization.
- b = 1: full document length normalization.
- b = 0.75: default partial normalization.

**Interview point**: BM25 is not semantic search. It primarily matches analyzed terms and ranks them based on statistical relevance.

# Field Boosting

Field boosting increases the importance of a particular field during relevance scoring.

Imagine an e-commerce product document:
```json
{
  "name": "Samsung Galaxy S24",
  "description": "A powerful smartphone for everyday use",
  "brand": "Samsung",
  "category": "Mobile"
}
```

A user searches:
```
Samsung Galaxy
```

We usually want a product whose name matches the query to rank higher than a product whose description merely mentions Samsung Galaxy.

We can achieve this using field boosting.

## Boost syntax

```json
GET products/_search
{
  "query": {
    "multi_match": {
      "query": "Samsung Galaxy",
      "fields": [
        "name^5",
        "brand^3",
        "description"
      ]
    }
  }
}
```

### Explanation

| Field       | Boost | Priority |
|-------------|-------|----------|
| name        | 5     | Highest  |
| brand       | 3     | High     |
| description | 1     | Normal   |

`^5` means the field's contribution is boosted by a factor of five relative to its unboosted score.

Boosting is a scoring preference, not a guarantee that every name match will outrank every description match.

### Practical use cases

- Product name should rank higher than product description.
- Job title should rank higher than job description.
- Article title should rank higher than article body.
- Exact brand matches should rank higher than general mentions.
- Frequently purchased or popular items can receive additional business-ranking signals.

**Best practice**: Use relevance boosting to express search intent, then evaluate the results using real queries and relevance judgments.

# Elasticsearch Use Cases

## E-commerce product search
- Product name search
- Typo tolerance
- Brand filters
- Category filters
- Price range filters
- Relevance ranking
- Product recommendations and autocomplete

## Log analytics
- Search errors
- Analyze service failures
- Filter logs by time
- Identify recurring issues
- Monitor production behavior

## Application search
- Search articles
- Search documentation
- Search support tickets
- Search employee directories
- Search job postings

## Analytics
- Count products by category
- Average order value by region
- Error counts by service
- Search trends
- Popular product categories

## Geospatial search
- Find restaurants within 5 km.
- Find delivery partners near a customer.
- Find stores within a geographical boundary.
- Rank nearby places by distance.

## Semantic and hybrid search

Modern Elasticsearch also supports vector-based retrieval and semantic search.

Example:
```
Query:
"Phone with excellent photography"

Potential matches:
Phones with camera-related descriptions,
even if the exact query words do not appear.
```

Semantic search uses representations of meaning, such as vector embeddings.

Hybrid search combines lexical search and semantic search.

| Search Type     | Main Capability                         |
|-----------------|-----------------------------------------|
| Keyword Search  | Matches analyzed terms                  |
| BM25            | Ranks lexical matches                   |
| Fuzzy Search    | Handles character-level spelling errors |
| Semantic Search | Finds conceptually similar content      |
| Hybrid Search   | Combines lexical and semantic retrieval |

# Typo Tolerance

Typo tolerance allows a search engine to find relevant results even when a user enters a misspelled word.

Example:
```
Actual product:
Samsung Galaxy

User query:
Samsng Galxy
```

A typo-tolerant search can still retrieve the correct product.

## Edit distance

Elasticsearch fuzzy matching uses Levenshtein edit distance.

It measures the minimum number of character-level operations required to transform one string into another.

Operations:
- Insertion
- Deletion
- Substitution
- Transposition of adjacent characters, when enabled

## Fuzzy query

```json
GET products/_search
{
  "query": {
    "match": {
      "name": {
        "query": "Samsng Galxy",
        "fuzziness": "AUTO"
      }
    }
  }
}
```

`AUTO` chooses an edit-distance threshold based on term length.

Elasticsearch fuzzy matching generates possible term variations within the allowed edit distance and matches those variations against indexed terms.

## Fuzzy search limitations

- More expansions can increase query cost.
- Short words can produce too many unintended matches.
- Fuzzy matching may reduce precision.
- It does not understand semantic meaning.
- It is not applied in every analysis scenario, such as synonym queries that produce multiple tokens at the same position.

## Best practices

- Use fuzzy search when exact matching returns few results.
- Apply it to important text fields rather than every field.
- Use a prefix length to limit variations at the start of terms.
- Limit maximum expansions.
- Combine fuzzy search with normal relevance scoring.
- Avoid making every query fuzzy by default.

# Advance Search Patterns

## Match Query

Used for full-text search.

```json
GET products/_search
{
  "query": {
    "match": {
      "name": "Samsung mobile"
    }
  }
}
```

The query text is analyzed before matching.

## Match Phrase

Finds documents containing a phrase with the specified token order and positions.

```json
GET products/_search
{
  "query": {
    "match_phrase": {
      "name": "Samsung Galaxy"
    }
  }
}
```

Useful for:
- Product names
- Article titles
- Exact phrase searches

## Multi-match Query

Search across multiple fields.

```json
GET products/_search
{
  "query": {
    "multi_match": {
      "query": "Samsung Galaxy",
      "fields": [
        "name^5",
        "brand^3",
        "description"
      ]
    }
  }
}
```

## Boolean Query

Combines multiple search conditions.

```json
GET products/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "name": "Samsung"
          }
        }
      ],
      "filter": [
        {
          "range": {
            "price": {
              "lte": 80000
            }
          }
        }
      ],
      "must_not": [
        {
          "term": {
            "category": "Accessories"
          }
        }
      ],
      "should": [
        {
          "match": {
            "description": "premium"
          }
        }
      ]
    }
  }
}
```

### Boolean clauses

| Clause    | Meaning                                                          |
|-----------|------------------------------------------------------------------|
| `must`    | Must match and contributes to scoring                             |
| `filter`  | Must match but does not contribute to relevance score             |
| `must_not`| Must not match                                                    |
| `should`  | Optional match or scoring preference, depending on query context   |

**Important**: should clauses are not always optional. If a Boolean query contains must or filter clauses, should clauses are generally optional unless minimum_should_match requires them.

## Exact Match

Use `term` for exact values in fields such as keyword, IDs and structured values.

```json
GET products/_search
{
  "query": {
    "term": {
      "brand": "Samsung"
    }
  }
}
```

Don't normally use a `term` query against analyzed text fields to search ordinary text.

## Range Query

```json
GET products/_search
{
  "query": {
    "range": {
      "price": {
        "gte": 30000,
        "lte": 80000
      }
    }
  }
}
```

Use cases:
- Price range
- Date range
- Age range
- Numeric thresholds

## Autocomplete

Autocomplete returns suggestions while the user is typing.

Example:
```
User types:
Sam

Suggestions:
Samsung Galaxy
Samsung Galaxy Ultra
Samsung Galaxy Tab
```

Common approaches:
- Prefix queries
- Edge n-gram analyzer
- Completion suggester

### Edge n-gram example

```
Samsung

Tokens:
S
Sa
Sam
Sams
Samsu
Samsung
```

These prefixes can be indexed for quick suggestion matching.

Trade-off: N-gram indexing increases index size and may create many tokens. Design the minimum and maximum gram lengths according to your search requirements.

## Synonym Search

Synonym filters can map equivalent terms.

Example:
```
Query:
Mobile

Potential matching terms:
Phone
Smartphone
Cellphone
```

Use cases:
- Product terminology
- Domain-specific language
- User-friendly search
- Abbreviations

Synonyms must be managed carefully because broad mappings can reduce relevance and precision.

## Aggregations

Aggregations provide analytics over matching documents.

Example:
```json
GET products/_search
{
  "size": 0,
  "aggs": {
    "products_by_brand": {
      "terms": {
        "field": "brand"
      }
    },
    "average_price": {
      "avg": {
        "field": "price"
      }
    }
  }
}
```

Output can include:
- Number of products per brand
- Average price
- Minimum and maximum price
- Category counts

## Sorting

```json
GET products/_search
{
  "query": {
    "match": {
      "name": "Samsung"
    }
  },
  "sort": [
    {
      "_score": "desc"
    },
    {
      "price": "asc"
    }
  ]
}
```

This ranks by relevance first and then price.

# Pagination

Pagination divides search results into smaller pages.

Example:
```
Total results: 1000

Page 1 -> Results 1-20
Page 2 -> Results 21-40
Page 3 -> Results 41-60
```

Elasticsearch supports multiple pagination strategies.

## From and size

```json
GET products/_search
{
  "from": 0,
  "size": 20,
  "query": {
    "match": {
      "name": "Samsung"
    }
  }
}
```

Parameters:
- `from`: number of results to skip
- `size`: number of results to return

### Problem with deep pagination

Suppose the user requests page 500.
```
Page size = 20

from = 9990
size = 20
```

Each shard needs to collect and sort the requested hits and the preceding hits before the coordinating node can produce the page.

This can cause:
- Higher memory usage
- More CPU consumption
- Increased latency
- Reduced cluster stability

Elasticsearch defaults to a maximum from + size result window of 10,000.

## Search after

`search_after` is designed for deep pagination.

Instead of skipping thousands of results, the client provides the sort values of the last result from the previous page.

Example:
```json
GET products/_search
{
  "size": 20,
  "query": {
    "match": {
      "name": "Samsung"
    }
  },
  "sort": [
    {
      "_score": "desc"
    },
    {
      "product_id": "asc"
    }
  ]
}
```

The last result might have sort values:
```json
"sort": [12.5, "101"]
```

Next request:
```json
GET products/_search
{
  "size": 20,
  "query": {
    "match": {
      "name": "Samsung"
    }
  },
  "sort": [
    {
      "_score": "desc"
    },
    {
      "product_id": "asc"
    }
  ],
  "search_after": [12.5, "101"]
}
```

Repeat this using the last result's sort values from each page.

Important
- Keep the query and sort definitions consistent.
- Use a stable, unique tie-breaker.
- For a consistent view of changing data across multiple pages, use a Point in Time (PIT) with search_after.

## Scroll API

Scroll maintains a search context and can retrieve large result sets in batches.

It is commonly used for bulk processing and data exports.

For interactive pagination, search_after with PIT is generally preferred.

## Pagination comparison

| Method             | Best Use                             |
| ------------------ | ------------------------------------ |
| From + Size        | Shallow UI pagination                |
| Search After       | Deep pagination                      |
| Search After + PIT | Consistent deep pagination            |
| Scroll             | Bulk retrieval and export workflows  |

# Kibana

Kibana is a web-based interface for exploring, visualizing and managing data stored in Elasticsearch.

It is part of the **Elastic Stack**.

| Component       | Purpose                                             |
| --------------- | --------------------------------------------------- |
| Elasticsearch   | Stores, indexes, and searches data                  |
| Kibana          | Visualizes, explores, and manages Elasticsearch data |
| Logstash        | Collects, transforms, and forwards data            |
| Beats           | Lightweight agents that collect and ship data       |

## Features of Kibana

### Discover

Search and explore individual documents and logs.

### Dashboard

Display multiple visualizations in one place.

### Visualizations

Create charts, tables, graphs and metrics.

### Dev Tools

Execute Elasticsearch APIs directly.

```json
GET products/_search
{
  "query": {
    "match": {
      "name": "Samsung"
    }
  }
}
```

### Index Management

Inspect indexes, mappings, settings and lifecycle policies.

### Observability

Monitor logs, metrics, application performance and infrastructure.

## Practical example

Suppose a production application generates 10 million logs daily.

Using Elasticsearch and Kibana, you can:
- Search all payment failures.
- Filter logs by service.
- Identify error trends.
- Visualize request volume.
- Create alerts for error spikes.
- Investigate production incidents.

# Elasticsearch Best Practices

## Mapping best practices

- Define explicit mappings for important fields.
- Use `text` for full-text search.
- Use `keyword` for exact matching and aggregations.
- Use appropriate numeric and date types.
- Avoid uncontrolled dynamic mapping.
- Avoid creating unnecessary fields.

## Query best practices

- Use `filter` for exact constraints.
- Use `must` and `should` when relevance scoring is required.
- Avoid unnecessarily complex queries.
- Limit fuzzy matching.
- Boost important fields thoughtfully.
- Use pagination strategies suitable for the required depth.
- Avoid wildcard queries beginning with `*` on large datasets unless there is a clear performance justification.

## Indexing best practices

- Use Bulk API for large ingestion workloads.
- Choose shard sizes and shard counts based on workload and data volume.
- Avoid creating too many small indexes and shards.
- Use stable document IDs when synchronizing with a primary database.
- Avoid frequent unnecessary refreshes.
- Monitor indexing latency and refresh performance.
- Use index templates for consistent mappings and settings.

## Data consistency best practices

Elasticsearch is often used as a search projection of a primary database.

```
User updates product price
          |
          v
MySQL updates product
          |
          v
Event published to Kafka
          |
          v
Consumer processes event
          |
          v
Elasticsearch updated
          |
          v
Product becomes searchable
```

### Why asynchronous indexing

- Reduces search-system coupling to database transactions.
- Handles large indexing workloads.
- Supports retries.
- Helps absorb traffic spikes.
- Allows the search index to be rebuilt.

### Important challenges

- Event delivery can fail.
- Events can arrive out of order.
- Elasticsearch may temporarily contain stale data.
- Duplicate events may occur.

### Solution include

- Retry mechanisms
- Idempotent consumers
- Version checks
- Dead-letter queues
- Reconciliation jobs
- Transactional outbox pattern

## Operational best practices

- Monitor cluster health.
- Maintain appropriate replica counts.
- Track disk usage and memory.
- Monitor query latency.
- Avoid uncontrolled field growth.
- Use snapshots and backups.
- Use index lifecycle management.
- Test mappings and query changes before production rollout.
- Protect Elasticsearch APIs using authentication and authorization.
- Avoid exposing clusters directly to the public internet.
