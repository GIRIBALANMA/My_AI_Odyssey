# AI, ML & Deep Learning Overview

## Hierarchy

```mermaid
flowchart TB
    subgraph AI["Artificial Intelligence (AI)"]
        subgraph ML["Machine Learning (ML)"]
            subgraph DL["Deep Learning (DL)"]
            end
        end
    end
```

```mermaid
flowchart LR
    AI["Artificial Intelligence"] --> ML["Machine Learning"] --> DL["Deep Learning"]
```

## Definitions

- **Artificial Intelligence (AI):** A branch of computer science concerned with building smart and intelligent machines.
  - **Non-Intelligent:** Follows a regular or fixed action irrespective of its environment.
  - **Intelligent:** Acts upon or makes decisions based on the current state.
- **Machine Learning (ML):** A technique to give intelligence that is learned from vast data by itself, instead of explicit programming.
- **Deep Learning (DL):** A subfield of machine learning that uses Artificial Neural Networks (ANN) to learn from data.

## Difference Between ML & DL

### Machine Learning Pipeline
Human intervention is required for feature extraction before classification.

```mermaid
flowchart LR
    A["Input<br/>(Apple Image)"] --> B["Feature Extraction<br/>(Human gives labels: color, shape, size)"]
    B --> C["Classification<br/>(Learns from labels)"]
    C --> D["Output<br/>(Says 'Apple')"]
```

### Deep Learning Pipeline
Feature extraction and classification are learned together automatically by the neural network.

```mermaid
flowchart LR
    A["Input<br/>(Apple Image)"] --> B["Feature Extraction + Classification<br/>(ANN learns size, color, shape & classification by itself)"]
    B --> C["Output<br/>(Says 'Apple')"]
```
