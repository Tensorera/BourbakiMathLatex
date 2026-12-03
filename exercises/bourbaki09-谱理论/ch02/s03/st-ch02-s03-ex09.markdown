## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

设 $\varphi\colon[0,+\infty[\to\mathbf{R}$ 是非负的递增函数，使得函数 $t\mapsto e^{-\sigma t}\varphi(t)$ 当 $\sigma>1$ 时关于 Lebesgue 测度可积。对每个 $s\in\mathbf{C}$（满足 $\mathcal{R}(s)>1$），置

$$
f (s) = \int_ {0} ^ {+ \infty} e ^ {- s t} \varphi (t) d t
$$

（“$\varphi$ 的 Laplace 变换”）。

假设存在 $A \in C$ 具有下列性质：当 $\sigma$ 通过 > 1 的值趋于 1 时，函数

$$
t \mapsto f (\sigma + i \tau) - \frac {\mathrm{A}}{\sigma + i \tau - 1} \qquad \qquad \tau \in \mathbf {R}
$$

在 R 的每个紧子集上一致收敛于一个函数 g。则

$$
\lim _ {t \to + \infty} \varphi (t) e ^ {- t} = A
$$

（“Ikehara Tauber 型定理”）。

（我们置 $a(t) = e^{-t}\varphi(t)$（对 $t > 0$），$a(t) = 0$（对 $t \leqslant 0$），$A(t) = A$（对 $t > 0$），$A(t) = 0$（对 $t \leqslant 0$）。设 $\lambda > 0$。我们置：

$$
k _ {\lambda} (t) = \lambda \sqrt {\frac {2}{\pi}} \Big (\frac {\sin 2 \lambda t}{2 \lambda t} \Big) ^ {2}
$$

$$
\mathrm{K} _ {\lambda} (t) = \left\{ \begin{array}{l l} 1 - \left| \frac {t}{2 \lambda} \right| & \text { if } | t | \leqslant 2 \lambda \\ 0 & \text { if } | t | > 2 \lambda . \end{array} \right.
$$

利用 II，第 262 页，练习 1，Lebesgue–Fubini 定理以及 Plancherel 定理，证明：

$$
\lim _ {\varepsilon \to 0} \frac {1}{\sqrt {2 \pi}} \int_ {- \infty} ^ {+ \infty} k _ {\lambda} (x - t) (a (t) - \mathrm{A} (t)) e ^ {- \varepsilon t} d t = \frac {1}{\sqrt {2 \pi}} \int_ {- 2 \lambda} ^ {2 \lambda} \mathrm{K} _ {\lambda} (y) e ^ {- i x y} g (y) d y
$$

并推出

$$
\lim _ {x \to + \infty} \frac {1}{\sqrt {2 \pi}} \int_ {- \infty} ^ {+ \infty} k _ {\lambda} (x - t) a (t) d t = \mathrm{A}.
$$

然后证明 $a$ 是有界的且缓减的。最后可以应用练习 6。）

## 解答

题中三角函数 $K_\lambda$ 的支集为 $[-2\lambda,2\lambda]$。与它配对的正确概率核，在角频率约定下是
$$
p_\lambda(t)=\frac{\lambda}{\pi}\left(\frac{\sin\lambda t}{\lambda t}\right)^2,\qquad
K_\lambda(y)=(1-|y|/(2\lambda))_+.
$$
由区间示性函数的卷积或直接逆变换，$\widehat p_\lambda=K_\lambda$，其中 $\widehat u(y)=\int e^{-iyt}u(t)dt$。$p_\lambda$ 非负且积分 $1$。题面 $k_\lambda/\sqrt{2\pi}$ 的积分实际为 $1/2$，其 Fourier 变换为 $\tfrac12(1-|y|/(4\lambda))_+$。下面在固定此约定下使用正确配对，右端的系数和指数也随逆变换约定确定。

定义 $a,A(\cdot)$ 如题。令 $\varepsilon>0$，则 $u_\varepsilon(t)=(a(t)-A(t))e^{-\varepsilon t}$ 可积，且
$$
\widehat u_\varepsilon(y)=f(1+\varepsilon+iy)-\frac{A}{\varepsilon+iy}.
$$
由 Fourier 逆变换及 Fubini，
$$
(p_\lambda*u_\varepsilon)(x)
=\frac1{2\pi}\int_{-2\lambda}^{2\lambda}
e^{ixy}K_\lambda(y)\widehat u_\varepsilon(y)\,dy.
$$
紧集上的一致收敛使右端在 $\varepsilon\downarrow0$ 时收敛至把 $\widehat u_\varepsilon$ 换成 $g$ 的积分。另一方面，$a\ge0$，故卷积中的 $p_\lambda(x-t)a(t)e^{-\varepsilon t}$ 单调增至 $p_\lambda(x-t)a(t)$。常数项由支配收敛处理，右端有限保证前一极限有限。于是
$$
(p_\lambda*a)(x)
=A\int_{-\infty}^x p_\lambda(t)\,dt
+\frac1{2\pi}\int_{-2\lambda}^{2\lambda} e^{ixy}K_\lambda(y)g(y)\,dy.
$$
第二项由 Riemann–Lebesgue 引理趋于 $0$。故 $(p_\lambda*a)(x)\to A$ 对每个 $\lambda>0$ 成立，特别有 $A\ge0$。

对 $x>0$、$0<h<1$，单调性给出 $a(x+h)\ge e^{-h}a(x)$。取任一 $\lambda>0$，有
$$
(p_\lambda*a)(x)\ge a(x)\int_0^1 p_\lambda(-h)e^{-h}\,dh.
$$
右侧积分严格正，左侧在 $x$ 足够大时有界。$a$ 在有界区间上也因 $\varphi$ 单调而有界。上述比较式还给出 $a(x+h)-a(x)\ge-\|a\|_\infty(1-e^{-h})$，故 $a$ 缓减。

最后取 $p=\sum_{n\ge1}2^{-n}p_n$，在 $L^1$ 中收敛且积分为 $1$。$\widehat p(y)=\sum_{n\ge1}2^{-n}K_n(y)>0$ 对所有 $y$ 成立，又由 $a$ 有界及逐项极限得 $(p*a)(x)\to A$。对 $p$ 和 $a$ 使用练习 6，得到 $a(x)\to A$，即 $\varphi(x)e^{-x}\to A$。

---
