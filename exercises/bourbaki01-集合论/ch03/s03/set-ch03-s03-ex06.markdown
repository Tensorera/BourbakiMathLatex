## 题面

证明对于每个集合 E 都存在 $\mathbf{X} \subset \mathbf{E}$ 使得 $\mathbf{X} \notin \mathbf{E}$ （使用第 6 号的定理 2）。

## 解答

取 $X=\{x\in E:x\notin x\}$，它由分离构成，是 $E$ 的子集。若 $X\in E$，代入定义得到 $X\in X$ 当且仅当 $X\notin X$，矛盾。故 $X\notin E$。

也可用所提示的 Cantor 定理：若 $E$ 的每个子集都属于 $E$，包含映射 $\mathfrak P(E)\hookrightarrow E$ 会与 $|\mathfrak P(E)|>|E|$ 矛盾。

---
