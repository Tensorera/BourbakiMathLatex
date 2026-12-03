## 题面

(a) 设 E 是一个右 A-模。在加法群 $E^{r}$ （ $r \geqslant 1$ ）上定义一个外合成法则，以 $\mathbf{M}_{r}(\mathbf{A})$ 为算子集：对每个元素 $x = (x_{i})_{1 \leqslant i \leqslant r}$ （属于 $E^{r}$ ）和每个方阵 $P = (\alpha_{ij}) \in \mathbf{M}_{r}(\mathbf{A})$ ，用 x.P 记元素 $y = (y_{i})$ （属于 $E^{r}$ ），使得

$$
y _ {i} = \sum_ {j = 1} ^ {r} x _ {j} \alpha_ {j i} \quad (1 \leqslant i \leqslant r).
$$

该外合成法则与 $E^{r}$ 上的加法法则一起定义一个右 $\mathbf{M}_{r}(\mathbf{A})$ -模结构（在 $E^{r}$ 上）；把算子环限制为标量矩阵 $I.\alpha$ 所成的环，就重新得到 $E^{r}$ 上的积 A-模结构。证明：为使 A-模 E 有一个 r 个元素的生成系，必要且充分条件是 $\mathbf{M}_{r}(\mathbf{A})$ -模 $E^{r}$ 是单生成的。

(b) 设 $(x_{i})_{1\leqslant i\leqslant n}$ 是 E 的一个生成系，而 $(y_{j})_{1\leqslant j\leqslant m}$ 是 E 的一个元素族（相应地，E 的一个生成系）。设 $z, z', z''$ 是 $\mathbf{E}^{m + n}$ 的三个元素，使得 $z_{i} = x_{i}$ 对 $1\leqslant i\leqslant n$ , $z_{n + j} = 0$ 对 $1\leqslant j\leqslant m$ , $z_{i}' = x_{i}$ 对

$1 \leqslant i \leqslant n, z_{n+j}^{\prime} = y_{j}$ 对 $1 \leqslant j \leqslant n, z_{i}^{\prime \prime} = 0$ 对 $1 \leqslant i \leqslant n, z_{n+j}^{\prime \prime} = y_{j}$ 对 $1 \leqslant j \leqslant n$ 。证明存在两个可逆矩阵 $P, Q$ （属于 $\mathbf{M}_{n+m}(\mathbf{A})$ ），使得 $z' = z.P$ （相应地， $z'' = z.Q$ ）。

(c) 若 A 交换，则 $u_{P}: x \mapsto x \cdot P$ 是 A-模 $E^{r}$ 的一个自同态，且映射 $P \mapsto u_{P}$ 是环 $\mathbf{M}_{r}(\mathbf{A})$ 到环 $\operatorname{End}_{\mathbf{A}}(\mathbf{E}^{r})$ 的一个同态。若 E 是忠实 A-模，则该同态是单射。

## 解答

**(a)** 展开有限和可得 $(xP)Q=x(PQ)$，单位阵作用为恒等，且两个加法变量均满足分配律，故为右矩阵环模。标量矩阵 $\alpha I$ 的作用为逐坐标右乘 $\alpha$。对 $x=(x_1,\ldots,x_r)$，$xP$ 的各坐标可独立地取为 $x_1,\ldots,x_r$ 的任意右线性组合，因为它们使用 $P$ 的不同列。因此 $x$ 生成整个矩阵环模当且仅当这些坐标生成 $E$。

**(b)** 写行向量 $X=(x_i)$、$Y=(y_j)$，后一组索引是 $1\le j\le m$。取矩阵 $C$ 使 $Y=XC$。则

$$
P=\begin{pmatrix}I_n&C\\0&I_m\end{pmatrix}
$$

可逆且 $(X,0)P=(X,Y)$。若 $Y$ 也生成 $E$，取 $D$ 使 $X=YD$。再右乘 $\begin{pmatrix}I_n&0\\-D&I_m\end{pmatrix}$ 得 $(0,Y)$，故可取 $Q$ 为这两个可逆矩阵的积。

**(c)** 当 $A$ 交换，右乘 $P$ 的作用确是 $A$ 线性的。但按通常的复合顺序，$u_Q\circ u_P=u_{PQ}$，故 $P\mapsto u_P$ 是反同态，或等价地是从对偶环出发的同态。交换 $A$ 时可用转置改为同态 $P\mapsto u_{{}^t P}$。若 $u_P=0$，只取第 $j$ 个坐标非零即可推出每个 $\alpha_{ji}$ 消去 $E$。忠实性迫使 $P=0$，故上述两种对应均单射。

---
