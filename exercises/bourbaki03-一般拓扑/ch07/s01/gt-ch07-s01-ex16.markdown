## 题面

¶ 设 G 是 $\mathbf{R}^n$ 的一个子群，它包含一个紧连通子集 K，使得由 K 生成的仿射线性簇的维数是 $p$ 。证明 G 包含一个维数为 $p$ 的向量子空间。[对 $n$ 用归纳法证明，并利用第六章 § 1 的习题 10 c)。]

$\mathbb{J}$ 17) 设 $\mathbf{E}$ 是乘积 $(\mathbf{Q}_p)^n$ ：它由 $n$ 个都等于域 $\mathbf{Q}_p$ （$p$ 进数域）的因子组成（第三章，§ 6，习题 23），赋有由诸因子 $\mathbf{Q}_p$ 的加法拓扑结构的乘积所成的拓扑群结构，以及它的 $n$ 维向量空间结构（在域 $\mathbf{Q}_p$ 上）。若 $v$ 表示加法 $p$ 进赋值（在 $\mathbf{Q}_p$ 上），则令 $|x|_p = p^{-v_p(x)}$ ，其中 $x \neq 0$ 属于 $\mathbf{Q}_p$ ，并令 $|o|_p = 0$ ；又令 $||x|| = \sup |x_i|_p$ （对一切 $x = (x_i)_{1 \leqslant i \leqslant n} \in \mathbf{E}$ ）（参看第九章，§ 3，第 2 号与第 3 号）。

a) 子集 $\mathbf{A}$ （$\mathbf{E}$ 的）是相对紧的，当且仅当

$$
\sup _ {\mathbf {x} \in \mathbf {A}} | | \mathbf {x} | | <   + \infty .
$$

[注意 $v_{p}$ 是 $\mathbf{Q}_p$ 到 $\mathbf{Z}$ （带离散拓扑）中的连续映射。]

b) 若 $\mathbf{G}$ 是 $\mathbf{E}$ 的一个闭子群，则 $\mathbf{G}$ 是环 $\mathbf{Z}_p$ （$p$ 进整数环）上的一个拓扑模（若 $\boldsymbol{x} \in \mathbf{G}$ ，则有 $n\boldsymbol{x} \in \mathbf{G}$ （对一切 $n \in \mathbf{Z}$ ），而 $\mathbf{Z}$ 在 $\mathbf{Z}_p$ 中稠密）。

c) 若 K 是 E 的一个紧子群，则存在 E 的 $m \leqslant n$ 个点 $a_{i}$ （ $i \leqslant i \leqslant m$ ）组成的一个自由系，使得 K 是 m 个群 $Z_{p}.a_{i}$ 的直和。[利用 a) 证明：若 $(\boldsymbol{e}_{j})_{1 \leqslant j \leqslant n}$ 是 E 的标准基，则存在一个整数 $k \in Z$ ，使得 K 包含在 n 个群 $Z_{p}.p^{k}\boldsymbol{e}_{j}$ 的直和中；然后应用主理想环上的模的理论。]

d) 若 G 是 E 的一个闭（但非紧）子群，则 G 包含一个一维向量子空间，即 $Q_{p} \cdot a$ ，其中 $a \neq 0$ 。[设 C 是由所有点 $x \in E$ （满足 $\|x\| = 1$ ）组成的 E 的紧子集；证明 $G \cap C$ 包含一个点列 $(\boldsymbol{x}_{r})_{r \in \mathbb{N}}$ ，使得 $p^{-r}x_{r} \in G$ ，并取 a 为该序列的一个聚点。]

e) 设 G 是 E 的一个闭子群，V 是包含在 G 中的最大向量子空间，W 是与 V 互补的一个向量子空间；证明 $W \cap G$ 是紧的，并且 G 是 V 与 $W \cap G$ 的直和（按第 2 号定理 2 的方式论证）。

$f)$ 给定一个子群 $\mathbf{G}$ （$\mathbf{E}$ 的），用 $\mathbf{G}^*$ 表示所有 $\boldsymbol{u} = (u_i) \in \mathbf{E}$ 中使得

$$
(u | x) = \sum_ {i = 1} ^ {n} u _ {i} x _ {i}
$$

属于 $\mathbf{Z}_p$ （对所有 $x = (x_i) \in \mathbf{G}$ ）者所成的集。证明 $\mathbf{G}^*$ 在 $\mathbf{E}$ 中是闭的，$(\overline{\mathbf{G}})^* = \mathbf{G}^*$ ，并且 $(\mathbf{G}^*)^* = \overline{\mathbf{G}}$ 。

g) 对 E 的闭子群，叙述并证明习题 2 至 8（包括 8 在内）的类似命题。特别地，形如

$$
(\mathbf {Q} _ {p}) ^ {r} \times (\mathbf {Q} _ {p} / \mathbf {Z} _ {p}) ^ {s} \times (\mathbf {Z} _ {p}) ^ {t} \times \mathbf {F}
$$

（其中 F 是有限个 p 幂阶循环群的乘积）的群的每个闭子群和每个豪斯多夫商群都是同样形式的群。

## 解答

将 $K$ 平移一个自己的点，使其仿射跨度经过原点，再把环境限制在该实向量跨度 $E$ 中。平移不改变 $K$ 包含于 $G$ 的事实。于是只需证维数 $p$ 的情形下，$K$ 张成 $E$ 时 $G\cap E=E$。对 $p$ 归纳。$p=0$ 显然；$p=1$ 时 $K$ 是含非退化区间的实线连通集，$K-K$ 含原点的一个区间，任意向量的足够小整数分数都属于它，故 $G$ 包含整条线。

若 $p\ge2$，取两个不同的 $K$ 点，再平移使一个为原点，选含二者的向量超平面 $H\subset E$。由第 VI 章 §1 第 10(c) 题，$(K-K)\cap H$ 有非单点连通子集，取闭包即得非单点紧连通集（$K-K$ 紧闭）。对 $G\cap H$ 用归纳假设，得其中含某条向量直线 $L$。再取商 $E/L$：$K$ 的像仍紧连通，且仿射张成 $E/L$，其维数为 $p-1$。归纳给出 $G\cap E$ 的像是整个商。既含核 $L$ 又满射到商，遂有 $G\cap E=E$。这给出所需维数 $p$ 的向量子空间。

---
