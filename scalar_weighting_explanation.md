# Explanation of the Neighborhood Vector $\vec{s}_u$ and Scalar Weighting

## Definition
The vector $\vec{s}_u$ represents the neighborhood vector of term $w_u$, derived from the local association matrix. Scalar weighting is a method to compute the association strength between terms using these vectors.

### Formula
$$
\vec{s}_u = \langle c_{u,x_1}, c_{u,x_2}, \dots, c_{u,x_n} \rangle
$$

Each element $c_{u,x_i}$ in the vector corresponds to the association strength between the term $w_u$ and another term $x_i$ in the vocabulary.

---

## Steps to Compute $\vec{s}_u$

1. **Construct the Local Association Matrix**:
   - Build the matrix (unnormalized or normalized) as described in the assignment.
   - Each row corresponds to a term $w_u$, and each column corresponds to a term $x_i$.
   - The value at position $(u, x_i)$ is the association strength $c_{u,x_i}$.

2. **Extract the Row for $w_u$**:
   - The row corresponding to $w_u$ in the matrix forms the neighborhood vector $\vec{s}_u$.

---

## Example

### Vocabulary
Suppose the vocabulary consists of terms $\{t_1, t_2, t_3, t_4\}$.

### Local Association Matrix
$$
\begin{bmatrix}
c_{t_1,t_1} & c_{t_1,t_2} & c_{t_1,t_3} & c_{t_1,t_4} \\
c_{t_2,t_1} & c_{t_2,t_2} & c_{t_2,t_3} & c_{t_2,t_4} \\
c_{t_3,t_1} & c_{t_3,t_2} & c_{t_3,t_3} & c_{t_3,t_4} \\
c_{t_4,t_1} & c_{t_4,t_2} & c_{t_4,t_3} & c_{t_4,t_4}
\end{bmatrix}
$$

### Neighborhood Vector for $t_1$
$$
\vec{s}_{t_1} = \langle c_{t_1,t_1}, c_{t_1,t_2}, c_{t_1,t_3}, c_{t_1,t_4} \rangle
$$

---

## Scalar Weighting

### Formula
Scalar weighting computes the association strength between two terms $w_u$ and $w_v$ using their neighborhood vectors $\vec{s}_u$ and $\vec{s}_v$. The formula is:

$$
c_{u,v} = \frac{\vec{s}_u \cdot \vec{s}_v}{|\vec{s}_u| \cdot |\vec{s}_v|}
$$

### Explanation
1. **Dot Product**: $\vec{s}_u \cdot \vec{s}_v$ measures the similarity between the two vectors.
2. **Normalization**: $|\vec{s}_u| \cdot |\vec{s}_v|$ ensures the result is scaled to a range of -1 to 1, making it a cosine similarity measure.

### Use Case
Scalar weighting is used to capture **global co-occurrence relationships** between terms, focusing on how often terms appear together across the dataset, without considering their positional proximity.

---

## Summary
The neighborhood vector $\vec{s}_u$ and scalar weighting are key components in understanding the relationships between terms in the local association matrix. The vector is computed by extracting the row corresponding to $w_u$ from the matrix, and scalar weighting uses these vectors to measure term associations.
