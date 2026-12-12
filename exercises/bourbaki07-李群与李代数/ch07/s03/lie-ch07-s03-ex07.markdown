## 题面

**第 7 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 $\mathfrak{g}$ 是李代数，$\mathfrak{g}'$ 是 $\mathfrak{g}$ 的子代数且在 $\mathfrak{g}$ 中约化。设 $\mathfrak{a}$ 是 $\mathfrak{g}'$ 的嘉当子代数。证明存在 $\mathfrak{g}$ 的一个嘉当子代数包含 $\mathfrak{a}$ （利用 §2 命题 10）。推出 $\mathrm{rk}(\mathfrak{g}') \leq \mathrm{rk}(\mathfrak{g})$ ，且等号成立当且仅当 $\mathfrak{g}'$ 具有命题 3 的性质 (i)、(ii)、(iii)。

## 解答

按“在 $\mathfrak g$ 中约化”的定义，$\mathfrak g$ 是半单 $\mathfrak g'$-模，其子模 $\mathfrak g'$ 亦半单，所以 $\mathfrak g'$ 的伴随表示完全可约，因而它是约化李代数。其 Cartan 子代数 $\mathfrak a$ 交换，并在半单模 $\mathfrak g$ 上由半单算子作用（§2 定理 2 推论 3）。故在 $\mathfrak a$ 的中心化子中取一个 Cartan 子代数，由 §2 命题 10 即得到包含 $\mathfrak a$ 的 $\mathfrak g$ 的 Cartan 子代数 $\mathfrak h$。

由 $\dim\mathfrak a=\operatorname{rk}\mathfrak g'$，$\dim\mathfrak h=\operatorname{rk}\mathfrak g$，得到秩不等式。相等时 $\mathfrak a=\mathfrak h\subseteq\mathfrak g'$，故满足命题 3 的（ii），因而满足其所有等价条件；反之该命题的（i）本身包含秩相等。

---
