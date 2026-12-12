## 题面

设 G 与 G' 是图，$\varphi\colon\mathrm{G}'\to\mathrm{G}$ 是一个图态射。我们称 $(\mathrm{G}',\varphi)$ 是 G 的一个覆叠，如果对每个顶点 $a\in\mathrm{Som}(\mathrm{G}')$ 及每条箭 $f\in\mathrm{Fl}(\mathrm{G})$（以 $\mathrm{Som}(\varphi)(a)$ 为起点），存在唯一的箭 $f'\in\mathrm{Fl}(\mathrm{G}')$（以 $a$ 为起点）使 $\mathrm{Fl}(\varphi)(f')=f$。

我们假设 $(\mathrm{G}^{\prime},\varphi)$ 是 G 的一个覆叠。

**a)** 证明存在 $\operatorname{Grp}(G)$ 在 $\operatorname{Som}(G')$ 上的、相对于映射 $\operatorname{Som}(\varphi)$ 的唯一作用，使得 $x \cdot \operatorname{Fl}(\varphi)(f) = t(f)$（对每个顶点 $x \in \operatorname{Som}(G')$ 及每条以 x 为起点的箭 $f \in \operatorname{Fl}(G')$）。

**b)** 由此推出，若 x 与 y 是 G 的属于同一连通分支的顶点，则 $\text{Card}(\text{Som}(\varphi)^{-1}(x)) = \text{Card}(\text{Som}(\varphi)^{-1}(y))$。

## 解答

**a)** 对 $G$ 中从 $\varphi(x)$ 出发的有限道路，从 $x$ 按覆叠条件逐箭唯一提升。若立即走一箭再走其反箭，提升也立即返回，因为反向的上一提升是该箭的唯一提升。因此提升终点只依赖道路在自由群胚中的类。以该终点定义 $x\cdot\gamma$，单位路固定 $x$，拼接分步提升，故为群胚右作用。生成箭的提升性质给题述式，也给唯一性。

**b)** 连接两个底顶点的一条道路类 $\gamma$ 给两纤维间的双射 $x\mapsto x\cdot\gamma$，以 $\gamma^{-1}$ 为逆。因此基数相同。

---
