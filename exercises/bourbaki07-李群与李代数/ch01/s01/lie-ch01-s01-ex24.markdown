## 题面

**第 24 题** ¶

设 K 为一个（交换）域，具有（任意）特征 p，并设 $X_{i}, Y_{i}, Z_{i}$ 是 3n 个彼此不同的不定元；为简便起见，分别将系统 $(\mathrm{X}_{i})_{1 \leq i \leq n}, (\mathrm{Y}_{i})_{1 \leq i \leq n}, (\mathrm{Z}_{i})_{1 \leq i \leq n}$ 记为 x、y、z。令 $A_{x,y,z}$ 为系数在 K 中、关于 3n 个不定元 $X_{i}, Y_{i}, Z_{i}$ 的形式幂级数代数；将 $A_{x,y}$（分别为 $A_{x}$）记作 $A_{x,y,z}$ 的不含 z（分别不含 y、z）的幂级数所成的子代数。$A_{x,y,z}$（分别为 $A_{x,y}, A_{x}$）中的元素记为 $u(\mathbf{x}, \mathbf{y}, \mathbf{z})$（分别记为 $u(\mathbf{x}, \mathbf{y}), u(\mathbf{x})$）；

一组 $(u_{i}(\mathbf{x},\mathbf{y},\mathbf{z}))_{1\leqslant i\leqslant n}$ 由 $A_{x,y,z}$ 中的 n 个元素组成，记为 $u(\mathbf{x},\mathbf{y},\mathbf{z})$；对于只含三个系统 x、y、z 中一个或两个的形式幂级数，也采用类似记号。如果 $u(\mathbf{x},\mathbf{y},\mathbf{z})\in A_{x,y,z}$，且 $\mathbf{f}=(f_{i}),\mathbf{g}=(g_{i}),\mathbf{h}=(h_{i})$ 是由 $A_{x,y,z}$ 中没有常数项的 n 个形式幂级数组成的三个系统，则用 $u(\mathbf{f}(\mathbf{x},\mathbf{y},\mathbf{z}),\mathbf{g}(\mathbf{x},\mathbf{y},\mathbf{z}),\mathbf{h}(\mathbf{x},\mathbf{y},\mathbf{z}))$ 表示将 $f_{i}$ 代入 $X_{i}, g_{i}$、将 $Y_{i}, h_{i}$ 代入 $Z_{i}$、并按 $1\leqslant i\leqslant n$ 的范围在 u 中得到的形式幂级数。对于每个系统 $\alpha=(\alpha_{1},\ldots,\alpha_{n})$（它由 n 个满足 $\geqslant0$ 的整数构成），令 $x^{\alpha}$ 表示单项式 $X_{1}^{\alpha_{1}}\ldots X_{n}^{\alpha_{n}}$；$y^{\alpha}$ 和 $z^{\alpha}$ 的定义类似。令 $\varepsilon_{i}$ 表示这样的系统 $\alpha$，其满足 $\alpha_{j}=0$，条件为 $j\neq i, \alpha_{i}=1$。我们将系统 $(0,\ldots,0)$ 记为 e；它由 n 个 $A_{x,y,z}$ 中的元素组成。

**(a)** K 上的形式群律（或者滥用术语称 K 上的形式群）是维数为 n 的 $G = \mathbf{f}(\mathbf{x}, \mathbf{y})$ 中 n 个元素的系统 $A_{x,y}$，满足以下性质：(1) $\mathbf{f}(\mathbf{x}, \mathbf{f}(\mathbf{y}, \mathbf{z})) = \mathbf{f}(\mathbf{f}(\mathbf{x}, \mathbf{y}), \mathbf{z})$；(2) $\mathbf{f}(\mathbf{e}, \mathbf{y}) = \mathbf{y}$、$\mathbf{f}(\mathbf{x}, \mathbf{e}) = \mathbf{x}$。证明必有 $f_{i}(\mathbf{x}, \mathbf{y}) = \mathrm{X}_{i} + \mathrm{Y}_{i} + g_{i}(\mathbf{x}, \mathbf{y})$，其中 $g_{i}$ 只含次数 $\geqslant 2$ 的单项式，且每个单项式都至少含有一个 $X_{j}$ 和一个 $Y_{j}$。证明存在唯一一个由 $\mathbf{h}(\mathbf{x})$ 中 n 个元素组成的系统 $A_{x}$，使得 $\mathbf{f}(\mathbf{x}, \mathbf{h}(\mathbf{x})) = \mathbf{f}(\mathbf{h}(\mathbf{x}), \mathbf{x}) = \mathbf{e}$（《代数学》，第 IV 章第 5 节第 9 号命题 10）。若 $\mathbf{f}(\mathbf{y}, \mathbf{x}) = \mathbf{f}(\mathbf{x}, \mathbf{y})$，则称 G 为交换的。

