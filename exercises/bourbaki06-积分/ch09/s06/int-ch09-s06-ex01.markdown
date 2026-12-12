## 题面

对 R 的每个紧区间 K，用 $\mathcal{C}(K)$ 表示 K 上连续函数的实向量空间，赋以一致收敛拓扑；用 $\mathcal{D}(K)$ 表示 R 上无穷可微且在 K 之外为零的实函数所成的向量空间。给 $\mathcal{D}(K)$ 赋以使映射 $f \mapsto D^{p}f|K$（对每个正整数 $p$）都连续的最粗拓扑（D 是求导算子）。置 $\mathcal{D} = \bigcup_{K} \mathcal{D}(K)$，并给这个空间赋以这样的局部凸拓扑：它是子空间

$\mathcal{D}(\mathbf{K})$ 的诸拓扑的直极限。

**a)** 对每个整数 $p \geqslant 0$ 与每个函数 $f \in \mathcal{D}(\mathbf{K})$，置

$$
\mathrm{Q} _ {p} (f) = \int_ {\mathrm{K}} \left(\mathrm{D} ^ {p} f (x)\right) ^ {2} d x.
$$

证明 $\mathbf{Q}_p$ 是 $\mathcal{D}(\mathbf{K})$ 上的一个正二次型，范数序列 $\mathbf{Q}_p^{1/2}$ 定义了 $\mathcal{D}(\mathbf{K})$ 的拓扑，且 $\operatorname{Tr}(\mathbf{Q}_{p+1}/\mathbf{Q}_p)$（对每个 $p \geqslant 0$）有限。（对每个实数 $t$，用 $\mathrm{I}_t$ 表示区间 $[t, +\infty[$ 的特征函数；利用公式 $\mathrm{D}^p f(t) = \int_{\mathbf{K}} \mathrm{D}^{p+1} f \cdot \mathrm{I}_t dx$ 与 Bessel 不等式，证明 $\sum_{i=1}^{n} \mathbf{Q}_p(f_i) \leqslant l^2$ 对每个有限序列 $f_1, \ldots, f_n$（由属于 $\mathcal{D}(\mathbf{K})$ 的函数组成，对 $\mathbf{Q}_{p+1}$ 标准正交）成立；数 $l$ 是区间 K 的长度。）由此推出 $\mathcal{D}(\mathbf{K})$ 是一个核空间。

**b)** 证明空间 $\mathcal{D}$ 是核的。（先确立 $\mathcal{D}$ 中一个非零函数的存在性，并由此推出函数 $h \geqslant 0$（$\mathcal{D}$ 中的）的存在性，使得 $\sum_{n \in \mathbf{Z}} h(x - n) = 1$（对每个 $x \in \mathbf{R}$）。设 $K$ 是 $\mathbf{R}$ 的一个紧区间，使得 $h$ 在

K 之外为零；对每个整数 $n$，置 $h_n(x) = h(x - n)$ 与 $\mathrm{K}_n = \mathrm{K} + n$。设 V 是 $\mathcal{D}$ 中 0 的一个凸邻域；存在正整数 $p_n$，使得每个函数 $f \in \mathcal{D}(\mathrm{K}_n)$（满足 $\mathrm{Q}_{p_n}(f) \leqslant 1$）都属于 V。用下列公式定义 $\mathcal{D}$ 上的连续二次型 Q 与 R：$\mathrm{Q}(f) = \sum_{n \in \mathbf{Z}} 2^{2n} \mathrm{Q}_{p_n}(f \cdot h_n)$ 与 $\mathrm{R}(f) = \sum_{n \in \mathbf{Z}} 2^{3n} \mathrm{Q}_{p_n + 1}(f \cdot h_n)$；证明 V 包含由 $f \in \mathcal{D}$（满足 $\mathrm{Q}(f) \leqslant 1$）组成的集合，且 $\operatorname{Tr}(\mathrm{R}/\mathrm{Q})$ 有限。）

$^{*}$ c) 把上述结果推广到 $R^{n}$ 上具有紧支撑的无穷可微函数。$^{*}$

## 解答

**a)** 设 $K=[a,b]$，$l=b-a>0$（退化区间只给出零空间）。每个 $Q_p$ 是 $L^2$ 范数平方从 $D^p$ 的拉回，且 $Q_p(f)=0$ 强迫 $f$ 是紧支撑多项式，从而 $f=0$。导数在端点齐次消失，因此
\[
D^pf(t)=-\int_t^b D^{p+1}f(x)\,dx.
\]
纸本提示少负号，但平方不受影响。由 Cauchy–Schwarz，$\|D^pf\|_\infty\le l^{1/2}Q_{p+1}(f)^{1/2}$；反过来 $Q_p(f)^{1/2}\le l^{1/2}\|D^pf\|_\infty$。这也表明 $p=0$ 的一致范数被正阶导数控制。所以题中 $Q_p^{1/2}$ 定义原拓扑。

