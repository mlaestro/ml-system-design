# Introduction
## Basic Terms

**ML Ops**: Best set of tools and practices to bring ML system into production

ML is an approach to **learn** **complex patterns** from **existing data** and use patterns to make **predictions** on **unseen data**

```mermaid
graph TD;
    Input-->id1[Traditional Software];
    Pattern-->id1[Traditional Software];
    id1[Traditional Software] --> Output;    

```


```mermaid
graph TD;
    Input-->id1[ML System];
    Output-->id1[ML System];
    id1[ML System] --> Pattern;    

```

### Properties of ML solution
1. System has capacity to learn
2. Complex patterns exist and can be learned
3. Existing data exists, or is possible to collect
4. It is a predictive problem 
5. Unseen data shares patterns with seen data (both have same distribution)

### Additional properties:
6. Patterns are repetitive
7. Cost of wrong prediction is cheap
8. Large scale of data
9. Patterns constantly change

### When not to use AI:
1. It is unethical to use
2. Traditional algorithms work well for the problem
3. ML solution is not cost effective



## ML in Research vs Production
|Comparison|Research|Production|
|-----------|--------|----------|
|Requirement| State of the art (SoTA performance on benchmark)|Depends on stakeholders|
Computational Requirements|Fast training, high throughput|Fast inferent, low latency|
Faienress|Not a focus|Considered|
Interpretability|Not a focus|Considered|

### ML Project Stakeholders:
1. ML Engineers
2. Sales team
3. Product team
4. ML Platform team
5. Manager

**Throughput**: Number of samples processed per second
**Latency**: Time taken to process one sample

_Throughput can be increased through parallelization_

_Latency is calculated in percentiles to exclude outliers, eg p95 (time taken to process data within 95% of data)_

**Fairness**: Does not include bias/discrimination

**Interpretabiility**:  how easily a human can understand why a machine learning model made a specific prediction or how its internal logic works

### Difference from traditional computing
1. Code, data, artifacts are interlinked
2. Data versioning is required
3. More compute is required
4. Monitoring/debugging is required
