# Lab Book - E-Commerce Product Search

**Assignment 2 — Project Plan**

**Team Data Dragons:** Milla Aurelia Meertz, Neele Mundt, Isabell Wallerath

**Course:** DIS17 Suchmaschinentechnologie, WS 2026/27

This lab book documents our project plan, experiments and decisions. We will update it throughout the project. The approaches described below are planned experiments; no results have been measured yet.

## 1. Use case and objectives

### Use case

An online retailer has noticed that customers frequently fail to find relevant products. This may lead to customers leaving the website without buying anything.

Our task is to investigate possible reasons for poor search results, implement two improvements and evaluate their effects.

The intended users are shoppers who describe a product need in a short search query. A relevant result should match both the product type and important requirements, such as brand, colour, size or compatibility.

Product search presents several challenges:

- Customers and sellers may use different words for the same product.
- Queries and product descriptions may use different word forms, such as `shirt` and `shirts`.
- Descriptions may contain repeated advertising or references to other products.
- Important information may appear only in the title or only in the description.
- Similar products do not necessarily meet the same requirements.


The ESCI dataset distinguishes exact matches, substitutes, complements and irrelevant products. These categories describe product relevance; they are not categories of linguistic synonyms (Reddy et al., 2022).

### Objectives

Our main objective is to improve the quality of ranked search results compared with a reproducible baseline.

We will:

1. Investigate common search failures.
2. Implement two approaches that address different problems.
3. Compare their results using the same data and evaluation settings.
4. Explain improvements, limitations and unsuccessful experiments.
5. Keep the implementation compatible with the course template.

Our main evaluation measure will be **NDCG@100**. We will also use **Recall@100** and **Reciprocal Rank**.


## 2. Available resources

| Resource | Planned use |
| --- | --- |
| TREC 2024 product collection | Product IDs, titles and descriptions form the searchable collection. We will check the actual course files, record count and unique IDs. |
| Queries | Search requests used to develop and evaluate our approaches. |
| Relevance judgments — Qrels | Labels indicating how relevant a product is to a query. We will check their meaning and the evaluation rules before using them. |
| Additional product catalogue | Possible source of product information. Availability, permission, field coverage and ID matching must be verified before use. |
| ESCI Shopping Queries | Possible source of terminology examples from an approved training or development subset. Evaluation queries must remain separate. |
| Course template | Starting point for the web service, Elasticsearch connection, API responses and run-file generation. |
| Course lectures | Basis for decisions about text analysis, retrieval, query expansion and evaluation. |
| Log data | Used according to the course instructions when available. We will check what the logs contain before interpreting them. |


## 3. Initial analysis and baseline

### Investigating search failures

Before choosing settings, we will check:

- Missing titles or descriptions.
- Duplicate product IDs.
- The length of titles and descriptions.
- Repeated advertising text.
- Examples involving brands, model numbers, sizes and units.
- Queries with several requirements or negative expressions such as `without`.

After creating the baseline, we will inspect up to 30 low-performing queries from the tuning set and a small random sample from the same set.

The tuning set contains the queries we are allowed to use for developing our methods. We will not use the final evaluation queries to choose settings or create synonym rules.

| Possible problem | Example | Planned response |
| --- | --- | --- |
| Different word forms | `shirt` and `shirts` | Approach 1: light stemming |
| Different vocabulary | `sofa` and `couch` | Approach 2: controlled query expansion |
| Advertising in descriptions | A description mentions unrelated products | Approach 1: stronger title weighting |
| Sensitive product identifiers | `USB-C` or a model number | Check how the analyzer processes them |
| Missing information | No compatibility information | Record the limitation and consider metadata later |
| Complex requirements | Several conditions in one query | Inspect failures and document what our approaches cannot solve |

The selected failure examples help us understand problems. They do not show how common each problem is across all queries.

### Baseline

Our baseline will use:

- The standard analyzer.
- The `title` and `description` fields.
- BM25 as the retrieval model.
- No additional field weighting.
- No query expansion.

BM25 will remain the retrieval model in both approaches. This allows us to study the effects of text processing, field weighting and query expansion without changing several unrelated parts at once.

