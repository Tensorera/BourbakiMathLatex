## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 E 为复希尔伯特空间。我们用 $\mathcal{T}_b$ （相应地 $\mathcal{T}_s$ 、 $\mathcal{T}_f$ ）表示 $\mathcal{L}(\mathrm{E})$ 的巴拿赫空间拓扑（相应地逐点收敛拓扑、由半范数 $u \mapsto \langle x \mid u(y) \rangle$ （对 $(x, y) \in \mathrm{E} \times \mathrm{E}$ ）定义的局部凸拓扑）。

**a)** 设 $\lambda_0\in \mathbf{C} - \mathbf{R}$ 。 $\mathcal{T}_b$ -预解拓扑（相应地 $\mathcal{T}_s$ -预解拓扑）是 $\mathcal{A}(\mathrm{E})$ 上使映射 $u\mapsto \mathrm{R}(u,\lambda_0)$ （从 $\mathcal{A}(\mathrm{E})$ 到 $\mathcal{L}(\mathrm{E})$ （赋有拓扑 $\mathcal{T}_b$ （相应地 $\mathcal{T}_s$ ）））连续的最粗拓扑。

**b)** $T_{f}$ -预解拓扑与 $T_{s}$ -预解拓扑重合。

**c)** 设 $X \subset \mathcal{L}(E)$ 为 E 的埃尔米特自同态组成的有界集。由 $T_{b}$ -预解拓扑（相应地 $T_{s}$ -预解拓扑）在 X 上诱导的拓扑，与由 $T_{b}$ （相应地 $T_{s}$ ）诱导的拓扑重合。

**d)** a) 中的性质对 $T_{f}$ -预解拓扑不成立。

**e)** 给出一个序列 $(u_{n})$ （由部分自伴算子组成，且对 $T_{b}$ -预解拓扑收敛）以及函数 $f \in \mathcal{C}_{b}(\mathbf{R})$ 的例子，使 $f(u_{n})$ 不收敛于 $f(u)$ （在 $\mathcal{L}(\mathrm{E})$ 中）。

$f$ 设 $(u_n)$ 为 E 上部分自伴算子的序列，$u$ 为 E 上的一个自伴部分算子。若存在 $\mathrm{E}_u$ 的稠密子空间 F（包含于 $\mathrm{dom}(u_n)$ ，对所有 $n$ ），使 $u_n(x)$ 收敛于 $u(x)$ （对所有 $x \in \mathrm{F}$ ），则 $(u_n)$ 收敛于 $u$ （对 $\mathcal{T}_s$ -预解拓扑）。

## 解答

记 $R_u(z)=(z-u)^{-1}$。对自伴算子有 $\|R_u(z)\|\le|\operatorname{Im}z|^{-1}$。

**(a)** 若一个网在固定 $\lambda_0$ 的预解算子按指定拓扑收敛到 $R_u(\lambda_0)$，对每个非实 $\lambda$ 用恒等式
$$
R_{u_i}(\lambda)-R_u(\lambda)=
[1+(\lambda_0-\lambda)R_{u_i}(\lambda)]
[R_{u_i}(\lambda_0)-R_u(\lambda_0)]
[1+(\lambda_0-\lambda)R_u(\lambda)] .
$$
首因子一致有界，末因子固定，所以中间因子的范数收敛或强收敛分别推出相应结论。反向由拓扑定义立即得到，故单点初始拓扑就是所述预解拓扑。

**(b, d)** 固定非实 $\lambda$，设 $R_{u_i}(\lambda)$ 弱收敛于 $R_u(\lambda)$。谱演算给出
$$
R_w(\lambda)^*R_w(\lambda)
=\frac{R_w(\lambda)^*-R_w(\lambda)}{2i\operatorname{Im}\lambda}.
$$
所以对每个 $x$，$\|R_{u_i}(\lambda)x\|^2\to\|R_u(\lambda)x\|^2$。配合弱收敛，得同一处的强收敛。因而弱预解拓扑与强预解拓扑相同，且实际上在单个非实点的弱收敛也足够。故 (d) 的否定断言不成立。这一推理要求弱极限为所考空间中某个自伴算子的预解算子，正是比较这些拓扑时的收敛条件。

**(c)** 对 $X$ 中一致有界的算子，$R_{u_i}-R_u=R_{u_i}(u_i-u)R_u$ 给出从算子收敛到预解收敛。反向用 $u_i-u=(\lambda-u_i)(R_{u_i}(\lambda)-R_u(\lambda))(\lambda-u)$，其中首因子一致有界、末因子固定，范数和强两种情形都成立。

**(e)** 在 $\ell^2(\mathbb N)$ 令 $ue_j=je_j$，并令 $u_n$ 只把第 $n$ 个本征值从 $n$ 改为 $n+1$。预解算子之差仅在第 $n$ 个坐标非零，其范数是 $|(\lambda-n-1)^{-1}-(\lambda-n)^{-1}|\to0$。但取 $f(x)=\cos(\pi x)$，则 $\|f(u_n)-f(u)\|=2$。

**(f)** 固定非实 $\lambda$。集合 $(\lambda-u)F$ 稠密，因为 $F$ 在图范数下稠密且 $\lambda-u$ 满射。对 $x\in F$，有 $R_{u_n}(\lambda)(\lambda-u)x-x=R_{u_n}(\lambda)(u_n-u)x\to0$。预解算子一致有界，因此收敛从该稠密集合延拓至全空间，最后用 (a)。

---
