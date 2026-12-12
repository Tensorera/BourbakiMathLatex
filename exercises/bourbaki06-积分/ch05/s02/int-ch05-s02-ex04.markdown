## 题面

设 $\mu$ 是 T 上的一个正测度，$(\nu_{i})_{i\in I}$ 是 T 上的正测度组成的可和族，使得 $\mu \leqslant \sum_{i}\nu_{i}$ 。存在 T 上的测度组成的可和族 $(\mu_{i})_{i\in I}$ ，使得 $\mu = \sum_{i}\mu_{i}$ 且 $\mu_{i} \leqslant \nu_{i}$ （对所有 $i \in I$ ）。（利用命题 4，化归到 T 紧的情形，再化归到 $I = N$ 的情形。然后用归纳法构造诸 $\mu_{i}$ 。）

## 解答

令 \(\nu=\sum_i\nu_i\)。先设 \(\nu\) 有紧支撑。则 \(\nu\) 有限，\(\sum_i\nu_i(T)=\nu(T)\)，故非零的 \(\nu_i\) 至多可数。枚举为 \(\nu_1,\nu_2,\ldots\)，令 \(r_0=\mu\)，依次在实测度的格中取
\[
 \mu_n=r_{n-1}\wedge\nu_n,\qquad r_n=r_{n-1}-\mu_n.
\]
各 \(\mu_n\ge0\) 且受 \(\nu_n\) 支配。由格恒等式 \(r_n=(r_{n-1}-\nu_n)^+\) 及 \((a^+-b)^+=(a-b)^+\) 对 \(b\ge0\)，归纳得 \(r_n=(\mu-\sum_{j\le n}\nu_j)^+\le\sum_{j>n}\nu_j\)。右侧总质量趋零，故 \(\mu=\sum_n\mu_n\)。

对一般情形，依本节命题 4 将 \(\nu\) 按局部可数的两两不交紧集 \(K_\alpha\) 分解，令 \(\nu^\alpha=1_{K_\alpha}\cdot\nu\)，其并之外局部 \(\nu\)-可忽略。由于 \(\mu,\nu_i\le\nu\)，它们也可按同一族紧集分解为 \(\mu^\alpha,\nu_i^\alpha\)。对固定 \(\alpha\)，有 \(\mu^\alpha\le\nu^\alpha=\sum_i\nu_i^\alpha\)，可在这一紧支撑情形分解出 \(\mu_i^\alpha\le\nu_i^\alpha\)。对每个 \(i\) 置 \(\mu_i=\sum_\alpha\mu_i^\alpha\)；正族由 \(\sum_\alpha\nu_i^\alpha=\nu_i\) 控制，故可求和且 \(\mu_i\le\nu_i\)。对每个非负连续紧支撑测试函数，可以交换两层非负和，得到 \(\sum_i\mu_i=\sum_\alpha\mu^\alpha=\mu\)。这也表明所构造的 \((\mu_i)\) 可求和。

---
