## 题面

设 $\mathbf{F}$ 与 $\mathbf{G}$ 是处于分离对偶中的两个向量空间，$\mathbf{A}$ 是 $\mathbf{F}$ 的一个包含 0 的凸子集。对每个 $y \in \mathbf{G}$ ，令

$$
\mathrm{H} _ {\mathbf {A}} (y) = \sup _ {x \in \mathbf {A}} (- \langle x, y \rangle),
$$

于是 $0 \leqslant \mathrm{H}_{\mathbf{A}}(y) \leqslant +\infty$ ；我们称 $\mathrm{H}_{\mathbf{A}}$ 为 $\mathbf{A}$ 的支撑函数。

**a)** 证明：$\mathbf{H}_{\mathrm{A}}$ 是 $\mathbf{A}^{\circ}$ 的度规（II, 第 20 页）。

**b)** 如果 A 是弱紧的，那么对一切 $y \in \mathbf{G}$ ，方程为 $\langle x, y \rangle = \mathrm{H}_{\mathbf{A}}(y)$ 的超平面是 A 的一个支撑超平面。

**c)** $\mathbf{H}_{\mathrm{A}}$ 对拓扑 $\sigma (\mathbf{G},\mathbf{F})$ 而言有限且连续，其充要条件是 A 有限维且有界（在它所生成的有限维向量子空间中）。

$d$ ) 设 $\mathbf{A}_i(1\leqslant i\leqslant p)$ 是 F 中包含 0 的凸集，$\lambda_{i}$ 是 $\geqslant 0(1\leqslant i\leqslant p)$ 的实数；证明凸集 $\mathbf{A} = \sum_{i}\lambda_{i}\mathbf{A}_{i}$ 的支撑函数是 $\mathrm{H}_{\mathrm{A}} = \sum_{i}\lambda_{i}\mathrm{H}_{\mathrm{A}_{i}}$ 。如果 $y\in \mathbf{G}$ 使得

交集 $C_{i}$ （即 $A_{i}$ 与超平面 $\langle x, y \rangle = H_{A}(y)$ 之交）对 $1 \leqslant i \leqslant p$ 非空，证明 A 与方程为 $\langle x, y \rangle = H_{A}(y)$ 的超平面之交就是集合 $\sum \lambda_{i}C_{i}$ 。

**e)** 设 $\mathbf{A}$ 局部紧且不含任何直线。那么，由 $\{0\}$ 与诸 $y \neq 0$ （它们满足 $\mathrm{H}_{\mathrm{A}}(y) = +\infty$ ，$\mathrm{H}_{\mathrm{A}}(-y) \neq +\infty$ ）所成之集的并，是渐近锥 $\mathrm{C}_{\mathrm{A}}$ 的极锥（考察 $\mathbf{A}$ 是 $\{0\}$ 与一条半直线之凸包的情形）。

**f)** 设 F 有限维。证明：A 是抛物的（II, 第 67 页, 习题 17），其充要条件是 $H_{A}$ 是 G 到 $\overline{R}$ 中的一个连续映射（如果存在一条平行于 $C_{A}$ 的某条半直线且不与 A 相交的直线，注意存在一个分离该半直线与 A 的超平面）。

## 解答

采用本节极集约定 $A^\circ=\{y:\langle x,y\rangle\ge-1\ \forall x\in A\}$，所以 $H_A$ 为负配对的上确界。

**a)** 对 $t>0$，$y\in tA^\circ$ 等价于 $H_A(y)\le t$；对 $t$ 取下确界给出 Minkowski 泛函，包括 $+\infty$ 的情形。

**b)** 正确的超平面式为 $\langle x,y\rangle=-H_A(y)$，且须 $y\ne0$。确实弱紧性保证连续函数 $x\mapsto-\langle x,y\rangle$ 取得其最大值，所有 $A$ 点在所得水平的一侧。取 $A=[0,1]$、$y=-1$，题面正号给出的水平是 $1$，无接触点，所以不能保留正号。

