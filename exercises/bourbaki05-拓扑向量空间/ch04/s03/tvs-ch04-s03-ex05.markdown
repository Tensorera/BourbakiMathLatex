## 题面

对每个整数 n > 0，设 $a^{(n)}$ 是二重序列 $(a_{pq}^{(n)})$ （ $p \in N$ ，$q \in N$ ），满足：$a_{pq}^{(n)} = q$ 若 $p \leqslant n$ ，且 $a_{pq}^{(n)} = 1$ 若 p > n。 设 E 是由所有满足如下条件的实数二重序列 $x = (x_{pq})_{(p,q) \in \mathbf{N} \times \mathbf{N}}$ 组成的向量空间：对每个整数 n > 0，数 $r_n(x) = \sum_{p,q} a_{pq}^{(n)} |x_{pq}|$

是有限的。若给 E 赋予由诸半范数 $r_n$ 定义的拓扑，则 E 是一个满足第一可数公理的 Fréchet 空间 (IV, 第 47 页, exerc. 1, c))；E 的对偶 E' 可以与由所有满足如下条件的实数二重序列 $x' = (x_{pq}')$ 组成的空间等同：至少对一个指标 $n$ ，存在 $k_n > 0$ 使得 $|x_{pq}'| \leqslant k_n a_{pq}^{(n)}$ 对每一对 $(p, q)$ ；并且 $\langle x, x' \rangle = \sum_{p, q} x_{pq} x_{pq}'$ 。

(IV, 第 47 页, exerc. 1, c))。

对每个整数 $p_0 > 0$ 以及整数的每个序列 $(m_p)$ （诸整数 $> 0$ ），设 $\mathrm{J}(p_0; (m_p))$ 是由所有整数对 $p > 0$ ，$q > 0$ （满足 $p \geqslant p_0$ 且 $q \geqslant m_p$ ）组成的集；设 $\mathfrak{V}$ 是 $\mathbf{N} \times \mathbf{N}$ 上由诸集 $\mathrm{J}(p_0; (m_p))$ 组成的滤子基，并设 $\mathfrak{F}$ 是一个比以 $\mathfrak{V}$ 为基的滤子更细的超滤子。

**a)** 证明：对所有 $x' = (x_{pq}') \in \mathrm{E}'$ ，二重序列 $(x_{pq}')$ 有一个极限 $u(x')$ （关于超滤子 $\mathfrak{F}$ ）；若 $\mathrm{V}_n$ 是 $\mathrm{E}$ 中由 $r_n(x) \leqslant 1$ 定义的 0 的邻域，则 $|u(x')| \leqslant 1$ 对所有 $x' \in \mathrm{V}_n^\circ$ 。

**b)** 设 $U'$ 是 $E'$ 中对于强拓扑的 0 的一个邻域，它是凸的、均衡的且弱闭的，并对每个 n，设 $\alpha_{n} > 0$ 使得 $\alpha_{n} V_{n}^{\circ} \subset U'$ 。对每个整数 p > 0，设 $m_{p}$ 是使得 $2^{p+1} \leqslant \alpha_{p} m_{p}$ 的整数，并设 $x' = (x'_{pq})$ 是满足如下条件的二重序列：$x'_{pq} = 0$ 对 q < $m_{p}$ ，$x'_{pq} = 2$ 对 $q \geqslant m_{p}$ 。证明：$x' \in U'$ 但 $u(x') = 2$ ；由此推出 u 在 $E'$ 中不是强连续的，尽管它在 $E'$ 的每个有界子集上是有界的。推断 (IV, 第 58 页, exerc. 3)：E 不是区分的，从而强对偶 $E'_{b}$ 是一个非次桶型的 (DF) 空间。

**c)** 利用 b) 构造一个 Fréchet 空间 F 的闭子空间 M 的例子，使得强拓扑 $\beta(\mathrm{F}^{\prime}/\mathrm{M}^{\circ}, \mathrm{M})$ 不同于按 $M^{\circ}$ 从强拓扑 $\beta(\mathrm{F}^{\prime}, \mathrm{F})$ 得到的商拓扑（把 E 嵌入到一个 Banach 空间的可数乘积中）。

## 解答

---
