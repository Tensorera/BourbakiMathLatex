## 题面

**第 25 题**

设 I 是一个集合，令 $\mathfrak{F}$ 为 I 的有限子集的集合。对任意 $A \in \mathfrak{F}$，置 $\varepsilon(A) = (-1)^{\operatorname{Card}(A)}$。设 $G$ 是一个以加法记的阿贝尔群，并令 $\varphi$ 与 $\psi$ 为从 $\mathfrak{F}$ 到 $G$ 的两个映射。证明以下性质等价：

$$
\varphi (\mathrm{A}) = \sum_ {\mathrm{B} \subset \mathrm{A}} \psi (\mathrm{B}) \quad \text {   for   all   } \mathrm{A} \in \mathfrak {F};\tag{i}
$$

$$
\psi (A) = \sum_ {B \subset A} \varepsilon (A - B) \varphi (B) \quad \text {   for   all   } A \in \mathfrak {F}.\tag{ii}
$$

## 解答

把 (i) 代入 (ii) 的右端，$\psi(D)$（$D\subset A$）的系数为
$$
\sum_{D\subset B\subset A}(-1)^{|A\setminus B|}
=(1-1)^{|A\setminus D|}.
$$
仅 $D=A$ 时为一，其余为零，故得 (ii)。反向将 (ii) 代入 (i)，$\varphi(D)$ 的系数同为在中间子集上的二项式抵消，亦仅 $D=A$ 保留。证明只用有限加法，适用于任意阿贝尔群。

---
