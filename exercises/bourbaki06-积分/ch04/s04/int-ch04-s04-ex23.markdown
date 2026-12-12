## 题面

在空间 $\mathbf{R}^n$ 上，设 $\mu$ 是 Lebesgue 测度，$|\mathbf{x}|$ 是一个范数，使该范数的单位球测度等于 1，$(\mathbf{x}_k)_{k \geqslant 1}$ 是一个有界可积集 B 中互异点的一个无穷序列，其中 $\mu(B) = 1$。对每个整数 $m$，用 $d_m$ 表示数 $|\mathbf{x}_i - \mathbf{x}_j|$（对 $1 \leqslant i < j \leqslant m$）的下确界。试证

$\liminf_{m \to \infty} md_m^n \leqslant \alpha_n^{-1}$，其中

$$
\alpha_ {n} = 1 + n \int_ {0} ^ {1} \frac {(1 - t) ^ {n}}{1 + t} d t.
$$

（用反证法论证：假设对某个 $\varepsilon > 0$，存在一个 $m_0$，使得 $md_m^n > h_n$（对 $m \geqslant m_0$），其中 $h_n = \alpha_n^{-1} + \varepsilon$。对 $1 \leqslant i < m$，设 $B_i$ 是以 $\mathbf{x}_i$ 为中心、以 $\frac{1}{2} h_n m^{-1/n}$ 为半径的球；对 $m \leqslant i \leqslant 2^n m$，设 $B_i$ 是以 $\mathbf{x}_i$ 为中心、以 $\frac{1}{2} h_n (2i^{-1/n} - m^{-1/n})$ 为半径的球。试证：这 $2^n m$ 个球 $B_i$ 两两不交，并利用 Euler--Maclaurin 公式计算它们的并的测度。）

## 解答

按题面归一化，原断言甚至对 $n=1$ 的紧集不成立。取 $B=[0,1]$、范数 $|x|=2|x|_{\rm eucl}$（单位球的勒贝格测度为一）。先枚举 $0,1$，再按层 $h=1,2,\ldots$ 依次枚举奇数 $k$ 所对应的 $k/2^h$。第 $h$ 层一开始便出现欧氏距离 $2^{-h}$，又因为以前所有点都在该网格上，加入该层其余点时最小距离仍为 $2^{-h}$。故对该层所有 $m$ 有 $d_m=2^{1-h}$，而首个 $m=2^{h-1}+2$。从而 $\liminf m d_m=1$。另一方面 $\alpha_1=1+\int_0^1(1-t)/(1+t)\,dt=2\log2>1$，故 $1>\alpha_1^{-1}$。

题给半径法实际给出下面的估计：
\[
\liminf_m m d_m^n\ \le\ \frac{2^n\,\mu(\bar B)}{\alpha_n}.
\]
为验证，若从某个 $m_0$ 起 $m d_m^n>h>0$，置 $c=h^{1/n}$（半径的系数应取 $h$ 的 $n$ 次根）。对 $i\le m$ 以 $x_i$ 为中心取半径 $r_i=(c/2)m^{-1/n}$；对 $m<i\le2^n m$ 取 $r_i=c(i^{-1/n}-m^{-1/n}/2)$，最后半径零可忽略。对 $i<j\le m$，半径和为 $c m^{-1/n}<d_m$。若 $j>m$，则 $r_i+r_j\le c j^{-1/n}<d_j$，因为 $r_i\le(c/2)m^{-1/n}$，故所有球两两不交。由单位球归一化，它们的并的测度为
\[
h\,2^{-n}+\frac{h}{m}\sum_{i=m+1}^{2^n m}
\left((i/m)^{-1/n}-\tfrac12\right)^n.
\]
Riemann 和趋于
\[
h\left(2^{-n}+\int_1^{2^n}(s^{-1/n}-\tfrac12)^n\,ds\right)
=h\,2^{-n}\alpha_n,
\]
其中换元 $s=(1+t)^n$。所有球位于 $\bar B$ 的趋零半径闭邻域内，由从上连续性，这些邻域的测度趋于 $\mu(\bar B)$（$\bar B$ 有界紧）。因此 $h\,2^{-n}\alpha_n\le\mu(\bar B)$。对任何低于 $\liminf m d_m^n$ 的正 $h$ 应用，便得修正估计。仅有 $\mu(B)=1$ 无法用此法把邻域测度换成一。

---
