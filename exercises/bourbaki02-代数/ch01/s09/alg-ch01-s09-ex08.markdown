## 题面

¶ 环 A 称为布尔环，如果它的每个元素都是幂等的（换句话说，如果 $x^2 = x$ 对所有 $x \in \mathbf{A}$ 成立）。

(a) 在集合 $\mathfrak{P}(\mathbf{E})$ （集合 $\mathbf{E}$ 的子集组成的集合）中，证明通过令 $\mathbf{AB} = \mathbf{A} \cap \mathbf{B}$ 与 $\mathbf{A} + \mathbf{B} = (\mathbf{A} \cap \mathbb{C}\mathbf{B}) \cup (\mathbf{B} \cap \mathbb{C}\mathbf{A})$ 定义了一个布尔环结构。这个环同构于环 $\mathbf{K}^{\mathrm{E}}$ ——$\mathbf{E}$ 到模 2 的整数环 $\mathbf{K} = \mathbf{Z}/(2)$ 中的映射所成的环（对每个子集 $\mathbf{X} \subset \mathbf{E}$ ，考虑其“特征函数” $\phi_{\mathbf{X}}$ ，满足 $\phi_{\mathbf{X}}(x) = 1$ （若 $x \in \mathbf{X}$），$\phi_{\mathbf{X}}(x) = 0$ （若 $x \notin \mathbf{X}$））。

(b) 每个布尔环 $\mathbf{A}$ 都是交换的，且满足 $x + x = 0$ （对 $x \in \mathbf{A}$）（把 $x + x$ 写成幂等元，然后把 $x + y$ 写成幂等元）。

(c) 如果布尔环 $\mathbf{A}$ 不含零因子，则它或者化为 0，或者同构于 $\mathbf{Z} / (2)$ （若 $x$ 与 $y$ 是 $\mathbf{A}$ 的任意两个元素，证明 $xy(x + y) = 0$）。由此推出，在布尔环中每个素理想都是极大理想。

(d) 在布尔环 A 中，每个理想 $a \neq A$ 都是包含 a 的素理想之交（应用习题 7(c)）。由此推出每个不可约理想都是极大理想（换句话说，在布尔环中，不可约理想、素理想与极大理想这三个概念是一致的）。

(e) 证明每个布尔环都同构于乘积环 $\mathbf{K}^{\mathbb{E}}$ 的一个子环，其中 $\mathbf{K} = \mathbf{Z}/(2)$ （利用 $(d)$）。

(f) 若 $p_{i}$ ( $1 \leqslant i \leqslant n$ ) 是布尔环 A 中 n 个互不相同的极大理想，且 $a = \bigcap_{1 \leqslant i \leqslant n} p_{i}$ ，证明商环 A/a 同构于乘积环 $K^{n}$ 。由此推出每个有限布尔环都具有形式 $K^{n}$ 。

(g) 在布尔环 A 中，关系 $xy = x$ 是一个序关系；若把它记作 $x \leqslant y$ ，证明 A 在此关系下是一个分配格（集合论，III，§ 1，习题 16），有最小元素 $\alpha$ ，且对每个有序元素对 $(x, y)$ （满足 $x \leqslant y$ ），存在一个元素 $d(x, y)$ ，使得 $\inf(x, d(x, y)) = \alpha$ , $\sup(x, d(x, y)) = y$ 。反之，若一个有序集 A 具有这三条性质，证明合成律 $xy = \inf(x, y)$ 与 $x + y = d(\sup(x, y), \inf(x, y))$ 在 A 上定义了一个布尔环结构。

## 解答

**(a)** 映射 $X\mapsto\mathbf 1_X$ 是从 $\mathfrak P(E)$ 到 $\mathbb F_2^E$ 的双射。逐点检验得 $\mathbf 1_{X\cap Y}=\mathbf 1_X\mathbf 1_Y$ 以及 $\mathbf 1_{X\triangle Y}=\mathbf 1_X+\mathbf 1_Y$。因此题给两种运算使幂集成为所求的布尔环。

**(b)** 由 $(2x)^2=2x$ 与 $x^2=x$ 得 $4x=2x$，故 $2x=0$。再展开 $(x+y)^2=x+y$，得 $xy+yx=0$。因负号与正号相同，$xy=yx$。

