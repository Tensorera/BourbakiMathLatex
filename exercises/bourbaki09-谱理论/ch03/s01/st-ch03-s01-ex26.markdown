## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

设 E 和 F 是巴拿赫空间，u 是从 E 到 F 的一个连续线性映射。

**a)** 证明下列条件等价：

**(i)** 映射 u 是紧的；

**(ii)** 存在一个序列 $(x_n')_n$（在 E 的强对偶 $\mathrm{E}'$ 中趋于 0），满足 $\| u(x)\| \leqslant \sup |\langle x,x_n' \rangle|$ 对所有 $x \in \mathrm{E}$ 成立；

**(iii)** 存在巴拿赫空间 $c_{0}$ 的一个闭子空间 L 以及紧线性映射 $f: E \to L$ 和 $g: L \to F$，使得 $u = g \circ f$（若 u 是紧的，对 F 的单位球的极集在 $^{t}u$ 下的像应用 EVT, IV, p. 24 的推论 1。在假设 (ii) 下，设 $(\lambda_{n})$ 是 $c_{0}$ 的一个元素，使得序列 $(\lambda_{n}^{-1}x_{n}^{\prime})$ 趋于 0；由 $f(x) = (\langle x, \lambda_{n}^{-1}x_{n}^{\prime} \rangle)_{n}$ 定义 f，并取 L 为 f 的像的闭包。）

**b)** 若 $u$ 是紧的，我们有 $\|u\| = \inf(\sup_n \|x_n'\|)$，其中下确界取遍满足 (ii) 的序列 $(x_n')$ 所成的集合，且 $\|u\| = \inf(\|f\|\|g\|)$ ，下确界取遍满足 (iii) 的条件的三元组 (L, $f,g$ ) 所成的集合。

## 解答

用如下紧集引理：若 Banach 空间中的紧集 $K$ 落在半径 $M$ 的球内，任给 $\eta>0$，可找到趋零的序列 $(\ell_n)$，使 $K$ 落在它的闭绝对凸包中，且 $\sup_n\|\ell_n\|\le M+\eta$。为证取正权 $\theta_j$，$\sum_{j\ge0}\theta_j=1$，且 $\theta_0$ 足够接近 $1$ 使 $M/\theta_0<M+\eta$。先取 $K$ 中的有限精细网 $A_0$，用闭球截取所有可能误差的并作为新的紧集。迭代选择其有限网 $A_j$，使第 $j$ 步所得误差球半径至多 $\theta_{j+1}2^{-j}\min(1,\eta)$。每个 $x\in K$ 因而可写为 $\sum_j a_j$，其中 $a_j\in A_j$，而 $a_j/\theta_j$ 从第二组起范数趋零。枚举这些有限组即可，因为 $x=\sum_j\theta_j(a_j/\theta_j)$。

**a)** 若 (i) 成立，由 Schauder 定理，$K=\overline{u^{\mathsf t}(B_{F'})}$ 是紧集，且 $\sup_{\ell\in K}|\ell(x)|=\|u(x)\|$。对该集用引理即得 (ii)。设 (ii) 成立，取 $0<\lambda_n\le1$ 且 $\lambda_n\to0$，使 $\|x_n'\|/\lambda_n\to0$。令 $f(x)=(x_n'(x)/\lambda_n)_n$，$L=\overline{f(E)}\subset c_0$。由系数范数趋零，$f$ 能在算子范数下由坐标截断逼近为到 $c_0$ 的有限秩算子，因此紧；把靶缩到闭子空间 $L$ 仍紧。由给定估计，$f(x)=0\Rightarrow u(x)=0$，故 $g(f(x))=u(x)$ 良定义，且
$$
\|g(y)\|\le\sup_n\lambda_n|y_n|\quad(y\in f(E)).
$$
这使 $g$ 连续延拓至 $L$。对 $L$ 的有界列取逐坐标收敛子列，由 $\lambda_n\to0$，该子列的差在右端加权范数下趋零，故 $g$ 的像列有范数收敛子列，说明 $g$ 紧。于是得 (iii)。最后两个紧算子的复合紧，故 (iii) 蕴含 (i)。

**b)** 任一 (ii) 的序列给出 $\|u\|\le\sup_n\|x_n'\|$；引理使这个上界可任意逼近 $\|u\|$。任一 (iii) 的分解给出 $\|u\|\le\|f\|\|g\|$。反向在 a) 的构造中已可使 $\|g\|\le1$，且可让 $\lambda_n=1$ 于有限的前缀，在其余处于 $\|x_n'\|$ 足够小时取例如 $\lambda_n=\sqrt{\|x_n'\|}$（零项任意取正数趋零）。于是 $\sup_n\|x_n'\|/\lambda_n$ 可保持在 $\|u\|+\eta$ 以内（零算子直接处理）。这正是 $\|f\|$，故第二个下确界也等于 $\|u\|$。

---
