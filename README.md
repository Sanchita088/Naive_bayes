# Naive Bayes Classifier
The Naive Bayes classifier algorithm is a machine learning technique used for classification tasks. It is based on Bayes’ theorem and assumes that features are conditionally independent of each other given the class label. The algorithm calculates the probability of a data point belonging to each class and assigns it to the class with the highest probability.

Got it 👍 Here’s the entire explanation rewritten in a **README.md format** with proper structure, sections, and code/graph.

---

* Spam filtering
* Sentiment analysis
* Medical diagnosis
* Document classification

---

## 📌 Bayes’ Theorem

$$
P(C|X) = \frac{P(X|C) \cdot P(C)}{P(X)}
$$

Where:

* $P(C|X)$ → Posterior probability (probability of class $C$ given feature $X$)
* $P(X|C)$ → Likelihood (probability of feature $X$ given class $C$)
* $P(C)$ → Prior probability of class
* $P(X)$ → Normalizing constant

---

## 📌 Example: Spam Detection

We want to classify whether an email is **Spam** or **Not Spam** based on the presence of the word **“Buy”**.

### Training Data

| Email | Contains "Buy"? | Class    |
| ----- | --------------- | -------- |
| 1     | Yes             | Spam     |
| 2     | Yes             | Spam     |
| 3     | No              | Not Spam |
| 4     | Yes             | Not Spam |
| 5     | No              | Not Spam |

### Step 1: Calculate Priors

* $P(Spam) = 2/5 = 0.4$
* $P(NotSpam) = 3/5 = 0.6$

### Step 2: Calculate Likelihoods

* $P(Buy=Yes | Spam) = 2/2 = 1.0$
* $P(Buy=No | Spam) = 0/2 = 0$
* $P(Buy=Yes | NotSpam) = 1/3 = 0.33$
* $P(Buy=No | NotSpam) = 2/3 = 0.67$

### Step 3: Prediction for "Email contains Buy"

$$
P(Spam|Buy=Yes) \propto P(Buy=Yes|Spam) \cdot P(Spam) = 1.0 \times 0.4 = 0.4
$$

$$
P(NotSpam|Buy=Yes) \propto 0.33 \times 0.6 = 0.198
$$

✅ Since **0.4 > 0.198**, the email is classified as **Spam**.

---
![Naive Bayes Graph](graph.png)

## 📌 Advantages of Naive Bayes

✔ Fast and efficient for large datasets
✔ Works well for text classification problems
✔ Requires less training data
✔ Simple and interpretable

## 📌 Limitations of Naive Bayes

❌ Assumes feature independence (not always true)
❌ Zero probability problem (solved using **Laplace smoothing**)
❌ Not great for numerical correlation-heavy data

---

✨ That’s Naive Bayes explained with **theory + example + Python + graph**.

---

