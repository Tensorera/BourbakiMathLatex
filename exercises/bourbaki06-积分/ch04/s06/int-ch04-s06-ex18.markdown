## 题面

设 X 是局部紧空间，μ 是 X 上的正测度，f 是 μ-可测数值函数。

**a)** 设 $(a_{n})_{n\in \mathbf{Z}}$ 是实数序列，$\lambda$ 是有限实数；对每个 $n\in \mathbf{Z}$，令

$$
u _ {n} (x) = a _ {n + [ \lambda \log | f (x) | ]} f (x) \quad \text { if } f (x) \neq 0 \text { and } f (x) \neq \pm \infty
$$

$$
u _ {n} (x) = 0 \quad \text {   for   the   other   values   of   } x \in X
$$

（其中 $[t]$ 表示有限实数 $t$ 的整数部分）。证明诸 $u_{n}$ 是 $\mu$ -可测的，且对每个有限实数 $c$（满足 $c\lambda < 1$），

$$
\sum_ {n = - \infty} ^ {+ \infty} \int^ {*} | u _ {n} (x) | e ^ {c x} d \mu (x) \leqslant e ^ {| c |} \int^ {*} | f (x) | ^ {1 - c \lambda} d \mu (x) \cdot \left(\sum_ {n = - \infty} ^ {+ \infty} e ^ {c n} | a _ {n} |\right).
$$

**b)** 设 $p', p''$ 是两个有限数 $> 0$，$t$ 是满足 $0 < t < 1$ 的实数，并设 $p$ 是由 $1/p = (1 - t)/p' + t/p''$ 定义的实数。对每个数 $\alpha > 0$，令

$$
1 / \mathrm{K} _ {\alpha} = \inf \left(\sum_ {n = - \infty} ^ {+ \infty} | e ^ {\alpha t n} a _ {n} | ^ {p ^ {\prime}}\right) ^ {(1 - t) / p ^ {\prime}} \left(\sum_ {n = - \infty} ^ {+ \infty} | e ^ {- \alpha (1 - t) n} a _ {n} | ^ {p ^ {\prime \prime}}\right) ^ {t / p ^ {\prime \prime}},
$$

下确界取遍有限实数的绝对收敛级数 $(a_{n})_{n\in \mathbf{Z}}$（满足 $\sum_{n = -\infty}^{+\infty}a_n = 1$）。证明

(*)

$$
\begin{array}{l} \mathrm{N} _ {p} (f) \leqslant \mathrm{K} _ {\alpha} \cdot \inf \mathrm{F} (u) \\ \mathrm{N} _ {p} (f) \geqslant \mathrm{K} _ {\alpha} e ^ {- \alpha} \cdot \inf \mathrm{F} (u), \end{array}\tag{**}
$$

其中 $u = (u_n)_{n \in \mathbf{Z}}$ 跑遍由属于 $\mathcal{L}^{p'} \cap \mathcal{L}^{p''}$ 的函数组成的、使得级数 $(u_n(x))_{n \in \mathbf{Z}}$ 几乎处处绝对收敛且有和 $f(x)$ 的序列所成的集；对每个具有这些性质的序列 $u$，令

$$
\mathrm{F} (u) = \left(\sum_ {n = - \infty} ^ {+ \infty} \left(\mathrm{N} _ {p ^ {\prime}} (e ^ {\alpha t n} u _ {n})\right) ^ {p ^ {\prime}}\right) ^ {(1 - t) / p ^ {\prime}} \left(\sum_ {n = - \infty} ^ {+ \infty} \left(\mathrm{N} _ {p ^ {\prime \prime}} (e ^ {- \alpha (1 - t) n} u _ {n})\right) ^ {p ^ {\prime \prime}}\right) ^ {t / p ^ {\prime \prime}}
$$

并且在公式 (*) 与 (**) 中，下确界取遍具有上述性质的序列 $u = (u_n)$ 所成的集。（为证 (*)，利用 Hölder 不等式；为证 (**)，以适当选取的 $c$ 与 $\lambda$ 使用 a) 两次。）特别地，$K_{\alpha}$ 对一切 $\alpha > 0$ 有限。

**c)** 设 $p', p'', q', q''$ 是有限数 $\geqslant 1$，$t$ 是满足 $0 < t < 1$ 的数，并

设

$$
{\frac {1}{p}} = {\frac {1 - t}{p ^ {\prime}}} + {\frac {t}{p ^ {\prime \prime}}}, \quad {\frac {1}{q}} = {\frac {1 - t}{q ^ {\prime}}} + {\frac {t}{q ^ {\prime \prime}}}.
$$

设 Y 是第二个局部紧空间，$\nu$ 是 Y 上的正测度，并设 w 是 $\mathcal{K}(\mathrm{X};\mathbf{R})$ 到向量空间（不加拓扑）$\mathcal{S}(\mathrm{Y},\nu;\mathbf{R})$（由 Y 上 $\nu$ -可测有限数值函数组成）中的线性映射。假设：$1^{\circ}w$ 把 $\mathcal{K}(\mathrm{X};\mathbf{R})$ 映到 $\mathcal{L}^{q'}(\mathrm{Y};\mathbf{R})\cap\mathcal{L}^{q''}(\mathrm{Y};\mathbf{R})$ 中；$2^{\circ}$ 对每个函数 $f\in\mathcal{K}(\mathrm{X};\mathbf{R})$，

$$
\mathrm{N} _ {q ^ {\prime}} (w (f)) \leqslant \mathrm{M} ^ {\prime} \mathrm{N} _ {p ^ {\prime}} (f) \quad \text { and } \quad \mathrm{N} _ {q ^ {\prime \prime}} (w (f)) \leqslant \mathrm{M} ^ {\prime \prime} \mathrm{N} _ {p ^ {\prime \prime}} (f).
$$

由此得出结论：$w$ 也把 $\mathcal{K}(\mathrm{X};\mathbf{R})$ 映到 $\mathcal{L}^q (\mathrm{Y};\mathbf{R})$ 中，且

$$
\mathrm{N} _ {q} (w (f)) \leqslant \mathrm{M} \cdot \mathrm{N} _ {p} (f)
$$

其中

$$
\mathrm{M} \leqslant \mathrm{M} ^ {\prime 1 - t} \mathrm{M} ^ {\prime \prime t}
$$

（M. Riesz 不等式。）（把 $f$ 写成 $\sum_{n} u_n$ 的形式，如同 $b$ ) 中那样，并考察以 $w(u_n)$ 为通项的级数；利用不等式 (*) 与 $b$ ) 中的 (**。））

## 解答

---
