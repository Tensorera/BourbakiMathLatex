## 题面

设 G 是一个有限图，$Q = (S, F, o, t)$ 是它的底箭图。我们给空间 $C^{S}$ 赋以唯一的埃尔米特空间结构，使其典范基标准正交。设 L: $C^{S} \to C^{S}$ 是由 $\mathrm{L}(u)(x) = \sum_{o(f)=x} (u(t(f)) - u(x))$（$x \in S$，$u \in C^{S}$）给出的映射。

**a)** 证明 $C^{S}$ 的自同态 L 是正的（EVT, V, p. 45, 定义 6）。

**b)** 证明 L 的核由在 G 的每个连通分支上为常值的函数 $u \in C^{S}$ 组成。

**c)** 设 $F_{1}$ 是 G 的一个定向。设 $E = (e_{s,f})$ 是如下给出的类型 $(\mathrm{S}, \mathrm{F}_{1})$ 的矩阵

$$
e _ {s, f} = \left\{ \begin{array}{l l} 1 & \text {if } o (f) = s \text {and } t (f) \neq s; \\ - 1 & \text {if } o (f) \neq s \text {and } t (f) = s; \\ 0 & \text {otherwise. } \end{array} \right.
$$

证明矩阵 $\Lambda$（即 L 在 $\mathbf{C}^{\mathrm{S}}$ 的典范基下的矩阵）由 $\Lambda = E\cdot {}^{t}E$ 给出。

$d)$ 设 G 连通且其顶点集非空；设 $x$ 是 G 的一个顶点，令 $\mathrm{S}' = \mathrm{S} - \{x\}$。设 T 是 F 的一个基数为 $\mathrm{Card}(\mathrm{S}')$ 的子集。证明 T 是 G（赋以定向 $\mathrm{F}_1$）的某个极大定向子树的箭集当且仅当矩阵 $E_{\mathrm{T}}'$（类型为 $(\mathrm{S}',\mathrm{T})$，由 $E$ 导出）的秩等于 $\mathrm{Card}(\mathrm{S}')$。由此推出矩阵 $A_{\mathrm{S}',\mathrm{S}'}$ 的行列式等于 G 的极大定向子树的个数。（利用 A, III, §8, p. 192 习题 6。）

**e)** 设 W 是 $\mathrm{Ker}(\mathrm{L})$ 的正交补。证明 W 是 $\mathbf{C}^{\mathrm{S}}$ 的一个在 W 下稳定的子空间，且 $\det (\mathrm{L}|_{\mathrm{W}})$ 等于图 G 的极大森林的个数（Kirchhoff 定理）。

## 解答

令 $D=-L$，即使用通常正号的图拉普拉斯。边 $(u,v)$ 选定向后给出列向量 $e_u-e_v$（环给零列），所以
$$
D=EE^{\mathsf t},\qquad
\langle D w,w\rangle=\sum_{\{u,v\}\text{ 为边}}|w(u)-w(v)|^2 .
$$
**a–c)** 因此 $D$ 正半定、$L$ 负半定，且题面 $\Lambda$ 实为 $-EE^{\mathsf t}$。一条两点边已反驳所写正号。核恰为在每个连通分支上常值的向量。

**d)** 选择列时 $T$ 应取自定向 $F_1$。若选的 $|S|-1$ 条边含环，则按环路方向给列加权 $\pm1$ 后求和为零；若不含环，则这样的森林有 $|S|-(|S|-1)=1$ 个分支，所以是生成树。对生成树，删掉指定根行后的关联矩阵行列式为 $\pm1$：逐步在非根叶子的那行只有一非零元，展开并删掉该叶。于是满秩恰对应生成树。Cauchy–Binet 给
$$
\det D_{S',S'}=\sum_{|T|=|S'|}|\det E'_T|^2,
$$
为树数。若取题面负号 $L$，系数须再乘 $(-1)^{|S|-1}$。

**e)** 自伴性使 $W$ 在 $L$ 下稳定。连通分支 $G_j$ 有 $n_j$ 个顶点、$\tau_j$ 棵生成树。对一分支，特征多项式 $\det(tI+D)$ 的 $t$ 的系数一方面等于全部非零特征值之积，另一方面等于 $n_j$ 个主余子式之和，即 $n_j\tau_j$（每个余子式用 (d)）。于是
$$
\det(D|_W)=\prod_j n_j\tau_j .
$$
极大森林数是 $\prod_j\tau_j$，题式缺少 $\prod_j n_j$；它的正号版本计数的是在每个分支另选一根的生成森林。对 $L$ 再乘 $(-1)^{\dim W}$。

---
