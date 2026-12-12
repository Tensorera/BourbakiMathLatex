## 题面

**第 9 题**

给出两个滤过环 A、B 的例子，它们的滤过是穷竭且分离的，并给出一个与滤过相容的非满射同态 $u: A \to B$，使得 $\text{gr}(u)$ 为双射。由此在不假设环 A 完备时，给出命题 12 的推论 1 的反例；并在不再假设 E 有限生成时，给出命题 13 的反例（使用代数，第 VIII 章，第 7 节，习题 3(b)）。

## 解答

取 $A=\mathbb Q[X]_{(X)}\subset B=\mathbb Q[[X]]$，两者均用 $X$-进滤过。两滤过穷竭、分离，包含与滤过相容；每个次数的分次项都是同一个可用 $X^n$ 识别的 $\mathbb Q$，故 $\operatorname{gr}(A)\simeq\operatorname{gr}(B)$。但 $A$ 可数，$B$ 包含任意二值系数序列而不可数，故包含非满射，$A$ 也不完备。

取 $E=B$ 为 $A$ 模，则 $\operatorname{gr}E$ 是 $\operatorname{gr}A$ 的秩一自由模，但 $E$ 不可能在可数环 $A$ 上有限生成。这否定删去完备性后的命题 12 推论 1。再令 $\mathfrak m=(X)A$，它包含于 $A$ 的 Jacobson 根，且 $E$ 现有滤过就是 $\mathfrak m$-进滤过。$E/\mathfrak mE=\mathbb Q$ 是自由的，性质 (GR) 的典范映射 $\operatorname{gr}A\otimes_{A/\mathfrak m}(E/\mathfrak mE)\to\operatorname{gr}E$ 正是上述同构。若 $E$ 是自由 $A$ 模，则由模 $\mathfrak m$ 的维数为 $1$，其秩必须为 $1$，与不有限生成矛盾。这否定删去有限生成性的命题 13。

---