**(c)** 由交换律和幂等性得 $xy(x+y)=x^2y+xy^2=0$。若 $A$ 无零因子，则两个非零元 $x,y$ 必有 $x+y=0$，即 $x=y$。因此非零的 $A$ 只有 $0,1$ 两个元素，且同构于 $\mathbb F_2$。素理想的商环是非零无零因子布尔环，因而是域，所以该理想极大。

**(d)** 对任意 $x$ 及 $n\ge1$ 有 $x^n=x$，故每个真理想等于自身的根理想。习题 7(c) 说明它是所有包含它的素理想的交。若不可约真理想 $\mathfrak a$ 不是素理想，取 $x,y\notin\mathfrak a$ 而 $xy\in\mathfrak a$。在商环中，若 $z$ 同时属于 $(\bar x)$ 和 $(\bar y)$，则 $z=z\bar x=z\bar y=z\bar x\bar y=0$。故 $(\mathfrak a+(x))\cap(\mathfrak a+(y))=\mathfrak a$，与不可约性矛盾。结合 7(a) 和 (c)，三个概念一致。

**(e)** 取 $E$ 为 $A$ 的所有素理想，使用各商映射构造 $A\to\prod_{\mathfrak p\in E} A/\mathfrak p$。每个因子由 (c) 典范同构于 $\mathbb F_2$。核是所有素理想的交，由 (d) 等于 $0$。零环对应空积。

**(f)** 两个不同的极大理想之和是 $A$，由中国剩余定理得

$$
A/\bigcap_{i=1}^n\mathfrak p_i\simeq\prod_{i=1}^n A/\mathfrak p_i
\simeq\mathbb F_2^n.
$$

若 $A$ 有限，它的全部极大理想也只有有限多个，且交为 $0$，故取遍这些理想即得结论。

**(g)** 幂等性、交换性和结合性依次给出 $xy=x$ 所定义关系的自反性、反对称性和传递性。它的交、并与最小元分别为

$$
x\wedge y=xy,\qquad x\vee y=x+y+xy,\qquad \alpha=0.
$$

事实上，$xy$ 同时小于 $x,y$，任意共同下界 $z$ 都满足 $zxy=z$。而 $x+y+xy$ 乘以 $x$ 或 $y$ 分别得到 $x$ 或 $y$，且对任意共同上界 $z$，$(x+y+xy)z=x+y+xy$。从 $x(y+z+yz)=xy+xz+(xy)(xz)$ 得到交对并分配，因此格是分配格。若 $x\leq y$，取 $d(x,y)=x+y$，则 $xd(x,y)=0$ 且 $x\vee d(x,y)=y$。

反过来，题面写反了 $d$ 的两个参数。由定义，只能用 $x+y=d(x\wedge y,x\vee y)$。设 $0=\alpha$。相对补唯一，因为若 $b,c$ 都是 $a$ 在 $[0,u]$ 中的补，则

$$
b=b\wedge(a\vee c)=(b\wedge a)\vee(b\wedge c)=b\wedge c,
$$

同理 $c=b\wedge c$。为检验环等式，给涉及的有限多个元素 $x_1,\ldots,x_m$ 取共同上界 $u$。在 $[0,u]$ 中，对每个 $x_i$ 取其相对补。每个 $i$ 各选 $x_i$ 或其补，再将所得 $m$ 个元素取交。这样得出的非零块两两交为 $0$，且由分配律可知它们的并为 $u$，每个 $x_i$ 都是其中某些块的并。

这些块的子集与其并一一对应，因为将某个并和一块取交能判断该块是否出现。在这些并上，格交与格并对应块集的交与并，相对补对应集合差。故题给乘法与校正后的加法对应交与对称差。由 (a) 可检验任意有限个元素涉及的加法群、分配律、乘法等式及幂等性。

按本书定义，环须有 $1$。若格另有最大元，它就是上述乘法的单位元。反之，有单位元时每个 $x$ 都满足 $x\wedge1=x$，故必有最大元。题给的三条格性质本身只推出布尔伪环。例如无限集的有限子集格满足三条性质，却没有最大元。

---
