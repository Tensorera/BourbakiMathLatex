## 题面

\* 设 E, F 是两个 Hausdorff 局部凸空间。我们称连续线性映射 $u: \mathrm{E} \to \mathrm{F}$ 是线性真的，如果对每个 Hausdorff 局部凸空间 G 和 $\mathrm{E} \times \mathrm{G}$ 的每个闭向量子空间 V，V 在映射 $u \times 1_{\mathrm{G}}: \mathrm{E} \times \mathrm{G} \to \mathrm{F} \times \mathrm{G}$ 下的像是闭的。证明：这一条件等价于下述条件：$u^{-1}(0)$ 是 E 的一个极小型子空间，且对 E 的每个闭向量子空间 W，集合 $u(\mathbf{W})$ 在 F 中闭。（为证明第一个条件蕴含第二个，考察映射 $v: \mathrm{E} \to \{0\}$ ，并给 E 装备拓扑 $\sigma(\mathrm{E}, \mathrm{E}')$ ，使 E 浸入 $\mathrm{E}'*$ 中且带拓扑 $\sigma(\mathrm{E}'*, \mathrm{E}')$ ，然后取投影 $v \times 1_{\mathrm{E}'*}: \mathrm{E} \times \mathrm{E}'* \to \mathrm{E}'*$ 下的像，这里所取的是 $\mathrm{E} \times \mathrm{E}'*$ 中对角线 $\Delta$ （$\mathrm{E} \times \mathrm{E}$ 的对角线）的闭包。为证明第二个条件蕴含第一个，证明它蕴含：对拓扑 $\sigma(\mathrm{E}, \mathrm{E}')$ 与 $\sigma(\mathrm{F}, \mathrm{F}')$ 而言，映射 $u$ 是严格态射，并利用习题 13, e)。) *

## 解答

令 $K=\ker u$。若 $u$ 线性真，则取附加空间为零即知每个闭子空间的像闭。并且对每个 Hausdorff 局部凸空间 $G$，任一闭子空间 $V\subset K\times G$ 在 $G$ 上的投影闭：$V$ 也在 $E\times G$ 中闭，它的像为 $\{0\}\times\operatorname{pr}_G V$。取 $G=K'^*$ 带弱拓扑 $\sigma(K'^*,K')$，其中 $K'$ 是 $K$ 的连续对偶。评价映射 $j:K\to G$ 连续，其图闭，故 $j(K)$ 在 $G$ 中闭。它同时稠密：每一有限组线性无关的坐标 $K'$ 在 $K$ 上可同时赋予任意实值。于是评价映射满射。

此时 $K$ 原拓扑就等于弱拓扑。对原拓扑中任一连续半范数 $p$，Hahn–Banach 给
$$
p(x)=\sup_{f\in B}|f(x)|,\qquad B=\{f\in K': |f|\le p\}.
$$
$B$ 在 $K=K'^*$ 的每个评价处有界。若 $B$ 张成无穷维空间，可选无关的 $f_n\in B$，由满射性选 $x$ 使 $f_n(x)=n$，矛盾。故 $B$ 含于某有限维向量空间；逐点评价有界又使其在这个空间中有界（从 $K$ 取一组分离的基坐标）。因此 $p$ 由有限个弱坐标绝对值控制，弱连续。由第 13 题 a) 的积空间刻画，$K$ 极小。

反之设题给两条件。$U=u(E)$ 闭。诱导的双射 $E/K\to U$ 是弱拓扑之间的拓扑同构：一方向连续显然；若 $\ell\in E'$ 消去 $K$ 且非零，则它在 $U$ 上的诱导线性型的核为 $u(\ker\ell)$，由假设闭，故诱导线性型连续，并可由 Hahn–Banach 延到 $F$。因此弱对偶坐标双向对应。

给 $V\subset E\times G$ 闭向量子空间，$K\times\{0\}$ 极小型，故 $V+(K\times\{0\})$ 由第 13 题 e) 闭。在商 $(E/K)\times G$ 的像是闭向量子空间，因而也弱闭（闭向量子空间由连续线性型的零集交描述）。通过上述弱同构与 $G$ 的弱拓扑，其像在 $U\times G$ 弱闭，因而在原拓扑闭。又 $U$ 在 $F$ 中闭，故这正给出 $u\times1_G$ 的像在 $F\times G$ 中闭。

---
