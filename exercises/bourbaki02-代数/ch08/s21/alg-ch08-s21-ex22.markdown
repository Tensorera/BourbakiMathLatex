## 题面

¶ 设 n 是一个自然数。用 $\mathcal{S}_{n}$ 表示和为 n 的严格正整数的递减有限序列所成的集合。设 $\mathbf{p} = (p_{i})_{1 \leqslant i \leqslant d}$ 是 $\mathcal{S}_{n}$ 的一个元素。对 $1 \leqslant i \leqslant d$，用 $P_{i}$ 表示满足 $p_{1} + \cdots + p_{i-1} < r \leqslant p_{1} + \cdots + p_{i}$ 的整数 r 所成的集合；对 $1 \leqslant j \leqslant p_{1}$，用 $P_{j}'$ 表示形如 $p_{1} + \cdots + p_{i-1} + j$（其中 $1 \leqslant i \leqslant d$ 且 $p_{i} \geqslant j$）的整数所成的集合。子集 $P_{i}$ 一方面、子集 $P_{j}'$ 另一方面，构成 N 中区间 [1, n] 的一个分拆。

（我们常用一个图来表示这一情形，该图称为杨图：在下面的例子中，我们有 n = 9 与 $\mathbf{p} = (4, 2, 2, 1)$。集合 $P_{i}$ 由第 i 行的元素组成，而 $P_{j}^{\prime}$ 由第 j 列的元素组成。）

1

2

3

4

5

6

7

8

9

设 $\mathcal{P}$（相应地，$\mathcal{P}'$）是 $\mathfrak{S}_n$ 中由这样的置换 $\sigma$ 组成的子群：$\sigma(\mathrm{P}_i) \subset \mathrm{P}_i$（对每个 $i$）且（相应地）$\sigma(\mathrm{P}_j') \subset \mathrm{P}_j'$（对每个 $j$）。

a) 证明我们有 $\mathcal{P} \cap \mathcal{P}' = \{1\}$。

b) 设 $\sigma \in \mathfrak{S}_n$。证明：若 $\mathrm{Card}(\mathrm{P}_i \cap \sigma(\mathrm{P}_j')) \leqslant 1$（对每个 $i$ 与每个 $j$），则 $\sigma$ 属于 $\mathcal{PP}'$。由此推出，若 $\sigma \notin \mathcal{PP}'$，则子群 $\mathcal{P} \cap \sigma \mathcal{P}'\sigma^{-1}$ 包含一个对换。

c) 在群代数 $\mathbf{Z}[\mathfrak{S}_n]$ 中，令

$$
a _ {\mathbf {p}} = \sum_ {\sigma \in \mathcal {P}} e _ {\sigma}, b _ {\mathbf {p}} = \sum_ {\tau \in \mathcal {P} ^ {\prime}} \varepsilon (\tau) e _ {\tau}, c _ {\mathbf {p}} = a _ {\mathbf {p}} b _ {\mathbf {p}}.
$$

证明 $c_{p}$ 满足 $e_{\sigma}c_{p}e_{\sigma'}=\varepsilon(\sigma')c_{p}$（对每个 $\sigma\in \mathcal{P}$ 与每个 $\sigma'\in \mathcal{P}'$），并且具有这一性质的每个元素都属于 $Zc_{p}$（把这样一个元素写成 $\sum n_{\sigma}e_{\sigma}$，并由 b) 推出 $n_{\sigma}$ 为零（当 $\sigma\notin \mathcal{P}\mathcal{P}'$））。由此推出，对 $Z[\mathfrak{S}_n]$ 的每个元素 x，元素 $c_{p}xc_{p}$ 属于 $Zc_{p}$。

$d$ ) 用 A 表示 $\mathbf{Q}$-代数 $\mathbf{Q}[\mathfrak{S}_n]$。证明 A 的理想 $V_{\mathbf{p}} = Ac_{\mathbf{p}}$ 是一个绝对单的 A-模。（注意我们有 $c_{\mathbf{p}}V_{\mathbf{p}} \subset \mathbf{Q}c_{\mathbf{p}}$，由 $c$。）证明：若 $\mathfrak{a}$ 是一个真包含于 $V_{\mathbf{p}}$ 之中的左理想，则我们有 $c_{\mathbf{p}}\mathfrak{a} = 0$，从而 $\mathfrak{a}^2 = 0$，最终 $\mathfrak{a} = 0$。）

e) 证明我们有 $c_{\mathbf{p}}^{2} = (n!/[V_{\mathbf{p}} : \mathbf{Q}]) c_{\mathbf{p}}$（计算 A 的自同态 $x \mapsto xc_{p}$ 的迹）。

## 解答

这里“递减”指非增，允许同长的行。

a) 同时保持每个行集和列集，就保持它们至多一点的交，故固定每个方格。

b) 设 $m_{ij}=|P_i\cap\sigma(P_j')|\le1$。第一行的 $p_1$ 个元素必须分处 $p_1$ 个列集中，故它在每列恰取一项。去掉第一行，每列剩余长度为原列长减一（减到零则删），应用同一论证依次得 $m_{ij}=1$ 恰当第 $i$ 行原有第 $j$ 列。故可用一个行置换把所有 $\sigma(P_j')$ 同时送回 $P_j'$，所以 $\sigma\in\mathcal P\mathcal P'$。取逆否命题，若不在其中，有某交至少含两点，交换这两点的对换同时在 $\mathcal P$ 与 $\sigma\mathcal P'\sigma^{-1}$ 内。

c) 左乘行置换保持 $a_{\mathbf p}$，右乘列置换使 $b_{\mathbf p}$ 乘符号，故得所称作用式。设一个元素满足该式，其在 $\sigma\notin\mathcal P\mathcal P'$ 上的系数同时被 b) 的对换保持和变号，故为零。在 $\mathcal P\mathcal P'$ 上，a) 保证每个元素唯一写成行、列置换之积，其系数是单位群元系数乘列置换符号。因此它为 $c_{\mathbf p}$ 的整数倍。$c_{\mathbf p}xc_{\mathbf p}$ 具有该式，故为其倍数。

d) 同一计算在任意特征零扩域上给 $cVc\subseteq Kc$ 及 $cV\subseteq Kc$（其中 $V=Ac$，后者是 $cAc\subseteq Kc$）。若 $\mathfrak a$ 是 $V$ 的真左子模，$c\mathfrak a\subseteq\mathfrak a\cap Kc=0$，否则 $c$ 生成整个 $V$。因而 $V\mathfrak a=0$，特别 $\mathfrak a^2=0$。半单群代数的每个非零左理想作为直因子含非零幂等元，故 $\mathfrak a=0$。又 $c\ne0$（单位系数 $1$），所以绝对单。

e) 由 c) 写 $c^2=\lambda c$（$\lambda\in\mathbf Z$）。右乘 $c$ 在群元基的每个对角项均是 $c$ 的单位系数 $1$，故迹 $n!$。它的像是 $V$，在像上等于 $\lambda$ 倍恒等，在商上为零，所以迹也是 $\lambda\dim V$，得到公式，且 $\lambda\ne0$。

---
