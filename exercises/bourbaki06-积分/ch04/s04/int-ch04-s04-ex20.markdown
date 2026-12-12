## 题面

设 X, Y 是两个仿紧的局部紧空间。在空间 $\mathcal{C}'(X; \mathbf{C})$ 与 $\mathcal{C}'(Y; \mathbf{C})$ 上赋以紧收敛拓扑。

**a)** 试证：当在 $\mathcal{C}^{\prime}(X\times Y;\mathbf{C})$ 上赋以紧收敛拓扑时，映射 $(\mu,\nu)\mapsto\mu\otimes\nu$ 是 $(\mathfrak{S},\mathfrak{T})$ -亚连续的，其中 S 表示 $\mathcal{C}^{\prime}(X;\mathbf{C})$ 的有界子集所成之集，T 表示 $\mathcal{C}^{\prime}(Y;\mathbf{C})$ 的有界子集所成之集（利用习题 18 b)）。

**b)** 试证：当 X 与 Y 无穷远处可数且在 $\mathcal{C}^{\prime}(X\times Y;C)$ 上赋以紧收敛拓扑时，映射 $(\mu,\nu)\mapsto\mu\otimes\nu$ 连续。（受 Ch. III, §4 习题 3 的证明启发，在 X（相应地 Y）中引入从属于一个局部有限开覆盖的连续单位分解，按 TVS, II, §4, 习题 9 a) 的方式论证。）

**c)** 若 X 是离散的，空间 $\mathcal{C}^{\prime}(X;\mathbf{C})$ 可等同于直和空间 $\mathbf{C}^{(X)}$（赋以最细局部凸拓扑）。由此给出一个例子：X 与 Y 都是离散的，X 不可数，且映射 $(\mu,\nu)\mapsto\mu\otimes\nu$ 当 $\mathcal{C}^{\prime}(X\times Y;\mathbf{C})$ 赋以淡拓扑时不连续（参见 TVS, II, §4, 习题 9 b)）。

## 解答

对紧函数族 $D\subset C_k(X\times Y)$，记 $p_D(\xi)=\sup_{F\in D}|\xi(F)|$。

**a)** 固定 $X$ 侧有界测度族 $H$。由习题 18 b)，支集同在紧集 $K$ 且全变差统一有界。将它们视为 $C(K)$ 对偶的有界球内元素，该球在弱星拓扑下紧。映射
\[
(F,\lambda)\longmapsto\bigl[y\longmapsto\lambda(F(\cdot,y)|_K)\bigr]
\]
从 $D$ 与此球的乘积到 $C_k(Y)$ 连续。事实上在紧 $L\subset Y$ 上，$F$ 的变化用 $K\times L$ 上的一致误差及统一范数界估计；固定 $F$ 时，$\{F(\cdot,y)|_K:y\in L\}$ 在 $C(K)$ 中范数紧，弱星收敛加统一范数界在这样的紧集上一致（取有限函数网）。故所得像集 $D_Y$ 紧。对所有 $\mu\in H$ 有 $p_D(\mu\otimes\nu)\le p_{D_Y}(\nu)$，控制对第二变量的一致连续性。交换两边得对第一变量的同样结论，故有题给亚连续性。

**b)** 取两空间上可数局部有限的单位分解 $(\phi_i)_{i\ge1}$、$(\psi_j)_{j\ge1}$，各有紧支集，且这些支集在相应空间中分别有局部有限的紧邻域 $K_i^+,L_j^+$。可由一个内部嵌套的紧集穷尽，取相对紧的开环带与略大的开环带，再对前者取从属的单位分解。

先对每对 $(i,j)$ 处理紧族 $D_{ij}=\{\phi_i(x)\psi_j(y)F(x,y):F\in D\}$，它在上确界范数下紧（只需测试 $\operatorname{supp}\phi_i\times\operatorname{supp}\psi_j$）。其所有 $x$ 切片组成一个支集在 $\operatorname{supp}\phi_i$ 的上确界范数紧族，因为只需让 $y$ 在紧集 $\operatorname{supp}\psi_j$ 中变化，再添零函数。$y$ 切片亦然。对这样的 $x$ 切片族，可用范数至多一、值域为有限维且支集在 $K_i^+$ 的取样算子 $P_r$ 逼近恒等，误差 $\le2^{-4r}$。具体地，取等于一于 $\operatorname{supp}\phi_i$、支集在 $K_i^+$ 的非负截断 $\chi\le1$，用紧性及切片族在 $\operatorname{supp}\chi$ 上的等度连续性，选有限组变化量足够小的开邻域与其中的样点 $x_\ell$。取从属的非负连续系数 $\chi_\ell$ 之和为 $\chi$。算子 $P_rf=\sum_\ell\chi_\ell f(x_\ell)$ 近似 $\chi f=f$ 于该切片族，且范数至多一。对 $y$ 侧以同样方式选 $Q_s$，支集在 $L_j^+$。

