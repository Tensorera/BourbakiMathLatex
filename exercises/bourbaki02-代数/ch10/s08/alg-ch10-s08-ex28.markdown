## 题面

¶ 设 G 是一个群。称 G 的上同调维数，记作 dc(G)，为 $\mathbf{Z}^{(G)}$ -模 Z 的投射维数。若 $n$ 是一个整数，则我们有 dc(G) $\leqslant n$ 当且仅当 H $^{q}$ (G, M)=0 （对每个 $\mathbf{Z}^{(G)}$ -模 M 和每个 $q > n$ ）。

a) 证明有 $\mathrm{da}_{\mathbf{Z}}(\mathbf{Z}^{(G)}) = \mathrm{dc}(G)$ （利用第 196 页习题 26 和习题 27，d)）。

b) 若 G 是一个不约化为单位元的自由群，则 dc(G) = 1。

c) 设 H 是 G 的子群；证明不等式 dc(H) ≤ dc(G)。若 dc(G) &lt; ∞ 且 H 在 G 中具有有限指数，证明 dc(H) = dc(G)（证明当 q = dc(G) 时，第 191 页习题 14 中的同态

$$
t ^ {q}: \mathrm{H} ^ {q} (\mathrm{H}, \mathrm{M}) \rightarrow \mathrm{H} ^ {q} (\mathrm{G}, \mathrm{M})
$$

是满射）。

d) 证明一个不约化为单位元的有限群的上同调维数是无穷。由此推出，若 dc(G) &lt; ∞，则 G 中除单位元外的每个元素都有无穷阶（此时称 G 是无挠的）。

e) 若 G 是无挠的且 H 是 G 中有限指数的子群，证明 dc(H) = dc(G)。（若 (P, p) 是 $\mathbf{Z}^{(H)}$ -模 Z 的一个投射分解，且若 (G : H) = n，则在分次 $\mathbf{Z}^{(H)}$ -模 $\mathbf{T}_{\mathbf{Z}}^{n}(\mathbf{P})$ 上定义一个 $\mathbf{Z}^{(G)}$ -复形结构，使得 $(\mathbf{T}_{\mathbf{Z}}^{n}(\mathbf{P}), p^{\otimes n})$ 是 $\mathbf{Z}^{(G)}$ -模 Z 的一个投射分解。）

f) 若 H 是 G 的正规子群，证明我们有

$$
\mathrm{dc} (\mathbf {G}) \leqslant \mathrm{dc} (\mathbf {H}) + \mathrm{dc} (\mathbf {G} / \mathbf {H}).
$$

## 解答

**a)** 置 $A=\mathbb Z[G]$，令 $\rho(g)=g\otimes(g^{-1})^\circ$。它通过对角子群把 $A$ 嵌入 $A^e\simeq\mathbb Z[G\times G]$，故 $A^e$ 是自由右 $A$-模。乘法的左模商是对角子群陪集的自由阿贝尔群，与 $A^e\otimes_A\mathbb Z$ 一致。由习题 26 的第一个等式得到 $\operatorname{da}_{\mathbb Z}A=\operatorname{dp}_A\mathbb Z=\operatorname{dc}(G)$。

**b)** 设 $G$ 的一组自由生成元为 $S$。Cayley 图的顶点为 $G$，定向边为 $g\to gs$（$s\in S$），由约化词的唯一性可知这是树。其增广胞腔链给出
$$
0\to\bigoplus_{s\in S} \mathbb Z[G]\xrightarrow{d}\mathbb Z[G]
\to\mathbb Z\to0,\qquad d(e_s)=s-1 .
$$
树连通、无回路，所以正合，得 $\operatorname{dc}(G)\le1$。取任意 $s\in S$，对平凡模 $\mathbb Z$，按该生成元计指数和给出非零群同态 $G\to\mathbb Z$，即一次上同调的非零类，故等号成立。

