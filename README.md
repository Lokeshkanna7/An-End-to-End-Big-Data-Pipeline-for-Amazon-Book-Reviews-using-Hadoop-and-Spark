# SparkShelf — Amazon Book Review Analytics

**Distributed data engineering · Hadoop · PySpark MLlib**

An academic CSE587 project at the University at Buffalo combining Hadoop storage, Spark transformations and machine learning for Amazon book review analysis.

## What happens when two books share a title?

The notebook left-joins ratings to metadata on `Title`. Multiple matching editions can multiply reviews and put similar records on both sides of the split. Compare row counts before and after the join, then count duplicate titles in the metadata. A future evaluation should group by book or reviewer.

The Compose network resolves `namenode`. The notebook expects both CSVs under `hdfs://namenode:8020/input/`. From the checkout, validate the Compose definition with `docker compose config --quiet` before starting services.

## Architecture

```mermaid
flowchart TD
 A[Books metadata CSV] --> C[HDFS input]
 B[Book ratings CSV] --> C
 C --> D[PySpark notebook]
 D --> E[Cleaning and merged dataset]
 E --> F[HDFS curated output]
 E --> G[Text feature pipelines]
 G --> H[Logistic regression sentiment]
 G --> I[Linear regression ratings]
 G --> J[Random Forest review label]
 H --> K[Evaluation metrics]
 I --> K
 J --> K
 K --> L[HDFS metrics outputs]
```

Docker Compose defines a NameNode, DataNode, YARN ResourceManager, NodeManager and Jupyter PySpark client on a shared bridge network.

## Methodology

| Stage | Implementation evidence |
| --- | --- |
| Input | HDFS CSV reads for books_data.csv and Books_rating.csv |
| Preparation | Spark SQL operations, missingness checks, date conversion and transformations |
| Text features | Tokenizer, StopWordsRemover, HashingTF and IDF |
| Sentiment | Logistic regression, accuracy and tuning |
| Rating | Linear regression, RMSE, MAE and R² |
| Review classification | Random Forest and accuracy evaluation |
| Output | Merged data and evaluation metrics written to HDFS |

## Setup

Download the [Amazon Books Reviews dataset](https://www.kaggle.com/datasets/mohamedbakhet/amazon-books-reviews). Inspect docker-compose.yaml and config before starting a local environment.

```bash
docker compose config
docker compose up -d
```

The notebook expects hdfs://namenode:8020/input/ paths. Reconcile these with the actual NameNode configuration, populate HDFS, and open CSE587_GROUP7_PROJECT.ipynb in the Jupyter client. The compose file references a hadoop-conf mount; supply compatible configuration if missing.

## Limitations

The Jupyter configuration disables authentication; do not expose it to public networks. The review-label classifier should not be interpreted as verified fraud detection without ground-truth labels. No distributed scaling benchmark or numeric model scores were independently validated. Commands were not executed during this review.

## Files

- CSE587_GROUP7_PROJECT.ipynb — analytics and ML workflows.
- docker-compose.yaml — local infrastructure.
- config — container environment configuration.

Academic project attribution: Lokesh Kanna Rajaram, CSE587 group project. See [LICENSE](LICENSE).

[Lokesh Kanna Rajaram](https://github.com/Lokeshkanna7) · [LinkedIn](https://www.linkedin.com/in/lokeshkannarajaram/) · [Portfolio](https://lokeshkanna7.github.io/Lokesh-kanna-rajaram/)
