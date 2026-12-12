## 题面

**第 6 题**

令 E 为双代数，令 $u \in \mathrm{E}' = \operatorname{Hom}(\mathrm{E}, \mathrm{K})$（参见习题 5）。令 $g \in \mathrm{E}$ 满足 $\varepsilon(g) = 1$ 且 $c(g) = g \otimes g$。证明映射 $u \mapsto u(g)$ 是从 $\mathrm{E}'$ 到 $\mathrm{K}$ 的代数同态，且映射 $y \mapsto gy$ 是余代数 $\mathrm{E}$ 的自同态；证明当 $\mathrm{E}$ 有逆运算时，这个自同态是自同构。

## 解答

由 $c(g)=g\otimes g$，有 $(uv)(g)=u(g)v(g)$，而 $E'$ 的单位 $\varepsilon$ 在 $g$ 上取值 $1$。故求值是单位代数同态。

记 $L_g(y)=gy$。相容性给出 $c(gy)=(g\otimes g)c(y)=(L_g\otimes L_g)c(y)$，且 $\varepsilon(gy)=\varepsilon(y)$。这正是余代数自同态的两条条件。若存在逆运算，由上一题群状元有逆元 $i(g)$，$L_{i(g)}$ 即为 $L_g$ 的逆余代数态射。

---