令 $P_0=Q_0=0$、$\Delta P_r=P_r-P_{r-1}$、$\Delta Q_s=Q_s-Q_{s-1}$。因两个方向的取样算子交换且差算子范数至多二，存在常数 $C$（依赖该对及 $D$），使对 $G\in D_{ij}$，
\[
\|(\Delta P_r\otimes\Delta Q_s)G\|_\infty\le C\,2^{-4\max(r,s)}.
\]
这是先用一个方向的逼近误差、再乘另一方向范数所得的两个界的较小者；当某个指标为一时可将常数放大以包含零级误差。双重和的一致极限是 $G$，因为矩形部分和为 $(P_r\otimes Q_s)G$，而两方向误差都趋零。

令 $E_r$、$H_s$ 分别为差算子的有限维值域。取 $A_{ij}$ 为 $\{0\}$ 与各 $E_r$ 中半径 $2^{-r}$ 的闭范数球的并，$B_{ij}$ 用 $H_s$ 与半径 $2^{-s}$ 定义。这两集合在上确界范数下紧，因为各球有限维紧且半径趋零。对 $w=(\Delta P_r\otimes\Delta Q_s)G$，其 $x$ 切片在 $E_r$，对 $\mu$ 积分后所得函数在 $H_s$，故
\[
|(\mu\otimes\nu)(w)|\le
2^{r+s}p_{A_{ij}}(\mu)p_{B_{ij}}(\nu)\|w\|_\infty.
\]
将上列可和界求和，得到常数 $C_{ij}$ 使 $p_{D_{ij}}(\mu\otimes\nu)\le C_{ij}p_{A_{ij}}(\mu)p_{B_{ij}}(\nu)$。

现在选正数 $a_{ij},b_{ij}$，使 $C_{ij}/(a_{ij}b_{ij})\le2^{-i-j}$，并在 $i\le j$ 时先取 $a_{ij}\sup_{u\in A_{ij}}\|u\|_\infty\le2^{-j}$，在 $i>j$ 时先取 $b_{ij}\sup_{v\in B_{ij}}\|v\|_\infty\le2^{-i}$，另一系数总可取大。$A=\{0\}\cup\bigcup_{i,j}a_{ij}A_{ij}$ 在 $C_k(X)$ 中紧：任给零邻域，只测试有限个紧集，因 $K_i^+$ 局部有限，只有有限个 $i$ 的支集会遇到这些紧集；对每个这种 $i$，当 $j$ 大时所取范数界使整个 $a_{ij}A_{ij}$ 落在该邻域。故除有限个紧块外全在任给零邻域，得到紧性。同理 $B=\{0\}\cup\bigcup_{i,j}b_{ij}B_{ij}$ 紧。对各自紧支集的 $\mu,\nu$，单位分解在这些支集上只出现有限项。将局部界相加得
\[
p_D(\mu\otimes\nu)\le \sum_{i,j}2^{-i-j}p_A(\mu)p_B(\nu).
\]
这对每个输出定义半范数成立，证明联合连续。

**c)** 离散时 $C_k(X)=\mathbb C^X$ 取乘积拓扑，其对偶由有限支撑系数组成。对任意非负权 $w:X\to[0,\infty[$，乘积紧集 $\prod_x\{|f(x)|\le w(x)\}$ 所给半范数为 $\sum_x w(x)|\mu_x|$。每个半范数都被此类之一控制（取 $w(x)$ 为该半范数在点质量上的值），故紧收敛给出最细局部凸拓扑。

但若输出确按第 III 章定义赋予淡拓扑，题求反例不存在：离散 $X\times Y$ 的每个 $C_c$ 测试仅涉及有限坐标，而张量在坐标 $(x,y)$ 上为 $\mu_x\nu_y$，显然联合连续。若改用全部 $C(X\times Y)$ 作测试的弱拓扑，则有下述反例，也说明输出取紧收敛时不能任意去掉可数性。取离散 $X=\mathbb N^{\mathbb N}$、$Y=\mathbb N$，以函数 $F(x,n)=x(n)$ 作单个测试。给定任两零邻域，分别选 $a_x,b_n>0$ 使 $a_x\varepsilon_x,b_n\varepsilon_n$ 在各自邻域内。取一个 $x$ 使 $x(n)\ge n/b_n$ 对每个 $n$ 成立。则其张量在测试 $F$ 上的值 $a_xb_nx(n)\ge a_xn$ 无界，故关于该弱拓扑不连续。

---
