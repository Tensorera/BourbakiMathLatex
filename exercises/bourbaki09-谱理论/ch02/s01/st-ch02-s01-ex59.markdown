## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

设 $n \geqslant 1$ 为整数，并为 $R^{n}$ 配备 Euclid 范数。我们用 $\mu$ 表示 $R^{n}$ 上的 Lebesgue 测度。

设 r > 0。$R^{n}$ 中半径为 r 的球堆积是指由 $R^{n}$ 的两两不相交的子集组成的一个集合 P，使得每个 $S \in P$ 都是半径为 r 的闭球。我们称 P 是周期的，如果存在一个格 $\Lambda \subset R^{n}$，使得 $S + h \in P$ 对所有 $S \in P$ 以及每个 $h \in \Lambda$ 都成立。

设 $A _{P}$ 为 P 的诸元素之并。它是一个可测集。我们称 P 的密度为实数

$$
\Delta (\mathcal {P}) = \limsup _ {\mathrm{R} \to + \infty} \frac {\mu (\mathrm{A} _ {\mathcal {P}} \cap \mathrm{B} _ {\mathrm{R}})}{\mu (\mathrm{B} _ {\mathrm{R}})}
$$

其中 $B_{R}$ 是 $R^{n}$ 中半径为 R 的闭球。我们记 $\Delta_{n} = \sup_{\mathcal{P}} \Delta(\mathcal{P})$。a) 我们有

$$
\Delta_ {n} = \sup _ {\mathcal {P} \text {   periodic }} \Delta (\mathcal {P}).
$$

**b)** 设 P 为一个周期的球堆积，它在格 $\Lambda$ 下不变。设 $C \subset R^{n}$ 为诸球 $S \in P$ 的中心模 $\Lambda$ 的一个代表集。我们有

$$
\Delta (\mathcal {P}) = \mu (\mathrm{B} _ {1}) \frac {r ^ {n} \operatorname{Card} (\mathrm{C})}{\mathrm{V} (\Lambda)}
$$

其中 V(Λ) 是 Λ 的余体积。

**c)** 设 $a > 0$ 为一个实数。设 $f: \mathbf{R}^{n} \to \mathbf{R}$ 为一个 Schwartz 函数，使得

**(i)** 我们有 $f(x) \leqslant 0 \text{ 若 } \|x\| \geqslant 2a$；

**(ii)** $f$ 的 Fourier 变换取实值且为正，并满足 $\widehat{f}(0)>0$。

则我们有

$$
\Delta_ {n} \leqslant \mu (\mathrm{B} _ {1}) a ^ {n} \frac {f (0)}{\widehat {f} (0)}.
$$

（只需考虑半径为 $a$ 的周期球堆积；设 $\mathcal{P}$ 为其中之一，并设 $\Lambda$ 与 $C \subset \mathbf{R}^n$ 如上一问题中那样；利用 Poisson 公式证明

$$
\sum_ {(c, d) \in \mathrm{C} ^ {2}} \sum_ {n \in \Lambda} f (d - c + n) = \frac {1}{\mathrm{V} (\Lambda)} \sum_ {h \in \Lambda^ {*}} \left| \sum_ {c \in \mathrm{C}} e ^ {2 i \pi c \cdot h} \right| ^ {2} \widehat {f} (h),
$$

其中 $\Lambda^{*}$ 是相伴的格，然后得出结论。）

## 解答

**a)** 固定一堆积和 $\varepsilon>0$。以边长 $L\gg r/\varepsilon$ 的立方体划分空间，在沿密度上极限选取的很大球中，只舍去与球面相交的立方体（它们的总体积是 $O_L(R^{n-1})$）。对球内各完整立方体求平均，可找到一个立方体，其被堆积占据的比例至少 $\Delta(\mathcal P)-\varepsilon$。只保留处于此立方体内部且距边界正距离的完整球；未保留的球在立方体中的部分都落到厚度 $2r$ 的边界层（也可用稍厚的层），损失比例为 $O_n(r/L)$。以该立方体平铺周期复制剩余球。球全在各胞内部，所以即使要求闭球也互不相交。周期堆积的密度由每胞比例给出，见 b)。令 $\varepsilon\downarrow0$ 得所需。

**b)** 取基本平行多面体 $D$，体积 $\mathrm V(\Lambda)$。对每个代表中心的球，把它按 $D+\lambda$ 分块平移回 $D$；全体片段合计在一胞中贡献 $\mu(B_1)r^n$。把诸代表相加得每胞占据量。半径 $R$ 的大球内，整胞以外的边界胞体积 $O(R^{n-1})$。故比例极限为每胞占据量除以胞体积。

**c)** 半径选择由缩放不改密度。按 a)、b) 只需考虑半径 $a$ 且代表中心集 $C$ 非空的周期堆积。对每个差 $d-c$ 用格上的 Poisson 公式，求和后得到题中的等式，所有和由 Schwartz 衰减绝对收敛。左边只有 $d=c$、格元为 $0$ 的项可能正，其余中心距离至少 $2a$，故左边至多 $|C|f(0)$。右边由非负性至少为 $|C|^2\widehat f(0)/\mathrm V(\Lambda)$。两界结合 b) 即得所求，这也证明只需要求 $\widehat f\ge0$。

---
