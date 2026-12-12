## 题面

设 X 是一个完全正则空间，$\beta X$ 是它的斯通–切赫紧化。

a) X 上的滤子 $\mathfrak{F}$ 称为完全正则滤子，如果 $\mathfrak{F}$ 有一个由开集组成的基 $\mathfrak{B}$ ，使得对每个集 $A \in \mathfrak{B}$ ，存在含于 A 的集 $B \in \mathfrak{B}$ ，以及一个连续映射 $f: X \to [0, 1]$ ，它在 B 上等于 0 、在 $\mathbb{C}A$ 上等于 1 。完全正则滤子称为极大的，如果不存在严格更细的完全正则滤子。证明：若 $\mathfrak{F}$ 是 E 上任一完全正则滤子，则存在一个比 $\mathfrak{F}$ 更细的极大完全正则滤子（用佐恩引理）。

b) 完全正则滤子 $\mathfrak{F}$ 是极大的，当且仅当：对 X 的每对开集 A, B ，其中 $B \subset A$ 且存在 X 到 $[0, 1]$ 中的连续映射在 B 上等于 0 、在 $\complement A$ 上等于 1 ，则或者 $A \in \mathfrak{F}$ ，或者 $A \notin \mathfrak{F}$ 而 $\mathfrak{F}$ 中有一个不与 B 相交的集（若 $\mathfrak{F}$ 的所有集都与 B 相交，考察由 $\mathfrak{F}$ 的诸集与诸集 $\overline{f}([0, a[)$ （其中 $a \in ]0, 1[$ ）生成的滤子）。

c) 证明每个极大完全正则滤子 $\mathfrak{F}$ 都是 $\mathbf{X}$ 上关于由 $\beta\mathbf{X}$ 的一致结构诱导的一致结构的柯西滤子[证明每个连续映射 $f: \mathbf{X} \to [\mathrm{0}, \mathrm{1}]$ 关于 $\mathfrak{F}$ 有极限（用反证法，并利用 $b)$ ）]。

$d)$ 两个不同的极大完全正则滤子 $\mathfrak{F},\mathfrak{F}^{\prime}$ 不能收敛到 $\beta\mathbf{X}$ 的同一点[注意，由 $b)$ ，存在开集 $\mathbf{A}\in\mathfrak{F}$ 与开集 $\mathbf{A}^{\prime}\in\mathfrak{F}^{\prime}$ ，使 $\mathbf{A}\cap\mathbf{A}^{\prime}=\varnothing$ ；然后利用公理 $(\mathrm{O}_{\mathbf{IV}})$ 进行反证]。

e) 任一点 $x_{0} \in \beta X$ 的邻域滤子在 X 上的迹是一个极大完全正则滤子 B （用反证法，并利用完全正则滤子的定义以及 $\beta X$ 中一点的邻域滤子的定义）。

## 解答

**a)** 将包含给定滤子的完全正则真滤子按细化排序。链的并是一个真滤子；将链中各完全正则基合并便得到它的完全正则基，因为任一基元素的所需函数已可在来源滤子中选取。由佐恩引理存在极大元。

**b)** 若 $\mathfrak F$ 极大，设每个成员都与 $B$ 相交，且 $f$ 如题。将 $\mathfrak F$ 加上 $\{f<a\}$（$0<a<1$）得到真滤子。它完全正则：取原基中的 $A_0$ 以及 $0<b<a$，在相应收缩 $B_0\subset A_0$ 上为零的原分离函数，与在 $\{f<b\}$ 上为零、在 $\{f\ge a\}$ 上为一的分段线性复合函数取最大，便分离 $B_0\cap\{f<b\}$ 与 $A_0\cap\{f<a\}$ 的余集。由极大性，$\{f<a\}\in\mathfrak F$，故 $A\in\mathfrak F$。反之，若严格更细的完全正则滤子 $\mathfrak F'$ 存在，可取其基元素 $A\notin\mathfrak F$，再取相应收缩 $B\in\mathfrak F'$。题给性质迫使 $\mathfrak F$ 有成员与 $B$ 不交，违背 $\mathfrak F'$ 为真滤子。

**c)** 给定连续 $f:X\to[0,1]$，将 $\mathfrak F$ 细化为一个超滤子 $\mathfrak D$。紧性给出 $f(\mathfrak D)$ 的极限 $l$。对 $l$ 的任一开邻域 $J$，取较小开邻域 $J'$ 及连续函数在 $J'$ 上为零、在 $[0,1]\setminus J$ 上为一。每个 $\mathfrak F$ 的成员都遇到 $f^{-1}(J')$，因为后者属于 $\mathfrak D$。由 b)，$f^{-1}(J)\in\mathfrak F$。故 $f(\mathfrak F)\to l$，每个坐标像都为柯西滤子。$\beta X$ 所诱导的一致结构由这些坐标生成，故 $\mathfrak F$ 是柯西滤子。

**d)** 从两个不同的极大滤子中选 $\mathfrak F$ 的完全正则基元素 $A\notin\mathfrak F'$（两者不能严格包含），再取其对应收缩 $B\in\mathfrak F$ 和分离函数 $f$。由 b)，$\mathfrak F'$ 有一个成员与 $B$ 不交。为直接分离两个极限，将同一性质用于开集 $A_1=\{f<2/3\}$、$B_1=\{f<1/3\}$：若 $A_1\in\mathfrak F'$ 则 $A\in\mathfrak F'$，矛盾。故 $\mathfrak F'$ 有一成员包含于 $\{f\ge1/3\}$，而 $f(B)=\{0\}$。$f$ 连续延拓到 $\beta X$，两极限的函数值分别为 $0$ 与至少 $1/3$，因而不同。

**e)** 给定 $p\in\beta X$，其邻域滤子在 $X$ 上的迹 $\mathfrak B_p$ 完全正则，借助紧 Hausdorff 空间中对邻域的连续函数收缩，并把函数限制于 $X$ 即可。假设 $(A,B,f)$ 如 b) 且 $A\notin\mathfrak B_p$，则 $p\in\overline{X\setminus A}^{\,\beta X}$，故 $f$ 的连续延拓在 $p$ 取值 $1$。$p$ 的邻域 $\{\bar f>1/2\}$ 的迹与 $B$ 不交。由 b)，$\mathfrak B_p$ 极大。

---
