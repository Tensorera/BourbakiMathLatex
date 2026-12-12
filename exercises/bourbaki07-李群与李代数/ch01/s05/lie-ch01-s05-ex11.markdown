## 题面

**第 11 题**

第 5 节的约定除非另有说明均有效。

设 $\mathfrak{g}$ 为李代数，$\rho$ 为 $\mathfrak{g}$ 的有限维表示，$\mathbb{E}$ 为由 1 与 $\rho(\mathfrak{g})$ 生成的结合自同态代数。证明理想 $n$（$\rho$ 的最大幂零性理想）等于集合 $n'$，它由 $x \in \mathfrak{g}$（满足 $\operatorname{Tr}(\rho(x)u) = 0$，对一切 $u \in E$）组成。（为证明 $n' \subset n$，证明 $n'$ 是一个理想，且对一切 $x \in n'$，$\rho(x)$ 的半单分量为零，这通过注意 $\operatorname{Tr}((\rho(x))^n) = 0$ 对每个整数 $n > 0$ 成立得到。）

## 解答

若 $x\in\mathfrak n'$ 而 $y\in\mathfrak g$，对 $u\in E$ 有
$$
\operatorname{Tr}(\rho([y,x])u)
=\operatorname{Tr}(\rho(x)[u,\rho(y)])=0,
$$
因为 $[u,\rho(y)]\in E$。故 $\mathfrak n'$ 是理想。取 $u=\rho(x)^{m-1}$，则 $\rho(x)$ 的所有正次迹都为零。特征零下 Newton 恒等式给出其特征多项式为 $T^{\dim V}$，所以 $\rho(x)$ 幂零，得到 $\mathfrak n'\subseteq\mathfrak n$。

反过来，$\mathfrak n$ 在 $V$ 的任一简单 $\mathfrak g$-次商上仍由幂零算子作用，Engel 定理给出非零共同零空间。因 $\mathfrak n$ 是理想，共同零空间是 $\mathfrak g$-子模，于是该次商被 $\mathfrak n$ 消去。故在 $V$ 的一条组成列中，$\rho(x)$（$x\in\mathfrak n$）严格降低滤过，而任意 $u\in E$ 保持滤过。由此 $\rho(x)u$ 的迹为零，得反向包含。

---