The simple baseline is only our comparison point. It is not one of our two proposed improvements.

The course project page reports these reference values:

| Measure | Supplied reference value |
| --- | --- |
| NDCG@100 | 0.2603 |
| Recall@100 | 0.3243 |
| Reciprocal Rank | 0.3966 |

These are not our own results. We will compare directly with them only if the collection, queries, relevance judgments and evaluation settings match.

Traditional retrieval methods have performed strongly in product search. The TREC 2023 overview reports weaker results for several general-purpose dense retrieval models (Campos et al., 2023). This supports starting with manageable lexical methods, but it does not mean that neural methods cannot be useful.

## 4. Approach 1: text analysis and field weighting

### Research question

Can improved text processing and a stronger emphasis on product titles produce more relevant search results?

### Hypotheses

- **H1:** Stemming improves matching when queries and products use different word forms.
- **H2:** Giving titles more weight reduces the influence of unrelated advertising in descriptions.

### Planned implementation

We will compare the standard analyzer with a pipeline containing:

1. **Tokenization:** splitting text into searchable terms.
2. **Lowercasing:** treating uppercase and lowercase forms equally.
3. **English stopword removal:** removing common words that often provide little information.
4. **Light English stemming:** reducing related word forms to a shared form.

We will check the produced terms before indexing the full collection. Examples will include plurals, hyphenated words, brands, model numbers and units.

Query processing and document processing must be compatible. Product IDs will remain unchanged and will be stored as `keyword` values.

We will also test **field weighting**. This means that a match in the title can contribute more to the score than a match in the description.

The initial title-to-description weights will be:

- `1:1` equal weighting.
- `2:1` greater title weight.
- `3:1` a stronger title preference.

These values are starting points for comparison, not settings that we already know are best.

Both fields will remain searchable. The exact Elasticsearch query and weighting settings will be recorded.

### Separate comparisons

| Configuration | Change from baseline | Purpose |
| --- | --- | --- |
| B0 | No change | Baseline |
| A1 | Modified analyzer only | Measure the effect of text processing |
| A2 | Title weighting only | Measure the effect of field weighting |
| A3 | Modified analyzer and selected title weighting | Test their combined effect |

### Reasons for this approach

Stemming may help when a customer searches for one word form and a product uses another.

Titles often describe the actual product more directly than long descriptions. Giving titles more weight may therefore reduce the influence of unrelated text.

### Risks and decision rule

Stemming can also merge words that should remain different. Stopword removal may remove meaningful words, including negation. We will inspect these cases rather than assume that every processing step helps.

Descriptions may contain important information that is missing from titles. For this reason, title weighting will be limited and evaluated.

We will select settings using tuning queries and NDCG@100. Recall@100 and Reciprocal Rank will help us identify trade-offs.

If a processing step reduces quality, we will document the result and may exclude that step from the final configuration.

## 5. Approach 2: controlled query expansion

### Research question

Can adding verified alternative expressions improve search when customers and product descriptions use different vocabulary?

### Hypothesis

- **H3:** Query expansion improves recall for affected queries while maintaining ranking quality.

### Planned implementation

**Query expansion** adds alternative terms to a search query. For example, a verified rule could connect `sofa` and `couch`.

We will create a small, versioned set of English synonym or equivalent-expression rules.

For each rule, we will record:

- The original expression.
- The alternative expressions.
- Their source.
- The reason for including the rule.

The group will manually review the rules. Related products, substitutes and accessories will not automatically be treated as synonyms.

Rules will be based only on permitted development resources. If ESCI examples are used, they must come from an approved subset without overlap with the final evaluation queries.

We will apply expansion at **query time**, when a search request is processed. This allows us to change the rules without rebuilding the product index.

The original terms will be retained. Alternatives will be added with less weight.

Our initial alternative-term weights will be `0.25` and `0.5`, compared with an original-term weight of `1.0`. We will limit and record the number of alternatives per rule.

Multiword expressions will be handled explicitly. Brands, model numbers, sizes and compatibility expressions will only be expanded when equivalence has been checked.

### Reasons for this approach

