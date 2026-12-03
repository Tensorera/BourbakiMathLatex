## 题面

设 M 是一个 A-模，I 是它的内射包络（习题 18）， $\mathfrak{a}$ 是 A 的一个双边理想，Q 为 I 的由 $z \in I$ （满足 $\mathfrak{a}z = \{0\}$ ）组成的子模；Q 具有一个自然的 $(\mathrm{A}/\mathfrak{a})$ -模结构。设 N 为 M 的由 $x \in M$ （满足 $\mathfrak{a}x = \{0\}$ ）组成的子模；若将 N 视为一个 $(\mathrm{A}/\mathfrak{a})$ -模，证明 Q 同构于 N 的一个内射包络。

## 解答

由 $\mathfrak a$ 是双边理想，$Q=\{z\in I:\mathfrak a z=0\}$ 是子模，且作用经 $A/\mathfrak a$ 因子化。给定 $A/\mathfrak a$-模的包含 $X\subseteq Y$ 和线性映射 $X\to Q$，将其视为到 $I$ 的 $A$-线性映射，由内射性延拓到 $Y$。$Y$ 被 $\mathfrak a$ 消去，故延拓也落在 $Q$，证明了 $Q$ 的内射性。

又 $N=M\cap Q$，任一个非零的 $Q$ 子模也可视作 $I$ 的子模，故与 $M$ 非零相交。该交已在 $N$ 中，所以 $N$ 在 $Q$ 中本性，$Q$ 就是所求包络。

---