**c)** 若 $H_A$ 有限并弱连续，存在有限组 $x_i\in F$ 决定的弱零邻域，在其上 $H_A$ 有界。令 $V=\operatorname{span}(x_i)$。对任何消去 $V$ 的 $y$，所有实倍 $ty$ 都在该邻域；齐次性迫使 $H_A(y)=H_A(-y)=0$，故 $y$ 消去 $A$。由对偶分离与线性代数，$A\subset V$；否则可取 $y$ 消去 $V$ 且不消去给定外点。在该有限维张成上选由 $G$ 限制得到的全部基坐标，$H_A$ 在其正、负方向皆有限，故各坐标在 $A$ 有界。反过来，有限维有界集的支撑函数对限制到该有限维空间的线性型范数是 Lipschitz 的，因为各被配对向量范数一致有界；该限制映射弱连续，故 $H_A$ 在 $\sigma(G,F)$ 上有限、连续。

**d)** 独立地对各项取上确界便得 $H_A=\sum_i\lambda_i H_{A_i}$，权重为零的项省略。若各个正权重指标的支承截面均非空，应以
$$
C_i=\{x\in A_i:\langle x,y\rangle=-H_{A_i}(y)\}
$$
为各项相应的截面；原题将各自的值写成了 $H_A(y)$ 且漏负号。和点达到自身支承水平，当且仅当每个正权重项达到各自上确界（各项差非负且总和为零），所以截面恰为 $\sum_i\lambda_i C_i$，零权项可忽略。

**e)** 原式不成立。取 $A=[0,\infty)\subset\mathbf R$，则 $C_A=A$ 且其极锥为 $[0,\infty)$，而题中所述集合是 $(-\infty,0]$。即使调换两个有限性条件，对非零紧凸 $A$ 仍得错误结论：此时 $C_A=\{0\}$、极锥为全对偶，而 $H_A$ 在全对偶有限。一个通常正确的关系是：对弱闭凸 $A$，令 $D=\{y:H_A(y)<\infty\}$，则
$$
C_A^\circ=\overline D^{\,\sigma(G,F)} .
$$
因为闭凸集由所有支承闭半空间的交给出，从该表示逐个沿方向平移可得 $C_A=D^\circ$：方向 $v$ 属渐近锥恰当且仅当 $\langle v,y\rangle\ge0$ 对所有 $y\in D$ 成立。再用锥的双极定理。

**f)** 若按字面要求在全 $G$ 上连续，$A=[0,\infty)$ 已反驳命题：它抛物，而 $H_A(y)=+\infty$ 对 $y<0$ 成立，$H_A(0)=0$，所以在零不连续。事实上在有限维，对非空闭凸 $A$，全空间连续等价于 $A$ 有界；若 $A$ 无界，其渐近锥含非零向量 $v$，选 $\langle v,y\rangle<0$，则 $H_A(ty)=+\infty$ 对所有 $t>0$，而有界情形由 c) 解决。

若将连续性限制在 $G\setminus\{0\}$，便得到抛物性的正确刻画。设 $A$ 抛物。若 $y\ne0$ 且 $H_A(y)<\infty$，则 $y$ 在每个非零渐近方向 $v$ 上严格正：非负性必有，若为零，挑选 $z$ 使 $\langle z,y\rangle<\inf_{a\in A}\langle a,y\rangle$，其 $v$ 射线不遇 $A$，矛盾。这使 $y\in\operatorname{int}C_A^\circ$，因为单位渐近方向构成紧集。反过来，对严格正于所有单位渐近方向的 $y$，$\langle x,y\rangle$ 在 $A$ 上有下界；否则取 $x_j\in A$，$\langle x_j,y\rangle\to-\infty$，固定 $a\in A$，归一化 $x_j-a$ 并取单位极限得一个配对非正的渐近方向，矛盾。因此 $H_A$ 在该内部是有限凸函数，故连续；在其余非零点值为 $+\infty$，作为连续线性函数的上确界已下半连续，便具有扩展实数意义下的连续性。

反之，若 $A$ 不抛物，存在一条方向 $v\in C_A\setminus\{0\}$ 的射线不遇 $A$，其整条直线亦不遇 $A$。沿 $\mathbf Rv$ 取商，$A$ 的投影是适当凸集，其闭包仍适当（有限维稠密凸集为全空间）。故可取一个非零线性型 $y$ 消去 $v$，且在 $A$ 上有下界，即 $H_A(y)<\infty$。扰动 $y$ 使它在 $v$ 上严格负，$H_A$ 立即变成 $+\infty$，所以在这个非零点不连续。

---
