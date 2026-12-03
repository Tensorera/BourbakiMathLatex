## 题面

设 $\Gamma(\mathbf{Z})$ 是 $\mathbf{Z}$ -模 $\mathbf{Z}$ 的伽马代数（练习 2）。对每个 $p \in \mathbf{N}$ ，令 $\mathrm{T}^{(p)} = \gamma_p(1)$ 。

a) 证明 $(\mathbf{T}^{(p)})_{p\in \mathbb{N}}$ 是 $\mathbf{Z}$ -模 $\Gamma (\mathbf{Z})$ 的一组基。证明存在唯一的同态 $\theta$ ，由代数 $\Gamma (\mathbf{Z})$ 到代数 $\Gamma (\mathbf{Z})\otimes \Gamma (\mathbf{Z})$ ，使得

$$
\theta \left(\mathrm{T} ^ {(p)}\right) = p! \mathrm{T} ^ {(p)} \otimes \mathrm{T} ^ {(p)}
$$

对所有 $p \in \mathbf{N}$ 成立。

b) 设 B 是一个交换环，H 是环 $\Gamma(\mathbf{Z})$ 到环 B 的同态组成的集合。证明对每个 $f \in H$，序列 $f(\mathrm{T}^{(p)})$ （$p \in N$）是 B 中元素的一个指数型序列。证明映射 $\varphi: f \mapsto (f(\mathrm{T}^{(p)}))_{p \in \mathbb{N}}$ 是 H 到 $\mathcal{E}(\mathbf{B})$ 上的双射（练习 1）。

c) 对 $f, g \in \mathbf{H}$，用 $f * g$ 表示 $\Gamma(\mathbf{Z}) \otimes \Gamma(\mathbf{Z})$ 到 $\mathbf{B}$ 中的同态，它由 $(f * g)(u \otimes v) = f(u)g(v)$ （对任意 $u, v \in \Gamma(\mathbf{Z})$）定义。验证对任意 $f, g \in \mathbf{H}$ 我们有

$$
\begin{array}{c} \varphi (f) + \varphi (g) = \varphi ((f * g) \circ \Delta), \\ \varphi (f) \varphi (g) = \varphi ((f * g) \circ \theta). \end{array}
$$

## 解答

**(a)** 第 2 题的标量关系给出 $\gamma_p(n)=n^pT^{(p)}$，而乘积关系为

$$
T^{(p)}T^{(q)}=\binom{p+q}{p}T^{(p+q)}.
$$

因此这些元素张成全代数。令 $D$ 为第 1 题所用 $\mathbf Q[t]$ 的子代数，以 $t^p/p!$ 为 $\mathbf Z$ 基。指数型序列 $(t^p/p!)_p$ 确定从 $\mathbf Z$ 到 $\mathcal E(D)$ 的线性映射，把 $1$ 送到该序列。第 2 题 (b) 给出同态 $\Gamma(\mathbf Z)\to D$，把 $T^{(p)}$ 送到 $t^p/p!$。后者线性无关，故 $T^{(p)}$ 是基。

在此基上定义 $\theta(T^{(p)})=p!T^{(p)}\otimes T^{(p)}$。它保持单位，且保持乘法，因为整数恒等式

$$
p!q!\binom{p+q}{p}^{\!2}
=\binom{p+q}{p}(p+q)!
$$

恰给出比较任意两个基元素时的系数。这也证明所求同态存在且唯一。

**(b)** 若 $f$ 是含幺环同态，则其在基元上的像满足乘积关系，且零次坐标为 $1$，所以为指数型序列。反过来，给定任一指数型序列 $a$，令 $f(T^{(p)})=a_p$ 并作 $\mathbf Z$-线性延拓。乘积关系保证它保持乘法，且 $a_0=1$ 保证它保持单位。两个构造互逆，故 $\varphi$ 为双射。

**(c)** 对 $T^{(p)}$，余积给出 $\sum_{r+s=p}T^{(r)}\otimes T^{(s)}$，故 $(f*g)\Delta$ 的对应坐标为 $\sum_{r+s=p}f(T^{(r)})g(T^{(s)})$。而 $(f*g)\theta$ 的对应坐标为 $p!f(T^{(p)})g(T^{(p)})$。它们分别是第 1 题的加法和乘法。

---
