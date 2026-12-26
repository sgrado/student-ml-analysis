# Student survey classification

**Python · pandas · scikit-learn · Model evaluation**

How much does a trained classifier improve on always predicting the most frequent survey response? Our team explored that question using the binary depression label in [OpenML dataset 46753](https://www.openml.org/d/46753).

I compared logistic regression and k-nearest neighbours and investigated which features the models relied on, including academic pressure and financial stress.

## Evaluation design

```mermaid
flowchart TD
  A["Training data"] --> B["Most frequent label"]
  A --> C["Cross-validation and tuning"]
  C --> D["Tuned classifier"]
  B --> E["Compare validation F1"]
  D --> E
  F["Separate validation data"] --> E
```

| Approach | Validation F1 |
| --- | ---: |
| Most frequent label | 0.7386 |
| Tuned k-nearest neighbours | 0.8352 |
| **Absolute improvement** | **+0.0966** |

The baseline earned a sizable F1 score while ignoring every feature. Comparing against it made the additional value of the trained model easier to see. These scores come from the validation split. Performance on a new population remains an open question.

## What influenced the predictions?

I used two complementary checks. Logistic regression coefficients show how each encoded feature relates to the fitted prediction, holding the others fixed. Permutation importance asks how much performance changes when the values of one feature are shuffled. Correlated features can mask each other in that second check.

These associations describe survey predictions. They cannot establish causation or diagnose an individual.

*Team project · Western University · DATASCI 3000*

---

[More projects by Sofia Grado](https://github.com/sgrado)
