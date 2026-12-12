## 题面

**第 5 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

假设 $k$ 的特征为 0。设 $\mathfrak{g}$ 是李代数，$\mathfrak{r}$ 是其根基，$\mathfrak{h}$ 是 $\mathfrak{g}$ 的一个嘉当子代数。证明

$$
\mathfrak {r} = [ \mathfrak {g}, \mathfrak {r} ] + (\mathfrak {h} \cap \mathfrak {r}).
$$

（注意 $\mathfrak{h}$ 在 $\mathfrak{g}/[\mathfrak{g},\mathfrak{r}]$ 中的像包含 $\mathfrak{r}/[\mathfrak{g},\mathfrak{r}]$ ，即 $\mathfrak{g}/[\mathfrak{g},\mathfrak{r}]$ 的中心。）

## 解答

设 $J=[\mathfrak g,\mathfrak r]$。商 $\mathfrak g/J$ 的根基为 $\mathfrak r/J$，因为后者是可解理想而再商掉它得到半单代数。该根基中央，另一方面中心必含于根基，故恰为商的中心。满射下 Cartan 子代数的像仍是 Cartan 子代数（命题 4 的推论 2），且任何 Cartan 子代数都包含中心。因此每个 $r\in\mathfrak r$ 可模 $J$ 用 $\mathfrak h$ 中元素 $h$ 表示。因 $J\subseteq\mathfrak r$，这个 $h$ 也在 $\mathfrak r$ 中，得所求。

---
