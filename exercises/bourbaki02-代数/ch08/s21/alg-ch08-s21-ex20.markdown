## 题面

设 G 是一个有限群，H 是 G 的一个子群，$\sigma$ 是 H 的一个有限维表示，$\rho$ 是由 $\sigma$ 诱导的 G 的表示。设 C 是 G 的一个共轭类；集合 $C \cap H$ 是 H 的共轭类的一个有限族 $(D_{i})_{i \in I}$ 的不交并。

a) 证明公式 $\chi_{\rho}(\mathrm{C}) = \frac{(\mathrm{G:H})}{\mathrm{Card}(\mathrm{C})}\sum_{i\in \mathrm{I}}\mathrm{Card}(\mathrm{D}_i)\chi_\sigma (\mathrm{D}_i)$。

b) 若 $\sigma$ 是平凡表示，则有 $\chi_{\rho}(\mathrm{C})=(\mathrm{G}:\mathrm{H})\operatorname{Card}(\mathrm{C})^{-1}\operatorname{Card}(\mathrm{C}\cap\mathrm{H})$。

## 解答

在 $c\in C$ 处用诱导公式
$$
\chi_\rho(c)=|H|^{-1}\sum_{x\in G,\ x^{-1}cx\in H}\chi_\sigma(x^{-1}cx).
$$
每个 $y\in H\cap C$ 有恰 $|C_G(c)|=|G|/|C|$ 个原像。按 $H$-共轭类分组得 a)。平凡表示的值都是 $1$，则和等于 $|H\cap C|$，得 b)。

---
