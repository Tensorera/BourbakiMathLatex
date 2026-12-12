## 题面

**第 1 题**

令 $\Gamma$ 为交换群，H 为 $\Gamma$-型分次环（A, II，第~164页）。

对于 $\gamma\in\Gamma$，记 H $_{\gamma}$ 为 H 的次数为 $\gamma$ 的齐次分量。假设 H 由 H $_{0}$ 和有限族 (x $_{i}$ ) $_{i\in I}$ 的次数 $\neq0$ 的齐次元素生成。记 $\gamma_{i}$ 为 x $_{i}$ 的次数。对于每个交换群 K，记 K[[Γ]] 为乘积群 K $^{\Gamma}$，并将 $\sum_{\gamma\in\Gamma}m_{\gamma}\text{T}^{\gamma}$ 表示为元素 (m $_{\gamma}$ )，它属于 K $^{\Gamma}$。记 K[Γ] 为 K $^{(\Gamma)}$ 在 K[[Γ] 中的子群。赋予 K[[Γ]] 以其作为 Γ 的代数 Z[Γ]-模的自然结构。最后，令 C 为 H₀-模类的一个遗传集合（A, VIII, § 10, 第 1 号, 定义 1），令 K(C) 为相应的 Grothendieck 群（同上，第 2 号）。对于每个 C 型 H₀-模 E，记 [E] 为其在 K(C) 中的类。

**a)** 假设 $\mathbf{H}_0$ 是诺特的，并令 $\mathbf{M}$ 为有限生成的分次 H-模，使得对于每个 $\gamma \in \Gamma$，$\mathbf{H}_0$-模 $\mathbf{M}_{\gamma}$ 属于 C 型。证明元素 $\prod_{i \in I} (1 - T^{\gamma_i}) \sum_{\gamma \in \Gamma} [\mathbf{M}_{\gamma}] T^{\gamma}$ 属于

$K(\mathbb{C})[[\Gamma]]$ 属于 $K(\mathbb{C})[\Gamma]$。

**b)** 现在假设 $\Gamma = \mathbf{Z}^s$，$\mathrm{H}_{\gamma} = 0$，且 $\mathbf{M}_{\gamma} = 0$ 对 $\gamma \notin \mathbf{N}^s$ 成立，并且 $\gamma_i$ 是 $\mathbf{Z}^s$ 的基向量；记 $a_k$ 为这样的 $\gamma_i$ 的数目：它们等于第 $k$ 个基向量，证明有

$$
\prod_ {k = 1} ^ {s} (1 - \mathrm{T} _ {k}) ^ {a _ {k}} \sum_ {\gamma \in \mathbf {Z} ^ {s}} [ \mathrm{M} _ {\gamma} ] \mathrm{T} ^ {\gamma} = \sum_ {\gamma} m _ {\gamma} \mathrm{T} ^ {\gamma}
$$

其中 $\mathbf{T} = (\mathrm{T}_{1},\dots,\mathrm{T}_{s})$，且 $(m_{\gamma})$ 是有限支撑族。推出存在元素 $c_{\boldsymbol{b}}\in\mathrm{K}(\mathbb{C})$，其中 $\boldsymbol{b}\in\mathbf{Z}^{s}$，除有限多个外都为零，使得当 $\gamma\in\mathbf{N}^{s}$ 充分大时，有

$$
[ \mathbf {M} _ {\gamma} ] = \sum_ {\boldsymbol {b}} c _ {\boldsymbol {b}} \mathbf {B} _ {\boldsymbol {b}} (\gamma)
$$

其中

$$
\mathrm{B} _ {b} (\gamma) = \prod_ {j = 1} ^ {s} \frac {(\gamma_ {j} + 1) \dots (\gamma_ {j} + b _ {j})}{b _ {j} !},
$$

求和遍历 $Z^{s}$ 中满足 $b_{i} < a_{i}$（对 $1 \leqslant i \leqslant s$）的元素 b。

## 解答

**a)** 记 $K_\bullet$ 为有限列 $x_i$ 的分次 Koszul 复形张量 $M$。每个次数的链模是若干 $M$ 的齐次分量的直和；取核、像与商后仍为所给遗传类中的模。逐分次的 Euler 特征给
$$
\prod_i(1-T^{\gamma_i})\sum_\gamma[M_\gamma]T^\gamma
=\sum_{j,\gamma}(-1)^j[H_j(K)_\gamma]T^\gamma .
$$
$H$ 有限型于 Noether 环 $H_0$，所以这些同调为有限 $H$-模。每个 $x_i$ 在 Koszul 同调上作用为零，因为乘它与零链同伦。因此同调实际有限于 $H/(x_i)=H_0$，只在有限多个次数非零。右端为有限支撑，正是所求。

**b)** 左式只是 a) 按同次数合并。若某 $a_k=0$，$M$ 的该坐标仅出现在所选有限个生成元的该坐标上，故当所有坐标充分大时 $M_\gamma=0$，可取空和。否则将各 $(1-T_k)^{-a_k}$ 展开，足够大时有
$$
[M_\gamma]=\sum_\eta m_\eta\prod_{k=1}^s
 \binom{\gamma_k-\eta_k+a_k-1}{a_k-1}.
$$
每个单变量平移二项式多项式是 $\binom{u+b}{b}$、$0\le b<a_k$ 的整线性组合（用 Pascal 恒等式平移，或用整数有限差分和单位三角基变换）。展开乘积即可把项写成所给 $B_{\mathbf b}(\gamma)$，每个 $b_i$ 非负且小于 $a_i$，系数有限支撑。

---