若 $f_1,\ldots,f_m$ 对 $Q_{p+1}$ 标准正交，Bessel 不等式应用于 $D^{p+1}f_i$ 和 $\mathbf1_{[t,b]}$ 给
\[
\sum_i|D^pf_i(t)|^2\le\|\mathbf1_{[t,b]}\|_2^2\le l .
\]
积分得 $\sum_iQ_p(f_i)\le l^2$，即 $\operatorname{Tr}(Q_p/Q_{p+1})\le l^2$。题面正文的迹比次序应颠倒，正如它自己的正交提示所示。原次序一般为无穷：取非零 $\chi\in\mathcal D((a,b))$ 及 $f_n(x)=\chi(x)\sin(nx)$，由乘积求导，$\|D^pf_n\|_2^2/n^{2p}\to\frac12\int\chi^2$，而下一阶同样成立，故 $Q_{p+1}(f_n)/Q_p(f_n)\to\infty$。这里正弦、余弦平方积分的极限由 Riemann–Lebesgue 得出。修正后的迹估计说明每个定义拓扑的半范数都符合 §6 No. 10 的 Sazonov 定义，故 $\mathcal D(K)$ 核。

**b)** 例如取在 $(-1,1)$ 内为 $\exp[-1/(1-x^2)]$、外面为零的光滑函数 $\eta$。$\sum_{n\in\mathbb Z}\eta(x-n)$ 为正且光滑、周期为 1，故令 $h$ 为 $\eta$ 除以这个和，即有局部有限的 $\sum_n h_n=1$。设 $K$ 含 $h$ 的支集。给定凸零邻域 $V$，可先取一个包含于其中的平衡凸邻域。由 **a)** 及反复积分可用一个足够高阶的 $Q_{p_n}$ 控制每个 $\mathcal D(K_n)$ 上的有限组半范数。必要时再乘正系数，得到正二次型 $P_n=c_nQ_{p_n}$，使在第 $n$ 个子空间内 $P_n\le1$ 蕴含属于 $V$。同时令 $S_n=c_nQ_{p_n+1}$，故 $\operatorname{Tr}(P_n/S_n)\le l^2$。

纸本所示 $2^{2n},2^{3n}$ 用在双向整数指标上时，负向权重太小。取 $w_n=2^{|n|+2}$，使 $\sum_{n\in\mathbb Z}w_n^{-1}<1$，并令
\[
Q(f)=\sum_nw_n^2P_n(fh_n),\qquad R(f)=\sum_nw_n^3S_n(fh_n).
\]
在任意一个固定紧支集子空间上只有有限项，故它们在局部凸直极限上连续。若 $Q(f)\le1$，则 $w_nfh_n$ 各属 $V$，且 $f=\sum_n w_n^{-1}(w_nfh_n)$，由凸性及系数之和小于 1 得到 $f\in V$。

线性嵌入 $f\mapsto(fh_n)_n$ 把 $R,Q$ 表为带权内积直和上的对应形式。该直和的自然算子的 Hilbert–Schmidt 范数平方，由对各分量取标准正交基，至多 $\sum_n w_n^{-1} l^2<\infty$。限制到嵌入的子空间仍有同样上界，例如对有限 $R$-标准正交族用 Bessel 不等式，故 $\operatorname{Tr}(Q/R)<\infty$。每个凸零邻域于是包含一个 Sazonov 半范数的单位球，给出核性。

**c)** 对 $\mathbb R^d$ 用有内点的紧长方体 $K$ 足以定义直极限。令
\[
Q_p(f)=\|\partial_1^p\cdots\partial_d^p f\|_{L^2(K)}^2 .
\]
逐坐标朝右端点积分，从任一足够大的 $p>\max_j\beta_j$ 可恢复任意给定的 $\partial^\beta f$，并由 Cauchy–Schwarz 得到其一致范数受 $Q_p^{1/2}$ 控制；反向各 $Q_p^{1/2}$ 显然受适当的一致导数范数控制。对 $Q_{p+1}$ 标准正交族，把 $\partial_1^p\cdots\partial_d^p f(t)$ 写成其下一阶混合偏导与矩形 $\prod_j[t_j,b_j]$ 的指示函数的 $L^2$ 内积（差一个共同符号），Bessel 给点态平方和至多 $\operatorname{vol}(K)$，积分得 $\operatorname{Tr}(Q_p/Q_{p+1})\le\operatorname{vol}(K)^2$。最后用一维 $h$ 的各坐标乘积及其 $\mathbb Z^d$ 平移，得到同样的光滑分割。取 $w_n=2^{2d+1+\sum_j|n_j|}$，有 $\sum_nw_n^{-1}<1$，而分量迹有统一界。按 **b)** 的加权和证明 $C_c^\infty(\mathbb R^d)$ 的核性。

---
