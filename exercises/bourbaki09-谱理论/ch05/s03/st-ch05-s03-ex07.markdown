## 题面

设 I 为有限集，$G = F(I)$ 为在 I 上构造的自由群（A, I, p. 84）。设 A 为 $\mathcal{L}(\ell^{2}(G))$ 中由左正则表示 $\lambda$ 的像生成的对合子代数。

**a)** 对每个 $g \in G$ ，用 $|g|$ 表示 g 的唯一既约分解的长度（A, I, p. 146, 习题 19）。映射 $d(g, h) = |h^{-1}g|$ 是 G 上的一个距离。

**b)** 设 $\lambda \in \mathbf{R}_{+}^{*}$ 。G 上由 $\psi_{\lambda}(g) = \exp(-\lambda|g|)$ 定义的函数是正定函数。（证明函数 $g \mapsto |g|$ 是负定型函数，参见习题 5。）

**c)** 对每个整数 $k \in N$ ，设 $G_{k}$ 为由 $g \in G$ （满足 $|g| = k$ ）组成的集合，并设 $\varphi_{k}$ 为 $G_{k}$ 的特征函数。设 f 与 g 为 G 上的函数，其支集分别含于 $G_{k}$ 与 $G_{l}$ 。对每个 $m \in N$ ，我们有 $(f * g)\varphi_{m} = 0$ ，除非 $k + l - m$ 为偶数且 $|k - l| \leqslant m \leqslant k + l$ ；在这一情形，我们有

$$
\left\| (f * g) \varphi_ {m} \right\| \leqslant \| f \| \| g \|.
$$

**d)** 设 f 为 G 上具有有限支集的函数。我们有

$$
\| \boldsymbol {\lambda} (f) \| \leqslant \sum_ {n \in \mathbf {N}} (n + 1) \| f \varphi_ {n} \|,
$$

以及

$$
\left\| \boldsymbol {\lambda} (f) \right\| \leqslant 2 \left(\sum_ {g \in G} (1 + | g |) ^ {4} | f (g) | ^ {2}\right) ^ {1 / 2}.
$$

**e)** 设 $\psi$ 为 G 上的函数，使得 $M = \sup_{g \in G} |\psi(g)| (1 + |g|)^2$ 有限。存在唯一的从 A 到 A 的线性映射 $u_\psi$ ，使得 $u_\psi(\boldsymbol{\lambda}(g)) = \psi(g)\boldsymbol{\lambda}(g)$ 对所有 $g \in G$ 成立。我们有 $\|u_\psi\| \leqslant 2M$ 。

**f)** 设 X 为 G 上由带有限支集的函数 $\psi$ 组成的集合，其中 $\|u_{\psi}\|\leqslant1$ 。存在 X 上的一个滤子 $\mathfrak{F}$ ，使得

$$
\lim _ {\psi , \mathfrak {F}} u _ {\psi} = 1 _ {\mathrm{A}}
$$

在赋予逐点收敛拓扑的空间 $\mathcal{L}(\mathrm{A})$ 中。特别地，A 的底巴拿赫空间具有逼近性质。（考虑函数 $\psi_{\lambda,n}(g) = (\varphi_0 + \dots + \varphi_n)\psi_\lambda$ ，其中 $\lambda \in \mathbf{R}_+^*$ ，$n \in \mathbf{N}$ ，并利用上一习题。）

## 解答

**(a)** 约化字的长度为非负，且 $|u^{-1}|=|u|$，$|uv|\le|u|+|v|$，这是连接后约消只会减少字长的结果。代入 $h^{-1}g$ 即得距离各公理。

**(b)** 自由群的 Cayley 图是树，因为一个无回退的闭路径将给出非空约化字等于单位元。令 $v_g$ 为从单位元到 $g$ 的唯一路径上各无向边的示性向量，属于边集的实 $\ell^2$。两路径的对称差正是从 $g$ 到 $h$ 的路径，故 $\|v_g-v_h\|^2=|h^{-1}g|$。由第 5 题，该核条件负定，Schoenberg 定理给出 $\psi_\lambda$ 正定。

**(c)** 若 $s\in G_k,t\in G_l$ 且 $st=x\in G_m$，连接约化字恰消去 $p=(k+l-m)/2$ 对字母。故必要条件正如题中。此时写 $s=uv^{-1},t=vw$，其中 $|u|=k-p, |v|=p, |w|=l-p$，且三处需约化，$x=uw$。对固定 $x$，其前、后两段 $u,w$ 唯一。对可能的 $v$ 用 Cauchy–Schwarz，
$$
|(f*g)(x)|^2
\le\Big(\sum_{v:\,uv^{-1}\text{ 约化}}|f(uv^{-1})|^2\Big)
\Big(\sum_{v:\,vw\text{ 约化}}|g(vw)|^2\Big).
$$
对所有约化的 $uw$ 求和，再放宽为任意两段。每个 $G_k$ 中的字恰有一个指定长度的前后分割，每个 $G_l$ 中的字也同样，故右边总和至多 $\|f\|_2^2\|g\|_2^2$。

**(d)** 先令 $f$ 支撑在 $G_k$，将任意有限支撑 $g$ 作球层分解 $g_l$。对固定的消去数 $p\in\{0,\ldots,k\}$，不同 $l\ge p$ 对应的输出球层 $k+l-2p$ 不同，故由 (c)，这些输出的和的范数至多 $\|f\|_2\|g\|_2$。再对 $k+1$ 个 $p$ 作三角估计，得到 $\|\lambda(f)\|\le(k+1)\|f\|_2$。对 $f$ 的球层求和给第一个估计；再用 Cauchy–Schwarz 及 $\sum_{n\ge0}(n+1)^{-2}<4$，得到第二个估计。

**(e)** 在有限支撑 $f$ 上以 $u_\psi(\lambda(f))=\lambda(\psi f)$ 定义。因为 $\|\lambda(f)\|\ge\|\lambda(f)e_1\|_2=\|f\|_2$，(d) 给
$$
\|\lambda(\psi f)\|\le2M\|f\|_2\le2M\|\lambda(f)\|.
$$
因此延拓到范数闭包，并由稠密唯一。

**(f)** $\psi_\lambda(1)=1$，由第 6 题 $u_{\psi_\lambda}$ 完全正且保幺，故压缩。对固定 $\lambda>0$，由 (e) 截断误差的算子范数至多 $2\sup_{k>n}(1+k)^2e^{-\lambda k}\to0$。取 $\lambda_j\downarrow0$，再选 $n_j\to\infty$ 使误差 $\le1/j$，将截断函数除以 $1+1/j$ 便得到 $X$ 中的元素。对每个 $g$，其值趋于 $1$，所以对应算子在有限线性包上逐点趋于恒等，再由压缩性推广到 $A$。尾滤子即为所求滤子。因为 $I$ 有限，有限球层上的乘子为有限秩；一致有界的逐点逼近在 Banach 空间的紧集上也一致收敛（用有限网）。故 $A$ 具有逼近性质。

---
