## 题面

**a)** 设 G、H 是两个自反 Banach 空间，满足 $\mathbf{R}^{(\mathbf{N})} \subset \mathbf{G} \subset \mathbf{H} \subset \mathbf{R}^{\mathbf{N}}$ （* 例如 $\mathbf{G} = \ell^{r}(\mathbf{N})$ 且 $\mathbf{H} = \ell^{p}(\mathbf{N})$ ，其中 $1 < r < p < +\infty$ ）。取 $\mathbf{A} = \mathbf{N} \times \mathbf{N}$ ，$\mathbf{P} = \mathbf{H}^{(\mathbf{N})}$ （拓扑直和），$\mathbf{P}' = \mathbf{H}'^{\mathbf{N}}$ ，$\mathbf{Q} = \mathbf{G}^{\mathbf{N}}$ ，$\mathbf{Q}' = \mathbf{G}'^{(\mathbf{N})}$ ，$\mathbf{E} = \mathbf{G}^{(\mathbf{N})}$ ，$\mathbf{E}' = \mathbf{G}'^{\mathbf{N}}$ ，证明：exerc. 9, a) 的条件满足；$\mathbf{E}'$ 是一个自反 Fréchet 空间，且 E、F、F' 都是自反 Fréchet 空间的严格归纳极限（从而是完备且自反的）。

**b)** 由 a) 与 exerc. 9 出发，构造具有下列性质的例子：

$\alpha)$ 自反 Fréchet 空间的严格归纳极限的一个商空间，它既非拟完备亦非半自反。

β) 自反 Fréchet 空间的严格归纳极限的一个闭子空间，它不是自反的，且其对偶不是完备的。

$\gamma)$ 自反 Fréchet 空间的严格归纳极限 $\mathbf{E}_n$ 的一个向量子空间，它不是闭的（从而不是桶型的），但它与每个子空间 $\mathbf{E}_n$ 的交都是闭的。

δ) 自反 Fréchet 空间的严格归纳极限的对偶的一个非闭子空间，它与每个弱紧子集的交都是弱紧的（参见 IV, 第 25 页, 推论 2）。

## 解答

**(a)** 为使题给各对偶确实由坐标配对给出，取明确的例子 $G=\ell^2(\mathbb N)$、$H=\ell^4(\mathbb N)$。以下论证也适用于具有这些配对性质且 $G\subsetneq H$ 连续稠密包含的情形。若允许 $G=H$，题中 $P'+Q'\ne E'$ 不成立，故须排除这一情形。

逐行可见 $P\cap Q=G^{(\mathbb N)}=E$。将 $H'$ 以限制嵌入 $G'$，则 $P'+Q'=H'^{\mathbb N}+G'^{(\mathbb N)}$，包含于 $E'=G'^{\mathbb N}$。该包含严格：取 $g'=(n^{-2/3})_{n\ge1}\in\ell^2\setminus\ell^{4/3}$，重复放在每一行，其族不可能从 $H'^{\mathbb N}$ 经修改有限行得到。$E'$ 为可数个自反 Banach 空间的乘积，故自反 Fréchet，并与 $E$ 的自然配对给 Mackey 拓扑。$E$、$F=P\times Q$、$F'=P'\times Q'$ 分别按直和方向截取有限行，均为自反 Fréchet 阶段的严格归纳极限。相应拓扑确实由阶段限制给出：例如 $P_n\times Q$ 上连续的半范数，对整个 $P\times Q$ 可先分解为 $P$ 分量与 $Q$ 分量，而前者由直和泛性质、后者已连续。这些空间的完备性由严格归纳极限定理给出，自反性由 §2 第 7、8 题的正向结论得到。

**(b)** 令 $M=u(E)$ 为闭对角子空间，$N=P'+Q'$，并取上述重复行族作为 $x'\in E'\setminus N$。对 $M$ 的有界集，其 $P$ 投影有界故只涉及有限行，且由 $Q$ 投影知这些行在 $G$ 的范数下有界。故其拉回恰是 $E$ 的有界集，满足第 9 题 (c) 的补充条件。

$\alpha)$ 取 $F'/M^\circ$，拓扑取 Mackey（亦即自反 $F'$ 的强拓扑）的商。由第 9 题 (b)，它不半完备，故不拟完备；半自反空间拟完备，所以也不半自反。

$\beta)$ 取 $M\subset F$。其连续对偶识别为 $N$，又由刚才的有界集比较，$M'_b$ 的拓扑正是 $E'_b=G'^{\mathbb N}$ 在 $N$ 上的限制，故由真稠密性不完备。$M$ 本身并非桶型：在对角向量上 $x\mapsto\sup_i\|x_i\|_G$ 是有限的下半连续半范数，但任一有限组诱导邻域在充分后的一行上只能控制一个 $H$ 范数，不能控制 $G$ 范数（例中取前 $m$ 个坐标为一）。所以它的单位球为桶但不是零邻域，$M$ 不自反。

$\gamma)$ 取 $L=\ker v\subset M\subset F$，按第 9 题 (c) 非闭。对阶段 $F_n=P_n\times Q$，$M\cap F_n$ 只涉及前 $n$ 行，$v$ 在这里为有限个 $G'$ 元素的和，故连续。因此 $L\cap F_n$ 闭。若 $L$ 桶型，由第三章 §4 第 13 题 (b)，它是这些阶段交的严格归纳极限。它们都是完备 Fréchet 空间，故 $L$ 完备，从而在 $F$ 中闭，矛盾。

$\delta)$ 由于 $F'$ 自反且其强对偶就是 $F$，可将同一个 $L$ 放在严格归纳极限 $F'$ 的对偶中。它非弱闭，而它与每个弱紧集的交由第 9 题 (c) 弱闭，因而弱紧。

---