**(b)** 对于所有 $u \in \mathbf{A}_{\mathbf{x}}$，令 $L_{\mathbf{y}}u$ 表示 $u(\mathbf{f}(\mathbf{y},\mathbf{x}))$ 中的元素 $\mathbf{A}_{\mathbf{x},\mathbf{y}}$。$\mathbf{A}_{\mathbf{x}}$ 的导子 D 可规范地延拓为 $\mathbf{A}_{\mathbf{x},\mathbf{y}}$ 的导子（同样记为 D，这里滥用记号），约定 $\mathrm{D}(\mathrm{Y}_i) = 0$ 对所有 $i$ 成立（《代数学》，第 IV 章第 5 节第 8 号命题 6）。若 $L_{\mathbf{y}}D = DL_{\mathbf{y}}$，则称 D 关于所讨论的形式群 G 左不变。记 $\mathrm{D}^{(\mathrm{e})}$ 为从 $\mathbf{A}_{\mathbf{x},\mathbf{y}}$ 到 $\mathbf{A}_{\mathbf{y}}$ 的线性映射，其定义为 $\mathrm{D}^{(\mathrm{e})}(u) = (\mathrm{D}u)(\mathbf{e},\mathbf{y})$；它将 $\mathbf{A}_{\mathbf{x}}$ 映入 K，并由其在 $\mathbf{A}_{\mathbf{x}}$ 上的限制确定。证明 D 左不变的充要条件是对所有 $v \in \mathbf{A}_{\mathbf{x}}$，都有 $\mathrm{D}^{(\mathrm{e})}(L_{\mathbf{y}}v) = (\mathrm{D}v)(\mathbf{y})$。

令 $D_{i}$ 为 $\partial/\partial X_{i}$ 上的导子 $A_{x}$（$1 \leqslant i \leqslant n$）；存在唯一一个左不变导子 $T_{i}$ 满足 $T_{i}^{(e)} = D_{i}^{(e)}$。证明 $T_{i}$ 在 K 上线性无关，并且每个左不变导子都是系数属于 K 的 $T_{i}$ 的线性组合。对于括号 [D, D'] 和 p-映射 $D \mapsto D^{p}$（当 p > 0 时），推出左不变导子所成的集合 g 是一个李代数（当 p > 0 时是李 p-代数），称为形式李群 G 的李代数。

**(c)** 证明，对每个形式幂级数 $u \in \mathbf{A}_{\mathbf{x}}$ :

$$
u (\mathbf {f} (\mathbf {x}, \mathbf {y})) = u (0) + \sum_ {i = 1} ^ {n} Y _ {i} T _ {i} u + o _ {2} (\mathbf {x}, \mathbf {y})\tag{1}
$$

其中级数 $o_{2}$中的所有单项式次数均为 $\geqslant2$，关于 $Y_{j}$。推出

$$
\begin{array}{r l} {u (\mathbf {f} (\mathbf {x}, \mathbf {f} (\mathbf {y}, \mathbf {z}))) = u (0) + \sum_ {i = 1} ^ {n} (\mathrm{Y} _ {i} + \mathrm{Z} _ {i}) \mathrm{T} _ {i} u} & \\ {+ \sum_ {i, j} \mathrm{Y} _ {i} \mathrm{Z} _ {j} ((\mathrm{T} _ {i} \mathrm{T} _ {j}) (u)) + o _ {3} (\mathbf {x}, \mathbf {y}, \mathbf {z})} & \end{array}\tag{2}
$$

其中级数 $o_{3}$中的所有单项式次数均为 $\geqslant3$，关于集合 $Y_{i}$ 和 $Z_{i}$。推出：

$$
u (\mathbf {f} (\mathbf {x}, \mathbf {y})) - u (\mathbf {f} (\mathbf {y}, \mathbf {x})) = \sum_ {i <   j} (X _ {i} Y _ {j} - X _ {j} Y _ {i}) ([ T _ {i}, T _ {j} ] ^ {(e)} (u)) + o _ {3} ^ {\prime} (\mathbf {x}, \mathbf {y})\tag{3}
$$

其中 $o_3'$中的所有项的总次数均为 $\geqslant 3$。证明，若 $G$ 是交换的，$g$ 是交换的。

**(d)** 设 G' 是另一个维数为 m 的形式群，其群律为 f'。 从 G 到 G' 的形式同态是一个系统 $\mathbf{F} = (\mathrm{F}_{j}(\mathbf{x}))_{1 \leqslant j \leqslant m}$，其元素属于 $\mathbf{A}_{\mathbf{x}}$，满足 $\mathbf{f}'(\mathbf{F}(\mathbf{x}), \mathbf{F}(\mathbf{y})) = \mathbf{F}(\mathbf{f}(\mathbf{x}, \mathbf{y}))$ 。对于每个左不变导子 $D \in g$ ，证明 $v \mapsto D(v \circ F)$ 是属于李代数 $g'$ 的左不变导子。 若记为 $\mathbf{F}^*(D)$ , $\mathbf{F}^*$  是同态（当 p > 0 时为 p-同态），从 g 到 $g'$ 。若 $(\mathrm{T}_{1})_{1 \leqslant i \leqslant n}, (\mathrm{T}'_{j})_{1 \leqslant j \leqslant m}$ 是 g 和 $g'$ 的基，满足 $T_{i}^{(e)} = D_{i}^{(e)}$，且 $T'_{j}{}^{(e)} = D'_{j}{}^{(e)}$ ，证明 $F^*$ 关于这些基的矩阵为矩阵 $(\partial F_{j}/\partial X_{i})_{0}$（$\partial F_{j}/\partial X_{i}$  的常数项；其中 i 是行的指标，j 是列的指标）。

## 解答

---
