## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

设 $E_{0}$ 是由函数 $f: N^{*} \times N^{*} \to C$ 组成的复向量空间。对 $k \in N^{*}$ ，设 $\alpha_{k} \in E_{0}$ 是满足下式的函数：

$$
\alpha_ {k} (n, m) = \left\{ \begin{array}{l l} m ^ {k} & \text { if } 1 \leqslant n \leqslant k - 1 \\ n ^ {k} & \text { if } n \geqslant k. \end{array} \right.
$$

设 E 是 $E_{0}$ 的由满足 $p_{k}(f)$ 对所有 $k \in N^{*}$ 有限的函数 f 组成的向量子空间，其中 $p_{k}$ 由

$$
p _ {k} (f) = \sum_ {n, m} \alpha_ {k} (n, m) | f (n, m) |.
$$

**a)** 赋以由范数 $(p_{k})_{k\in\mathbf{N}^{*}}$ 定义的拓扑的空间 E 是一个弗雷歇空间，也是一个蒙泰尔空间。它的对偶 E' 等同于 $E_{0}$ 中由满足下式的函数 g 组成的子空间：对至少一个 $k\geqslant1$ ，有

$$
\sup _ {m, n} \alpha_ {k} (m, n) ^ {- 1} | g (m, n) | <   + \infty
$$

（参见 EVT, IV, p. 63, 习题 8）。

**b)** 考虑由下式定义的线性映射 $u$，它把 E 映到 $\ell^1 (\mathbf{N}^*)$：

$$
u (f) = \left(\sum_ {n} f (n, m)\right) _ {m \in \mathbf {N} ^ {*}}.
$$

线性映射 u 是连续的。

**c)** 把 $\ell^{\infty}(\mathbf{N}^{*})$ 等同于 $\ell^{1}(\mathbf{N}^{*})$ 的对偶。$u$ 的转置是映射 $v\colon \ell^{\infty}(\mathbf{N}^{*})\to \mathrm{E}^{\prime}\subset \mathrm{E}_{0}$，由 $(x_{n})\mapsto f$ 确定，其中 $f(n,m) = x_{m}$ 对所有 $(n,m)\in \mathbf{N}^{*}\times \mathbf{N}^{*}$ 成立。

**d)** 映射 u 诱导一个同构 $\mathrm{E}/\mathrm{Ker}(u)\to\ell^{1}(\mathbf{N}^{*})$（参见出处同上）。

**e)** 映射 u 不是紧的。

**f)** u 的转置 v 对于在 $\ell^{\infty}(\mathbf{N}^{*})$ 的有界子集上收敛的拓扑是紧的。

**g)** 映射 v 是分离局部凸空间之间一个紧线性映射的例子，其转置不是紧的。

## 解答

采用题面 b) 的列求和，使之与 c) 一致。法文印本 b) 的行求和会使像中每个序列都满足 $\sum_{n\ge k}n^k|x_n|<\infty$ 对每个 $k$ 成立，因此并不满射到 $\ell^1$。

**a)** 各 $p_k$ 是完备的加权 $\ell^1$ 范数。共同 Cauchy 列在每个范数下有极限，由于坐标连续，这些极限逐坐标相同，故 $E$ 是 Fréchet 空间。虽然 $p_k$ 未必递增，对 $l>k$ 总有 $p_k\le l^k p_l$（分区比较权重），所以任何连续泛函受某个 $C p_k$ 控制。取单点函数的泛函值 $g(n,m)$，得到 $|g(n,m)|\le C\alpha_k(n,m)$；反向由 $\sum_{n,m}g(n,m)f(n,m)$ 给出连续泛函。有限支撑函数稠密，所以得到所称的对偶描述。

设 $B\subset E$ 有界。固定 $k$，对 $n\ge N>k$，$\alpha_k/\alpha_{k+1}=1/n$，故可用 $p_{k+1}$ 对 $B$ 一致控制此尾部。对有限个 $n<N$，取 $l>N,k$，则 $\alpha_l(n,m)=m^l$，而 $\alpha_k(n,m)$ 至多为 $m^k$ 或 $n^k$，故 $m$ 充分大时权比一致趋零。因此 $p_k$ 的尾部可一致地任意小。对序列逐坐标取收敛子列，由尾部估计知其在各 $p_k$ 下 Cauchy。故闭有界集紧，且 Fréchet 空间桶型，故 $E$ 是 Montel 空间。

**b)** $\|u(f)\|_{\ell^1}\le\sum_{n,m}|f(n,m)|\le p_1(f)$，故连续。

**c)** 用双线性配对，$\sum_m x_m\sum_n f(n,m)=\sum_{n,m}x_m f(n,m)$，绝对收敛，故得到所给的转置。

**d)** 给定 $x\in\ell^1$，选严格递增整数 $M_j$，使 $\sum_{m\ge M_j}|x_m|\le2^{-j^2}$。对 $M_j\le m<M_{j+1}$，将 $x_m$ 放在第 $m$ 列的第 $j$ 行，其余置零；有限个首列可放在第一行。对固定 $k$，$j<k$ 的块只涉及有限列，而 $j\ge k$ 的块在 $p_k$ 中贡献至多 $j^k2^{-j^2}$。故得到 $f\in E$ 且 $u(f)=x$。由开映射定理，这个 Fréchet 空间的连续满射给出所求拓扑同构。

**e)** 若 $u$ 紧，则某个零邻域的像相对紧；由 d) 它是 $\ell^1$ 的零邻域，迫使无限维 Banach 空间 $\ell^1$ 局部紧，矛盾。

**f)** $\ell^\infty$ 闭单位球以逐坐标拓扑是紧积。其上 $x\mapsto v(x)$ 在 $E'$ 的强拓扑连续：给定 $E$ 的有界集 $B$，由 a) 有 $\sup_{f\in B}\sum_{(n,m)\notin F}|f(n,m)|\to0$ 当有限集 $F$ 扩大。故两配对的差在尾部统一受此数的两倍控制，有限部分由坐标连续控制。因此 $v$ 将单位球送到强紧集。

**g)** Montel Fréchet 空间的强双对偶由自然映射与 $E$ 拓扑同构。在此识别下，$v$ 的转置是 $u$ 复合典范等距嵌入 $\ell^1\hookrightarrow(\ell^\infty)'$。后者的像范数闭，故由 e) 这个复合不紧。

---