Query expansion directly addresses vocabulary mismatch. It is understandable, can be implemented without training a neural model and allows us to explain each added expression.

### Risks and decision rule

An incorrect or overly broad alternative can cause query drift: results move away from the original information need.

To reduce this risk:

- We will prefer equivalent expressions over loosely related terms.
- We will leave out ambiguous rules.
- Original terms will receive more weight than alternatives.
- Rules will be frozen before final evaluation.

We will report results for all evaluation queries and separately examine the queries that were actually expanded. This helps us understand whether limited rule coverage affects the overall result.

### Comparison with Approach 1

Approach 2 will first use the baseline analyzer, field weights and BM25 settings.

This gives us two separate comparisons:

- Baseline versus text analysis and field weighting.
- Baseline versus controlled query expansion.

If both approaches show useful results during development and time permits, we may test their combination as an additional configuration.

## 6. Integration with the course template

### Implementation structure

We will use the provided FastAPI and Elasticsearch template.

| File or component | Planned work |
| --- | --- |
| `app.py` | Implement index creation, product indexing and retrieval logic in the provided places marked with `TODO`. |
| `create_run_file.py` | Complete run-file generation for offline evaluation. |
| `.env.example` and a local `.env` | Use the provided configuration variables. The local `.env` will contain the settings for the environment in which the service runs. |
| `data/` | Store the product collection locally. Its contents are not tracked by git. |
| `requirements.txt` | Add dependencies if needed. |
| `test/` | Run the supplied tests and add useful tests where necessary. |
| `models.py` | Respect the existing API response models. |

The configuration will use:

- `ELASTICSEARCH_URL` for the Elasticsearch address.
- `INDEX_NAME` for the search index.
- `COLLECTION_PATH` for the product collection file.

### API compatibility

The API endpoints, their parameters and response formats will remain unchanged.

| Endpoint | Role in our implementation |
| --- | --- |
| `/health` | Check that the service is running. |
| `/index` | Create or rebuild the index and index the product collection. |
| `/ranking` | Process a query and return ranked results. |

The analysis pipeline for Approach 1 will be configured during index creation. Changes that affect indexed terms will require rebuilding the index.

Title weighting and query expansion will be implemented in the retrieval logic behind `/ranking`.

The `query` parameter and the two response modes controlled by `b_online` will be preserved:

- Online mode returns the expected search-result response.
- Offline mode returns document IDs, ranks and scores for run-file generation.

### Implementation checks

We will run the supplied tests with `pytest test/`.

The two tests for `write_run_file` are expected to fail until that function has been implemented. They should pass once run-file generation is complete.

Passing the tests confirms parts of the implementation behaviour. It does not show that the search results are relevant. Retrieval quality will be evaluated separately using relevance judgments.

### Re-ranking and other extensions

**Re-ranking** changes the order of products already retrieved by a first search stage.

We will not include it in the initial implementation. Our two approaches first investigate matching and ranking through text analysis, field weighting and query expansion.

Re-ranking may become a later extension if error analysis shows that relevant products are retrieved but placed too low. It cannot recover products missing from its candidate set.

Dense retrieval, RM3, additional retrieval models, fine-tuning and LLM query rewriting are outside the core plan.

## 7. Evaluation and reproducibility

### Data separation

We will first check the training, development and held-out evaluation sets provided by the course.

If no fixed tuning and validation split is provided, we plan to split development queries into:

- **30% tuning:** used for failure analysis, choosing settings and developing expansion rules.
- **70% validation:** used for the planned comparison.

The split will use a fixed random seed. Duplicate query texts will remain in the same partition.

We will not repeatedly change methods after inspecting validation results without recording that this makes the validation set part of development.

The final held-out evaluation set will remain untouched until the configurations and expansion rules are frozen.

### Evaluation measures

| Measure | Meaning and purpose |
| --- | --- |
| NDCG@100 | Measures ranking quality within the first 100 results and considers different relevance grades. This is our main measure. |
| Recall@100 | Measures how many judged relevant products appear within the first 100 results. |
| Reciprocal Rank | Measures how early the first relevant product appears. |
| Response time | Provides an additional indication of practical feasibility under recorded conditions. |

