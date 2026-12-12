## 题面

**第 10 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

（本题及以下三题沿用§6的记号。）令 $\lambda \in \mathfrak{h}^*$。

**a)** 令 $\mathrm{N}, \mathrm{N}'$ 为 $\mathfrak{g}$ 的 $\mathrm{Z}(\lambda)$-子模，满足 $\mathrm{N}' \subset \mathrm{N}$，且 $\mathrm{N} / \mathrm{N}'$ 是单的。证明存在 $\mu \in \lambda - \mathrm{Q}_+$，使得 $\mathrm{N} / \mathrm{N}'$ 同构于 $\mathrm{E}(\mu)$（应用§6的定理1），并且 $\mu + \rho \in \mathrm{W}.(\lambda + \rho)$（应用定理2的推论1）。

**b)** 证明 $\mathrm{Z}(\lambda)$ 有一个 Jordan-Hölder 序列。（应用 a)，以及 $\mathrm{Z}(\lambda)$ 的权具有有限重数这一事实。）

## 解答

**a)** 简单子商的权包含在 $\lambda-Q_+$。选下降高度最小的非零权向量，正单根算子都杀掉它，故子商为某个 $E(\mu)$。中心作用仍为 $\chi_\lambda$，所以 $\mu+\rho\in W(\lambda+\rho)$。

**b)** 设 $\Sigma=(W(\lambda+\rho)-\rho)\cap(\lambda-Q_+)$。每个非零子商都含最高权向量；它生成的最高权模上中心仍按 $\chi_\lambda$ 作用，故这个权在 $\Sigma$ 中。量 $\sum_{\mu\in\Sigma}\dim M_\mu$ 在短正合列中相加，并在每个非零子商上至少为一。对 $Z(\lambda)$ 这个量有限，故任何严格子模链长度有界，可取合成列。

---
