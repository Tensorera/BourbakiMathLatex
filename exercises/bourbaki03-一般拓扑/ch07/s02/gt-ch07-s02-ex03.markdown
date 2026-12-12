## 题面

每个 $p$ 进数 $x$ （习题 2）都可以写成形式 $\sum_{-\infty}^{+\infty} \alpha_k p^k$ ，其中诸 $\alpha_k$ 是有理整数，且指标 $k < 0$ 的那些除对指标 $k$ 的有限多个值外全为零。此外，若 $\sum_{-\infty}^{+\infty} \alpha_k p^k = \sum_{-\infty}^{+\infty} \beta_k p^k$ ，则有理数 $\sum_{-\infty}^{-1} \alpha_k p^k$ 与 $\sum_{-\infty}^{-1} \beta_k p^k$ 模 1 同余。设 $\varphi_p(x)$ 是有理数 $\sum_{-\infty}^{-1} \alpha_k p^k$ 的模 1 类。\\

a) 证明 $\varphi_p$ 是拓扑群 $\mathbf{Q}_p$ 到 $\mathbf{T}$ 中的一个连续同态，并且对每个连续同态 $f$ （$\mathbf{Q}_p$ 到 $\mathbf{T}$ 中的），存在唯一的 $a \in \mathbf{Q}_p$ ，使得 $f(x) = \varphi_p(ax)$ 对一切 $x \in \mathbf{Q}_p$ 成立。[注意，知道了诸元素 $f(p^k)$ （$k \leqslant 0$ ）就唯一地确定了 $f$ ；证明这些元素中的每一个都是分母为 $p$ 的幂的分数的模 1 类；由此证明存在 $a \in \mathbf{Q}_p$ ，使得 $f(p^k) = \varphi_p(ap^k)$ 对一切 $k \leqslant 0$ 成立。]\\

b) 证明：若 $\varphi: \mathbf{R} \to \mathbf{T}$ 是典范同态，则 $\varphi(x) = \sum_{p} \varphi_p(x)$ 对一切 $x \in \mathbf{Q}$ 成立，其中和式取遍所有素数 $p$ （注意该和式中除有限多项外全为零）。

## 解答

逐位取模 $p$ 的数字并除以 $p$，每个 $p$ 进整数都有数字展开；一般数先乘一个 $p$ 的正幂使之成为 $p$ 进整数，再移位，便得只有有限负次项的展开。任一这样的负次部分 $u$ 属于 $\mathbf Z[1/p]$，并满足 $x-u\in\mathbf Z_p$。若另一负次部分为 $v$，则 $u-v\in\mathbf Z[1/p]\cap\mathbf Z_p=\mathbf Z$，证明定义无关。

**(a)** 由上述刻画，两个负次部分之和是原数之和的一个 $\mathbf Z[1/p]$ 代表（模 $\mathbf Z_p$），故 $\varphi_p$ 是同态，核为开子群 $\mathbf Z_p$，因此连续。任给连续 $f:\mathbf Q_p\to\mathbf T$，其在某个 $p^m\mathbf Z_p$（$m\ge0$）上的像落入圆周上充分短的小弧，那里不含非平凡子群。因此 $f$ 在该开子群上为零。于是可写
\[
f(p^{-k})=b_k/p^{m+k}\pmod1,\qquad
b_{k+1}\equiv b_k\pmod {p^{m+k}}\quad(k\ge0).
\]
后一关系来自 $p f(p^{-k-1})=f(p^{-k})$。这些相容剩余类给出 $b\in\mathbf Z_p$。置 $a=p^{-m}b$，由负次部分的刻画，有 $f(p^{-k})=\varphi_p(ap^{-k})$。这两个连续同态于是同于稠密的 $\mathbf Z[1/p]$ 上，故处处相同。若 $a'$ 也满足，则 $(a-a')p^{-k}\in\mathbf Z_p$ 对任意 $k$ 成立，推出 $a-a'=0$。

**(b)** 对 $x=A/B\in\mathbf Q$，只有 $p\mid B$ 时才可能有 $\varphi_p(x)\ne0$。分解 $B=\prod_{p\mid B}p^{m_p}$。由中国剩余定理，存在整数 $c_p$ 使 $x\equiv\sum_{p\mid B} c_p/p^{m_p}\pmod1$。对每个固定的 $p$，其他分母在 $\mathbf Z_p$ 中可逆，故 $c_p/p^{m_p}$ 是 $x$ 的负次部分模 $\mathbf Z$ 的代表。相加即得 $\varphi(x)=\sum_p\varphi_p(x)$。

---
