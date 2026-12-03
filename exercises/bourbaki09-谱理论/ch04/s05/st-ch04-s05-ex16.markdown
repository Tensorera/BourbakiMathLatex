## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

**a)** 设 I = ]0, 1[。空间 H $^{1}$ (I) 包含于 C(Ī)。

**b)** 微分算子 $u\colon f\mapsto -if'$ （$\mathrm{L}^2 (\mathrm{I})$ 上以 $\mathcal{D}(\mathrm{I})$ 为定义域）是对称且可闭的。对所有 $f\in \mathrm{dom}(u^{*})$ ，导出广义函数 $f'$ （由 $f$ 导出）属于 $\mathrm{L}^2 (\mathrm{I})$ ，且我们有 $u^{*}(f) = if'$ 。

**c)** $\overline{u}$ 的亏空间都是 1 维的；由此给出 $\overline{u}$ 的所有自伴扩张的一个明显描述。

## 解答

**a)** 若 $f\in H^1(0,1)$，其分布导数 $g=f'$ 属于 $L^2(0,1)$。绝对连续函数 $G(t)=\int_0^t g(s)\,ds$ 的分布导数为 $g$，故 $f-G$ 是常数分布。因此 $f$ 有延拓到 $[0,1]$ 的唯一连续代表，且 $|f(t)-f(s)|\le\|f'\|_2|t-s|^{1/2}$。

**b)** 分部积分表明 $-i\,d/dx$ 在测试函数域上对称，因稠定对称而可闭。按本书内积第一变量共轭线性的约定，对测试函数 $\varphi$，
$$
\langle u\varphi,f\rangle
=i\int_0^1\overline{\varphi'}f
=\langle\varphi,-if'\rangle
$$
在分布意义成立。这便说明 $f\in\operatorname{dom}u^*$ 当且仅当 $f'\in L^2$，且 $u^*f=-if'$。印本最后的 $+i$ 与起始算子的 $-i$ 不相容。

**c)** $u$ 的图范数等价于 $H^1$ 范数，故其闭包的域是 $H_0^1(0,1)=\{f\in H^1:f(0)=f(1)=0\}$，由一维零延拓和测试函数逼近可得后一等式。两个亏空间 $\ker(u^*-i)$ 与 $\ker(u^*+i)$ 分别由 $e^{-x}$ 与 $e^x$ 张成，皆为一维。为明确给出全部扩张，对 $f,g\in H^1$ 计算边界形式
$$
\langle f,u^*g\rangle-\langle u^*f,g\rangle
=-i\big(\overline{f(1)}g(1)-\overline{f(0)}g(0)\big).
$$
迹映射 $f\mapsto(f(0),f(1))$ 满射到 $\mathbb C^2$，核为最小闭算子的域。落在 $u^*$ 中的扩张的伴随，对应于边界子空间在上述形式下的正交空间；因此自伴扩张对应于与其正交空间相等的边界子空间。这些恰是一维直线 $\{(z,e^{i\theta}z):z\in\mathbb C\}$，其中 $0\le\theta<2\pi$。故全部域是 $\{f\in H^1:f(1)=e^{i\theta}f(0)\}$，算子在其上作用为 $-if'$。

---
