## 题面

设 E 是复希尔伯特空间。令 u 和 v 为 E 的正自同态。

**a)** 对每个满足 $0 < p < 1$ 的实数 p 以及每个 $x \in R_{+}$，有

$$
x ^ {p} = \frac {\sin (p \pi)}{\pi} \int_ {0} ^ {+ \infty} t ^ {p} \left(\frac {1}{t} - \frac {1}{t + x}\right) d t.
$$

**b)** 假设 $u \leqslant v$。对每个实数 $p$，满足 $0 < p < 1$，有 $u^p \leqslant v^p$。（使用 I 第 119 页引理 14 的 b) 和上一问。）

**c)** 令 $n \in \mathbf{N}$。置 $a = v^{n/2} \circ u^n \circ v^{n/2}$，且 $b = (v^{1/2} \circ u \circ v^{1/2})^n$。若 $a \leqslant 1_{\mathrm{E}}$，则 $b \leqslant 1_{\mathrm{E}}$。

**d)** 假设 u 和 v 具有有限迹。对每个整数 $n \in N$，有

$$
\operatorname{Tr} \left(\left(v ^ {1 / 2} \circ u \circ v ^ {1 / 2}\right) ^ {n}\right) \leqslant \operatorname{Tr} \left(v ^ {n / 2} \circ u ^ {n} \circ v ^ {n / 2}\right).
$$

（令 $a$ 和 $b$ 如问题 $c$ 所定义；利用 IV 第 161 页引理 5，把问题归结为证明 $\widehat{\Lambda}^{n}b$ 的最大特征值小于 $\widehat{\Lambda}^{n}a$ 的最大特征值；以 $\widehat{\Lambda}^{n}\mathrm{E}$ 替代 E，并以 $u$、$v$ 分别替换为 $\widehat{\Lambda}^{n}u$、$\widehat{\Lambda}^{n}v$，然后应用上一问。）

## 解答

a) 对 $x>0$ 用 $t=xs$，右端变为 $x^p$ 乘 $(\sin p\pi)/\pi\int_0^\infty s^{p-1}(1+s)^{-1}\,ds$，该积分为 Beta 积分 $\Gamma(p)\Gamma(1-p)=\pi/\sin(p\pi)$。$x=0$ 直接成立。

b) 正可逆算子的逆反转顺序：对 $0<A\le B$，先对 $A^{-1/2}BA^{-1/2}\ge1$ 求逆再合同即得。故 $(t+v)^{-1}\le(t+u)^{-1}$。a) 的积分可在有界正算子函数演算中按范数积分，近零由常数乘 $t^{p-1}$ 控制，无穷远由常数乘 $t^{p-2}$ 控制。对其取正序即得 $u^p\le v^p$。

c) $n=0,1$ 直接成立。若 $n>1$、$v$ 可逆，前提等价于 $u^n\le v^{-n}$，由 b) 的指数 $1/n$ 得 $u\le v^{-1}$，遂 $v^{1/2}uv^{1/2}\le1$，推出 $b\le1$。一般取 $v_\varepsilon=v+\varepsilon1$；令 $a_\varepsilon=v_\varepsilon^{n/2}u^n v_\varepsilon^{n/2}$，以 $\max(1,\|a_\varepsilon\|)^{-1/n}u$ 替代 $u$。此时满足可逆情形的前提，令 $\varepsilon\to0$ 即得结果。

d) 设 $n\ge1$，将 c) 应用到每个外幂 $\widehat\Lambda^k E$ 上的两个正算子 $\widehat\Lambda^k u,\widehat\Lambda^k v$。因为外幂保持复合和正算子实幂，且可用伸缩把 c) 写为 $\|b\|\le\|a\|$，得到 $\prod_{j=1}^k\lambda_j(b)\le\prod_{j=1}^k\lambda_j(a)$，特征值由大到小排列。若左端前 $k$ 项均非零，右端亦然，取对数并用引理 5 的递增凸函数 $\exp$，得前 $k$ 个特征值之和的相同不等式。若左侧的秩有限，就在最后一个非零特征值处截断；否则令 $k\to\infty$。于是得迹不等式。$n=0$ 在有限维是同一个单位算子的迹，在无限维只有取扩展正迹时才能解释为 $+\infty\le+\infty$。

---
