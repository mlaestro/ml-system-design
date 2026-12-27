# Training Data
## Sampling Data
**Sampling**: choosing data to train the model on, can be probabilistic/non-probabilistic


### Non Probabilistic Methods
Not based on any probability criteria
1. **Convenience Sampling**: all data is loaded based on availability
2. **Snowball samping**: future data collected on basis of existing data, eg, start with Twitter data, then sample accounts they follow
3. **Judgment samping**: experts decide which data points to sample
4. **Quota sampling**: sampling based on quota for each data slice

Disadvantages:

1. Non-representative of real world data
2. Prone to selection bias

### Probabilistic Sampling Methods
Based on probability criteria
1. **Simple Random Sampling**: each data point in the population has equal chance of being selected
2. **Stratified Sampling**" Divides population into groups, samples from each group. This approach may not always be possible
3. **Weighted Sampling**: Each sample given weight according to which it is selected. This approach allows domain expertise
4. **Reservoir Sampling**: Used for streaming data.

    Algorithm:
    1. Create a reservoir of elements
    2. Put first k elements into reservoir
    3. For each incoming element with index n, generate a random number i, st, 1 &leq; i &leq; n
    4. If 1 &leq; i &leq; k replace i<sup>th</sup> with k<sup>th</sup> element; else do nothing

5. **Importance Sampling**: Let X be sampled from a distribution P(x), which is slow/expensive/infeasible to compute. Let Q(x) be another distribution which is easier to sample. 

    Q(x) is importance/proposal distribution
    
    Q(x) > 0 whenever P(x) &ne;0
    
    $$
    E_{P(X)}[x] = \sum_{x}{xP(x)} = \sum_{x}{xQ(x)\frac{P(x)}{Q(x)}}
    \newline
    = E_{Q(x)}[\frac{xP(x)}{Q(x)}]
    $$
    Used in policy based Reinforcement Learning

## Labeling of Data

### Hand Labeling
- Needs experts/SMEs
- Risk of data privacy
- Slow
- Can lead to **label multiplicity**: annotators disagreeing on same data point's label
- **Data lineage** (keeping track of data source) can  be used

### Natural Labels
Labels generate by services, eg, Google Maps Logs, Recommender Systems

## Handling Lack of Labels

### 1. Weak Supervision (using logic/labeling function)
a. **Keyword Heuristic**: matching keywords using logic, eg, if "PNEUMONIA" in notes &rarr; "EMERGENCY"

b. **Regular Expressions**: If note matches/does not match a RegEx

c. **DB Lookup**: note matches the description of disease in DB

d. **Using output of other ML Model**

|Human Labeling|Programmatic Labeling|
|--------------|---------------------|
|Expensive|Cheap|
|No Privacy|Privacy|
|Slow|Fast|
|Non-adaptive|Adaptive|

### 2. Semi Supervision
- Leverages structural assumptions
- Requires initial set of labels
- eg, self training: start with some initial small set of labelled data to train ML model, predict on unseen data, use only high confidence, add to training data.
- Perturbation based method: adding noise to existing data

### 3. Transfer Learning
Use a pretrained model to label data

### 4. Active Learning/Query Learning
Choose data samples to learn from, send unlabeled data to annotator for which model is most uncertain

## Class Imbalance
- Substantial difference in number of samples in rach class
- Model learns less of minority class
- Leads to assymetric cost of errors
- Can be introduced by sampling/labeling error

### Techniques for Solving Class Imabalance