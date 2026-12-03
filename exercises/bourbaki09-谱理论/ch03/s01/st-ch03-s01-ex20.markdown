## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

设 X、Y 是紧度量空间，T 是从 $\mathcal{C}(\mathrm{Y})$ 到 $\mathcal{C}(\mathrm{X})$ 的一个紧算子。

证明存在一个正测度 $\mu$（在 $X$ 上）以及一个可测映射 $N$（从 $X \times Y$ 到 $\mathbf{C}$），使得

**a)** 对每个 $y \in Y$ ，映射 $\mathrm{N}_{y} \colon x \mapsto \mathrm{N}(x, y)$ 是从 $X$ 到 $\mathbf{C}$ 的 $\mu$ -可积映射；

**b)** 映射 $y \mapsto N_{y}$ 是从 Y 到 $\mathcal{L}^{1}(X, \mu)$ 的连续映射；

**c)** 对每个 $f \in \mathcal{C}(\mathrm{X})$ 和每个 $y \in \mathrm{Y}$ ，我们有

$$
\mathrm{T} f (y) = \int_ {\mathrm{X}} \mathrm{N} (x, y) f (x) d \mu (x).
$$

## 解答

印本开头的源靶与 c) 不一致。按 c) 的类型设 $T:C(X)\to C(Y)$；若沿用开头，交换 $X,Y$ 即得相应结论。

对 $y\in Y$，由 Riesz 表示定理，存在有限复测度 $\nu_y$ 使 $(Tf)(y)=\int f\,d\nu_y$。紧性保证 $T$ 对单位球的像等度连续（取有限一致范数网即可）。于是
$$
\|\nu_y-\nu_z\|=\sup_{\|f\|_\infty\le1}|(Tf)(y)-(Tf)(z)|\longrightarrow0
\quad(z\to y).
$$
选 $Y$ 中可数稠密族 $(y_j)$，置 $\mu=\sum_{j\ge1}2^{-j}(1+\|\nu_{y_j}\|)^{-1}|\nu_{y_j}|$。各 $\nu_{y_j}\ll\mu$，由全变差收敛，所有 $\nu_y$ 亦绝对连续。记 $h_y=d\nu_y/d\mu$，则 $\|h_y-h_z\|_1=\|\nu_y-\nu_z\|$，故 $y\mapsto h_y$ 连续。

为取得联合可测代表，利用 $Y$ 紧，取有限开覆盖及从属连续分割，构造 $h^{(n)}(x,y)=\sum_j\phi_{n,j}(y)h_{y_{n,j}}(x)$，选每个密度的可测代表，并使 $\sup_y\|h^{(n)}(\cdot,y)-h_y\|_1\le2^{-n}$。该核联合可测，且对每个 $y$，差的绝对值级数 $\sum_n|h^{(n+1)}(\cdot,y)-h^{(n)}(\cdot,y)|$ 在 $L^1(\mu)$ 可积。令 $N(x,y)$ 为该序列的极限，在极限不存在处置零。它联合可测且对每个 $y$ 代表 $h_y$，这即同时证明三条性质。

---
