## 题面

设 $\mathfrak{B}$ 是群 $\mathbf{G}$ 上的一个滤子，满足公理 $(\mathrm{GV}_{\mathbf{I}})$ 与 $(\mathrm{GV}_{\mathbf{II}})$ 。

a) 存在唯一的拓扑 $\mathfrak{C}_s$ （相应地，$\mathfrak{C}_d$ ），它定义在 $\mathbf{G}$ 上，使得对每个 $a \in \mathbf{G}$ ，$a$ 关于 $\mathfrak{C}_s$ （相应地，$\mathfrak{C}_d$ ）的邻域滤子是 $a$ . $\mathfrak{B}$ （相应地，$\mathfrak{B}$ . $a$ ）。

设 $\mathbf{G}_s$ （相应地，$\mathbf{G}_d$ ）是通过给 $\mathbf{G}$ 赋以拓扑 $\mathcal{C}_s$ （相应地，$\mathcal{C}_d$ ）所得到的拓扑空间。对每个 $a \in \mathbf{G}$ ，左平移 $x \to ax$ （相应地，右平移 $x \to xa$ ）是 $\mathbf{G}_s$ 到 $\mathbf{G}_s$ 中（相应地，$\mathbf{G}_d$ 到 $\mathbf{G}_d$ 中）的连续映射。对称 $x \to x^{-1}$ 是 $\mathbf{G}_s$ 到 $\mathbf{G}_d$ 中以及 $\mathbf{G}_d$ 到 $\mathbf{G}_s$ 中的连续映射。

b) 下面的条件等价：1) V 满足 $(\mathrm{GV}_{\mathrm{III}})$ ；

2) 对每个 $a \in G, x \to xa$ 是 $G_{s}$ 到 $G_{s}$ 中的连续映射；

3) $x \to x^{-1}$ 是 $G_{s}$ 到 $G_{s}$ 中的连续映射。

$^{*}c)$ 设 $G$ 是群 $\mathbf{GL}(2, \mathbf{Q}_p)$ （即 $2 \times 2$ 方阵在 $p$ 进域 $\mathbf{Q}_p$ 上所成的群）。对每个整数 $n > 0$ ，设 $H_n$ 是形如 $I + p^n U$ 的矩阵组成的集合，其中 $U$ 是一个 $2 \times 2$ 矩阵，其元素是 $p$ 进整数。试证诸 $H_n$ 是 $G$ 的子群，且它们的交仅由单位元组成。推断：若 $\mathfrak{B}$ 是以诸 $H_n$ 为基的滤子，则相应的拓扑 $T_s$ 与 $T_d$ （在 $G$ 上）是豪斯多夫的。试证这些拓扑是不同的。*

## 解答

**a)** 由 $(\mathrm{GV}_{\mathrm I})$、$(\mathrm{GV}_{\mathrm{II}})$，取 $WW^{-1}$ 可缩入每个给定滤子成员，故每个成员含 $e$。给定 $V\in\mathfrak B$，取 $WW\subset V$。若 $x\in aW$，则 $xW\subset aV$，所以左滤子族满足邻域系统第四公理。给定右滤子时同理，$x\in Wa$ 蕴含 $Wx\subset Va$。因此两拓扑存在且唯一。同侧平移搬运对应滤子，故连续。取逆把 $aV$ 变为 $V^{-1}a^{-1}$、把 $Va$ 变为 $a^{-1}V^{-1}$，又保持 $\mathfrak B$，故在两种拓扑之间双向连续。

**b)** 共轭保持 $\mathfrak B$ 当且仅当 $a\mathfrak B=\mathfrak B a$ 对各 $a$ 成立，此即两拓扑相等；由 a) 等价于取逆为 $G_s$ 的同胚，而取逆是对合，所以也等价于 3)。若共轭条件成立，右平移是 $G_s$ 的同胚。反过来若每个右平移在 $G_s$ 连续，则因逆平移也连续，两者都是同胚；与左平移复合得共轭为同胚，故得到共轭条件。

**c)** 矩阵 $I+p^nU$ 模 $p$ 等于 $I$，或用幂级数求逆，说明其逆仍在 $H_n$。乘法公式表明闭合，$\bigcap_n H_n=\{I\}$ 因各矩阵元的 $p$-进赋值分离。左（右）陪集给出相应拓扑的邻域基。任何两不同矩阵可在某层用不交左（右）陪集分开，所以两拓扑均 Hausdorff。

英文原版末句要求它们不同，但题给的例子实际上使它们相等。对固定 $g\in\mathrm{GL}_2(\mathbb Q_p)$，$g$ 与 $g^{-1}$ 的矩阵元有固定的 $p$-进分母界，故存在 $c\ge0$，使 $gH_{n+c}g^{-1}\subset H_n$ 对各 $n$ 成立；对 $g^{-1}$ 同样。这正是共轭条件，故由 b) 两拓扑相等。若想得到确实不同的例子，可改用子群 $\{\begin{psmallmatrix}1&a\\0&1\end{psmallmatrix}:a\in p^n\mathbb Z_p\}$。它们的交仍为 $\{I\}$，但交换两个坐标的矩阵将它们共轭到下三角子群，后者不包含任何原滤子基本成员，故共轭条件失效，两种拓扑不同。

---
