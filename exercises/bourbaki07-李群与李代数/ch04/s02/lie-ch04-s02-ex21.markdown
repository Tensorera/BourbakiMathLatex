## 题面

**第 21 题**

令 A 为离散赋值环（《交换代数》第 VI 章，§3，第 6 项），m 为其极大理想，γ 为 m 的一个生成元，K 为 A 的分式域。令 G 为群 SL(2,K)，B 为 G 的子群，由矩阵 $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$ 组成，其中 $a, b, d \in A$ 且 $c \in m$（其中 ad - bc = 1）；令 N 为由属于 G 且每行每列恰有一个非零元素的矩阵组成的子群。

**a)** 证明 $\mathrm{T} = \mathrm{B} \cap \mathrm{N}$ 在 $\mathbb{N}$ 中正规，且 $\mathrm{W} = \mathrm{N} / \mathrm{T}$ 是由矩阵的类 $s$ 和 $s'$（分别为 $\left( \begin{array}{cc}0 & 1\\ -1 & 0 \end{array} \right)$ 和 $\left( \begin{array}{cc}0 & \gamma \\ -\gamma^{-1} & 0 \end{array} \right)$）生成的无限二面体群。

**b)** 证明 $(G, B, N, S)$（其中 $S = \{s, s'\}$）是一个 Tits 系统。

**c)** 令 $\mathbf{H} = \mathbf{SL}(2, \mathbf{A})$ 为 G 的子群，由系数属于 A 的矩阵组成。证明 $(\mathbf{H}, \mathbf{B} \cap \mathbf{H}, \mathbf{N}, \{s\})$ 是一个 Tits 系统。与习题 18 e) 比较。

**d)** 令 $\hat{\mathbf{A}}$ 为 $\mathbf{A}$ 的完备化，令 $\hat{\mathbf{G}},\hat{\mathbf{B}},\hat{\mathbf{N}},\hat{\mathbf{T}}$ 为如上定义但将 $\mathbf{A}$ 替换为 $\hat{\mathbf{A}}$ 得到的群。证明 $\mathbf{G}$ 到 $\hat{\mathbf{G}}$ 的嵌入定义了一个同构，将建筑 $\mathbf{I}$（与 $(\mathbf{G},\mathbf{B})$ 相关）映到建筑 $\hat{\mathbf{I}}$（与 $(\hat{\mathbf{G}},\hat{\mathbf{B}})$ 相关）（习题 10）。令 $(\mathbf{I},\mathfrak{U})$（分别为 $(\hat{\mathbf{I}},\hat{\mathfrak{U}})$）为与 $(\mathbf{G},\mathbf{B},\mathbf{N})$（分别为 $(\hat{\mathbf{G}},\hat{\mathbf{B}},\hat{\mathbf{N}})$）相关的结构建筑（习题 12）：证明 $j(\mathfrak{U})\subset \hat{\mathfrak{U}}$，但 $j(\mathfrak{U})\neq \hat{\mathfrak{U}}$（若 $\mathbf{A}\neq \hat{\mathbf{A}}$）（注意，公寓 $\hat{\mathfrak{U}}$（分别为 $\mathfrak{U}$）与 $\mathbf{T}$（分别为 $\hat{\mathbf{T}}$）在 $\mathbf{G}$（分别为 $\hat{\mathbf{G}}$）下的共轭子群一一对应）。

## 解答

设 $v(\gamma)=1$，剩余域为 $\kappa$。

**a)** $T$ 是 $\operatorname{diag}(u,u^{-1})$（$u\in A^\times$）所成的群。它由对角单项式矩阵中心化，并被反对角矩阵求逆，故在 $N$ 中正规。$N/T$ 是对角估值给出的 $\mathbf Z$ 与反对角对合构成的半直积，对合反转估值。所给 $s,s'$ 的乘积是估值 $\pm1$ 的生成平移，故它们生成无限二面体群。

**b)** 题面 $s'$ 的 $\gamma$ 应与 $\gamma^{-1}$ 对调，或者将 $B$ 改为上右角属于 $\mathfrak m$。对当前的 $B$，正确的第二简单元是
$$
s''=\begin{bmatrix}0&\gamma^{-1}\\-\gamma&0\end{bmatrix}\pmod T .
$$
说明如下。取树的顶点为 $K^2$ 中格的同伦伸缩类。两类相邻当且仅当可取代表使 $\gamma L\subsetneq L'\subsetneq L$。基本因子定理把任一顶点相对于基格化为 $A e_1+A\gamma^n e_2$（更换基格的 $A$-基，$n\ge0$）。对 $n>0$，邻格由 $L/\gamma L$ 的不同直线给出；取第二坐标线时该指数降为 $n-1$，其余时升为 $n+1$。因此图连通，且每个非基点只有一个向基点下降的邻点，故无环。每顶点有 $|\mathbf P^1(\kappa)|\ge3$ 条邻边。

以边为室，取公寓为一对不同 $K$-直线的框架格所成的双向路径。任意两边位于某个框架公寓，取连接它们的路径的外端点，对端点格作基本因子分解即可。共享一边的两个公寓有唯一保顶点型且固定该边的同构，它也固定交，因为交在树中是一段路径。这给出宽敞结构建筑。$\operatorname{SL}_2(K)$ 在带一条有型边的框架公寓上传递：先用 $\operatorname{GL}_2(K)$ 运输框架与该边，以格基行列式估值的奇偶定义顶点类型。保类型的变换其行列式估值为偶，乘标量使估值为零，再乘固定基边的对角单位以归一行列式。基边是 $L_0,L_1$，其中 $L_m=[A e_1+A\gamma^m e_2]$。它在 $\operatorname{SL}_2(K)$ 中的稳定子正是 $B$。标准公寓稳定子是 $N$，因为公寓的两个方向恢复两坐标线。$s$ 与 $s''$ 分别在 $L_0,L_1$ 反射，故习题 13 给所纠正的 Tits 系统。而原 $s'$ 在 $L_{-1}$ 反射，送基边到 $L_{-2},L_{-3}$，不是基边的邻反射。由习题 4 的内在简单标签唯一性，原三元组不能是 Tits 系统。

**c)** 须把 $N$ 换成 $N\cap H$，因为完整 $N$ 不包含于 $H$。化约 $H\to \operatorname{SL}_2(\kappa)$ 满射（初等矩阵可提升），$B$ 是上三角子群的原像，$N\cap H$ 映至剩余域的单项式群且满射。核在 $B$，故习题 2 将习题 18(e) 的秩一系统提升，得到 $(H,B,N\cap H,\{s\})$。

**d)** 在完成域上有相同格树。$\operatorname{SL}_2(K)$ 稠密于 $\operatorname{SL}_2(\hat K)$，可由初等矩阵生成及参数稠密得到。完成域的基边与两端稳定子均开，且和原群相交为原稳定子。因此在对应的室与两类顶点陪集上得到双射，保关联，故为建筑同构。每对 $K$-线给出一对 $\hat K$-线，故原公寓都被送到新公寓。反向若 $\alpha\in\hat A\setminus A$，则 $\alpha\notin K$；由 $\hat K(e_1+\alpha e_2)$ 与 $\hat K e_2$ 组成的框架不是从 $K$ 来的。框架可从公寓唯一恢复：对每一方向，将射线上格规范化为基格内且不含于其 $\gamma$ 倍的嵌套代表，取这些格的交再张成域直线。这可在标准框架中直接计算，再作基变换。因此上述新公寓不在像内。

---
