## 题面

设 $\mathbf{T}$ 与 $\mathbf{X}$ 为两个局部紧空间，$\lambda$ 为 $\mathbf{T}$ 上的正测度，$\mu$ 为 $\mathbf{X}$ 上的有界正测度且 $\mu(\mathbf{X}) = 1$。设 $f$ 为一个 $> 0$ 的数值函数（在 $\mathbf{T} \times \mathbf{X}$ 的每点），它与 $\log f$ 都关于测度 $\lambda \otimes \mu$ 可积。证明不等式

$$
\log \left(\int \exp (\int \log f d \mu) d \lambda\right) \leqslant \int (\log \int f d \lambda) d \mu
$$

并证明：除非 $f$ 等价于形如 $g \otimes h$ 的函数，否则等式不可能成立（对每个 $t \in \mathrm{T}$，对函数 $x \mapsto f(t,x) / (\int f(t,x)d\lambda (t))$ 应用几何平均不等式（Ch. IV, §6, 习题 7 d））。

## 解答

设 $a(x)=\int_T f(t,x)\,d\lambda(t)$，$b(t)=\exp\int_X\log f(t,x)\,d\mu(x)$。若 $\lambda=0$，两侧都是 $\log0=-\infty$，且所有函数在零乘积测度下等价。设 $\lambda\ne0$，则 $a$ 正且有限 $\mu$ 几乎处处。由 Fubini 和 Jensen，$b$ 正且有限于 $\lambda$ 几乎处处，且 $\int b\,d\lambda\le\iint f<\infty$。为验证 $\log a$ 可积，正部由 $a$ 控制，负部可选一个 $\lambda$ 测度 $c\in(0,\infty)$ 的紧集 $K$，由 Jensen 得
\[
\log a(x)\ge\log c+c^{-1}\int_K\log f(t,x)\,d\lambda(t),
\]
右边可积。写 $A=\int\log a\,d\mu$。对 $\lambda$ 几乎每个 $t$，几何平均不超过算术平均，故
\[
b(t)e^{-A}=\exp\int_X\log\frac{f(t,x)}{a(x)}\,d\mu(x)
\le\int_X\frac{f(t,x)}{a(x)}\,d\mu(x).
\]
按 $\lambda$ 积分，右边恰等于 1。取对数得所求。

等号要求几乎每个 $t$ 的 Jensen 不等式取等，严格凹性说明 $f(t,x)/a(x)$ 对 $\mu$ 几乎每个 $x$ 恒为 $b(t)e^{-A}$。由 Tonelli（第二因子有限）这就是 $f=(b e^{-A})\otimes a$ 在乘积测度下的等价。反向代入张量函数可见等号成立。

---
