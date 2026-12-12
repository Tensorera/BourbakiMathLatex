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

**a)** 左边的权应为 $e^{cn}$。$x$ 是一般空间中的点，$e^{cx}$ 无定义；即便 $X=\{2\}\subset\mathbf R$，取点质量 $1$、$c=1$、$\lambda=0$、$f=1$、$a_0=1$、其余 $a_n=0$，字面公式也会给出 $e^2\le e$。记 $m=[\lambda\log|f(x)|]$ 于 $0<|f(x)|<\infty$。该整数值函数的各个水平集可测，故 $u_n$ 可测。换指标 $j=n+m$，得
$$
\sum_n |u_n(x)|e^{cn}
=|f(x)|e^{-cm}\sum_j |a_j|e^{cj}
\le e^{|c|}|f(x)|^{1-c\lambda}\sum_j|a_j|e^{cj}.
$$
不等式用了 $|m-\lambda\log|f(x)||\le1$。在其他各点左边为零，故由非负积分的单调收敛得到所求。

**b)** 先证 $K_\alpha$ 有限且为正。对具有两个有限加权和的标量序列，记
$$
A=\Big(\sum_n|e^{\alpha tn}a_n|^{p'}\Big)^{1/p'},\qquad
B=\Big(\sum_n|e^{-\alpha(1-t)n}a_n|^{p''}\Big)^{1/p''}.
$$
若 $\sum_na_n=1$，则 $A,B>0$，并有 $|a_n|\le\min(Ae^{-\alpha tn},Be^{\alpha(1-t)n})$。在实数 $s=\log(A/B)/\alpha$ 两个界相等，均为 $A^{1-t}B^t$；对 $n\ge s$ 用第一界，对 $n<s$ 用第二界，两个几何级数给出 $\sum_n|a_n|\le C_{\alpha,t} A^{1-t}B^t$。所以 $A^{1-t}B^t\ge1/C_{\alpha,t}$。而仅取 $a_0=1$ 给出上界 $1$。

对允许的分解 $u$，在 $f(x)\ne0$ 且绝对收敛的点，对 $a_n=u_n(x)/f(x)$ 应用 $K_\alpha$ 的定义，得
$$
|f(x)|\le K_\alpha
  \Big(\sum_n |e^{\alpha tn}u_n(x)|^{p'}\Big)^{(1-t)/p'}
  \Big(\sum_n |e^{-\alpha(1-t)n}u_n(x)|^{p''}\Big)^{t/p''}.
$$
取 $p$ 次幂后用 Hölder，其两个倒数指数为 $p(1-t)/p'$ 和 $pt/p''$，和为 $1$。再交换非负和与积分，即得 $N_p(f)\le K_\alpha F(u)$，所以有 (*)。

为证明 (**) 可设 $N_p(f)<\infty$，并忽略 $f$ 取无穷的零集；若 $N_p(f)=0$ 用零分解即够。取 $c'=\alpha t p'$、$c''=-\alpha(1-t)p''$，并选
$$
\lambda=\frac{p(1/p''-1/p')}{\alpha},
\qquad
p'-c'\lambda=p''-c''\lambda=p.
$$
对具有有限加权和的标量列 $(a_n)$ 取原题 a) 所述平移分解。它逐点绝对收敛至 $f$。应用 a) 于 $|f|^{p'}$ 和标量列 $(|a_n|^{p'})$，取参数 $\lambda/p'$ 与 $c'$，得
$$
\sum_n\int |e^{\alpha tn}u_n|^{p'}\,d\mu\le e^{|c'|}N_p(f)^p A^{p'}.
$$
同样第二个和至多为 $e^{|c''|}N_p(f)^p B^{p''}$。这也保证每个 $u_n$ 在两个端点空间内。因此
$$
F(u)\le e^{2\alpha t(1-t)} N_p(f)\,A^{1-t}B^t
\le e^\alpha N_p(f)\,A^{1-t}B^t.
$$
取标量分解的下确界，得 $\inf_u F(u)\le e^\alpha N_p(f)/K_\alpha$，即 (**)。

**c)** 由 $w(f)$ 属于两个端点空间，Hölder 插值立即给出 $w(f)\in\mathcal L^q$。但所写的最佳常数对实线性算子并不成立。取 $X=Y$ 为带计数测度的两点空间，令 $w(x,y)=(x+y,x-y)$，取 $(p',q')=(4,1)$、$(p'',q'')=(2,2)$、$t=1/2$。因为 $|x+y|+|x-y|=2\max(|x|,|y|)$，第一端点范数恰为 $2$。又 $|x+y|^2+|x-y|^2=2(x^2+y^2)$，第二端点范数恰为 $\sqrt2$。故题称的 $\ell^{8/3}\to\ell^{4/3}$ 上界为 $2^{3/4}$。然而对小的 $h>0$，
$$
\frac{\|w(1,h)\|_{4/3}}{\|(1,h)\|_{8/3}}
=\frac{((1+h)^{4/3}+(1-h)^{4/3})^{3/4}}{(1+h^{8/3})^{3/8}}
=2^{3/4}\bigl(1+\tfrac16 h^2+o(h^2)\bigr)>2^{3/4}.
$$
这个反例满足所有端点假设。b) 中 $K_\alpha$ 依赖所用的端点指数，将 b) 用于输出与输入会分别得到两套常数，不能消去以得到 c) 声称的界。

---
