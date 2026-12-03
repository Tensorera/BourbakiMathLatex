## 题面

在空间 $\mathbf{R}^n$ 上，设 $\mu$ 是 Lebesgue 测度，$|\mathbf{x}|$ 是一个范数，使该范数的单位球测度等于 1，$(\mathbf{x}_k)_{k \geqslant 1}$ 是一个有界可积集 B 中互异点的一个无穷序列，其中 $\mu(B) = 1$。对每个整数 $m$，用 $d_m$ 表示数 $|\mathbf{x}_i - \mathbf{x}_j|$（对 $1 \leqslant i < j \leqslant m$）的下确界。试证

$\liminf_{m \to \infty} md_m^n \leqslant \alpha_n^{-1}$，其中

$$
\alpha_ {n} = 1 + n \int_ {0} ^ {1} \frac {(1 - t) ^ {n}}{1 + t} d t.
$$

（用反证法论证：假设对某个 $\varepsilon > 0$，存在一个 $m_0$，使得 $md_m^n > h_n$（对 $m \geqslant m_0$），其中 $h_n = \alpha_n^{-1} + \varepsilon$。对 $1 \leqslant i < m$，设 $B_i$ 是以 $\mathbf{x}_i$ 为中心、以 $\frac{1}{2} h_n m^{-1/n}$ 为半径的球；对 $m \leqslant i \leqslant 2^n m$，设 $B_i$ 是以 $\mathbf{x}_i$ 为中心、以 $\frac{1}{2} h_n (2i^{-1/n} - m^{-1/n})$ 为半径的球。试证：这 $2^n m$ 个球 $B_i$ 两两不交，并利用 Euler--Maclaurin 公式计算它们的并的测度。）

## 解答

---
