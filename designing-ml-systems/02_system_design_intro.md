# System Design Introduction
## Business vs ML Objective
**ML Objective**: accuracy, computation time, engineering time
**Business Objective**: maximize profit/revenue
Example for Netflix: 

$$
\text{take rate} = \frac{\text{Number of quality plays}}{\text{Number of recommendations a user sees}}
$$


A/B testing can be done on ML Models

## ML System Requirements
1. Reliability: ability to perform correct function at desired level of performance in adversity.
2. Scalability: ML models can be scaled in 2 ways: model complexity, and volume of data.
3. Maintainability: easily maintained by developers
4. Adaptability: adapts to shifting data requirement/business requirement

### Iterative Process
1. Choose metrics to optimize
2. Collect labelled data
3. Engineer features
4. Train models
5. Analyze errors
6. Retrain model according to errors
7. Deploy

### Cyclic Process
```mermaid
    block-beta
    columns 5
    space id1["1. Project<br/>Scoping"] space id2["2. Data<br/>Engineering"] space
    space:5
    id6["6. Business<br/>Analysis"] space:3 id3["3. ML Model<br/>Development"]
    space:5
    space id5["5. Monitoring +<br/>Continual Learning"] space id4["4. Deployment"] space

    %% Outer Cycle
    id1 --> id2
    id2 --> id3
    id3 --> id4
    id4 --> id5
    id5 --> id6
    id6 --> id1

    %% Bidirectional Cross-Connections
    id2 <--> id6
    id2 <--> id5
    id3 <--> id5
    id3 <--> id6

```


### Types of ML Tasks
```mermaid
flowchart TD
    A[Task Types] --> B[Regression]
    A --> C[Classification]

    C --> D[Binary]
    C --> E[Multiclass]
    C --> F[Multilabel]

    E --> G[Low Cardinality]
    E --> H[High Cardinality]

```

### Objective Function/Loss function
The function ML model tries to optimize. Example: Root Mean Squared Error (RMSE) loss, Cross Entropy Loss

If there are multiple business requirements, the overall loss can be calculated using a combination of 2 losses

$$
loss = \alpha * quality\_loss + \beta * engagement\_loss
\\
\alpha, \beta \text{ can be finetuned according to requirement} 
$$
Another approach is to have 2 independent models to calculate the 2 losses.