We will use `trec_eval` or the evaluation tool required by the course.

We will record the relevance-grade mapping, the threshold for treating a product as relevant and any ranking cutoff.

Unjudged products and queries without relevant judgments will be handled according to the course protocol. Missing judgments do not prove that a product is irrelevant.

### Run files

All configurations will use the same collection, query set, relevance judgments and retrieval depth.

Run files will use the required six-column TREC format:

    <query_id> Q0 <doc_id> <rank> <score> <run_tag>

Each file will contain:

- The query ID from the query file.
- The constant `Q0`.
- The original product ID.
- A rank starting at `1`.
- The retrieval score.
- A run tag identifying the configuration.

Results will be ordered by non-increasing score. Ties will be handled consistently without artificially changing the scores. Product IDs will not be repeated within a query's ranking.

Planned run tags are:

- `datadragons-b0`
- `datadragons-a1`
- `datadragons-a2`
- `datadragons-a3`
- `datadragons-qe`

### Interpreting results

We will report both average scores and results for individual queries.

We will discuss improvements alongside losses in other measures. Query examples will help explain why a configuration succeeds or fails.

Statistical significance testing is optional. If used, we will document the test and its assumptions. A p-value alone will not determine our recommendation.

Relevance judgments and log data for held-out queries will be collected or handled according to the course protocol. These activities will remain separate from tuning.

### Recording experiments

For each experiment, we will record:

- Date and research question.
- Configuration and changes.
- Reason for the changes.
- Data version and query split.
- Software versions and commands.
- Run tag and evaluation results.
- Observations, decision and next step.

We will use git commits to track changes to the implementation and lab book.

## 8. Work plan

The project will be organised into resource inspection, baseline implementation, development of the two approaches, evaluation and documentation.

Responsibilities will be agreed within the group as the project progresses and recorded in the lab book. All group members will contribute to methodological decisions and the interpretation of results.

The schedule is provisional and will be aligned with the course deadlines.

| Phase | Planned period | Expected output |
| --- | --- | --- |
| Resource and template inspection | Before main implementation | Verified data inventory, API requirements and evaluation split |
| Baseline and tuning-set error analysis | 14–20 Dec 2026 | Baseline run, measured scores and initial failure examples |
| Approaches 1 and 2 | 21 Dec 2026–2 Jan 2027 | Separate configurations, expansion rules and development runs |
| Implementation milestone | 4 Jan 2027, provisional | Working template integration, run files and updated lab book |
| Offline and online evaluation | 11 / 18 Jan 2027, provisional | Frozen configurations, evaluation and logs under the course protocol |
| Final presentation | 1 Feb 2027, provisional | Findings, limitations and recommendations |

## 9. Decision log

### 11 December 2026 — Initial scope

We selected two manageable lexical approaches:

1. Text analysis and field weighting.
2. Controlled query expansion.

BM25 remains the shared retrieval model so that the effects of these changes can be studied separately.

We will implement both approaches within the course template and preserve its API. More complex methods are outside the initial scope.

The baseline is only a comparison point. Both proposed approaches extend the simple standard-analyzer/BM25 pipeline excluded by the assignment.

## References

- Campos, D., Kallumadi, S., Rosset, C., Zhai, C. and Magnani, A. (2023). *Overview of the TREC 2023 Product Product Search Track.* https://arxiv.org/abs/2311.07861

- Reddy, C. K. et al. (2022). *Shopping Queries Dataset: A Large-Scale ESCI Benchmark for Improving Product Search.* https://arxiv.org/abs/2206.06588

- TREC Product Search (n.d.). *Previous editions: 2024 datasets.* https://trec-product-search.github.io/previous

- TREC Product Search (n.d.). *Track website.* https://trec-product-search.github.io/

- Elastic (n.d.). *Search with synonyms.* https://www.elastic.co/docs/solutions/search/full-text/search-with-synonyms

- Course template. *E-commerce Search Engine Project.* https://github.com/nmundt/ecommerce-search-engine-1

- Course resources: DIS17 lectures; E-commerce Search Engine Project and Assignment 2 instructions.