**c)** $\mathbb Z[G]$ 限制到 $H$ 时自由，故限制左投射分解得到 $\operatorname{dc}(H)\le\operatorname{dc}(G)$。设 $q=\operatorname{dc}(G)<\infty$ 且指数有限。对任意 $G$-模 $M$ 有满射
$$
\mathbb Z[G]\otimes_{\mathbb Z[H]}M\longrightarrow M,\qquad g\otimes m\longmapsto gm.
$$
对其短正合列用 Ext，因 $H^{q+1}(G,-)=0$，得到从诱导模系数的 $q$ 次上同调到 $H^q(G,M)$ 的满射。有限指数下诱导同余诱导，经 Shapiro 同构该映射正是转移 $t^q$：在零次，$H$-不变量 $m$ 对应的诱导模 $G$-不变量为 $\sum_{gH}g\otimes m$，满射送为 $\sum_{gH}gm$；高次由同一变换导出。选 $M$ 使 $H^q(G,M)\ne0$，可得 $\operatorname{dc}(H)\ge q$。

**d)** 对阶为素数 $p$ 的循环群，令 $s$ 为生成元，$N=1+s+\cdots+s^{p-1}$。平凡模的自由分解交替乘以 $s-1,N$，由比较群基坐标，二者各自的像为对方的核，因而正合。对平凡系数 $\mathbb Z/p$ 取 Hom，微分全零，故每次上同调非零。任非平凡有限群含一个这样的子群，应用 c) 的第一个不等式得无穷维。特别地，有限上同调维数的群没有非平凡有限阶元素。

**e)** 只须处理 $d=\operatorname{dc}(H)<\infty$ 的情形。取长 $d$ 的投射 $H$-分解 $P$，令 $T=G/H$ 为有限左陪集集，选代表 $r_t$。对每个 $t$ 取一份 $P$，将这些复形在 $\mathbb Z$ 上张量成总复形 $C$。定义 $g\in G$ 把第 $t$ 因子移到第 $gt$ 因子，并在上面作用 $h(g,t)=r_{gt}^{-1}gr_t\in H$，再按齐次次数用 Koszul 符号对因子重排。恒等式 $h(gg',t)=h(g,g't)h(g',t)$ 保证为群作用；符号化重排与张量微分交换。增广为各增广之张量。各 $P_i$ 在 $\mathbb Z$ 上自由，且增广分解在 $\mathbb Z$ 上逐项分裂，故 $C$ 正合地分解 $\mathbb Z$。

每个链项是投射 $G$-模。先逐次数将 $P_i$ 补为自由 $H$-模 $F_i$。在每个因子使用同一组分裂嵌入和收缩，它们与上述 $G$-作用交换。故只须检查自由情形的链项。其张量基由齐次的自由 $H$-坐标及各坐标中的群元素组成，$G$ 连同符号置换此基。若 $g$ 固定某个基元而忽略符号，取 $m>0$ 使 $g^m$ 在有限集 $T$ 上恒等，则每个 $r_t^{-1}g^m r_t$ 都固定相应自由 $H$-基元，必为单位元。于是 $g^m=1$，无挠性给出 $g=1$。每个无符号轨道因此自由；选一基代表并取它的所有实际 $G$-平移作为带符号的基，所得轨道模同构于 $\mathbb Z[G]$。这给出长至多 $d[G:H]$ 的投射分解，所以 $\operatorname{dc}(G)$ 有限，由 c) 得二者相等。

**f)** 置 $Q=G/H$。不变元函子分解为先取 $H$-不变量、再取 $Q$-不变量。限制到 $H$ 保存内射性，因为诱导正合；取 $H$-不变量也把内射 $G$-模送到内射 $Q$-模，因为它右伴随于正合的膨胀。故有复合导出函子谱序列
$$
H^i(Q,H^j(H,M))\Longrightarrow H^{i+j}(G,M).
$$
若两项上同调维数均有限，$i+j>\operatorname{dc}(H)+\operatorname{dc}(Q)$ 时左端各项都为零，得到结论；若有一项无穷，不等式直接成立。

---
