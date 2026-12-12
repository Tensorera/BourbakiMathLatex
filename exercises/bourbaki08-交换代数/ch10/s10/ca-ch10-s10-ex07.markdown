## 题面

**第 7 题**

设 A 为环，M 为 $\Lambda$-模，$\mathbf{x} = (x_i)_{i \in I}$ 为 A 中元素的有限族。对每个整数 $n \geqslant 1$，用 $\mathbf{x}^n$ 表示族 $(x_i^n)_{i \in I}$。设 $\Delta(\mathbf{x})$ 为 $\mathrm{A}^{\mathrm{I}}$ 的一个自同态（由 $\Delta(\mathbf{x})(e_i) = x_i e_i$ 定义）。

**a)** 对每对整数 $(n, m)$（满足 $n \geqslant m$），证明映射

$$
\operatorname{Homgr} \left(\Lambda \left(\Delta \left(\mathbf {x} ^ {n - m}\right)\right), 1 _ {\mathrm{M}}\right): \mathbf {K} ^ {\bullet} \left(\mathbf {x} ^ {m}, \mathrm{M}\right) \longrightarrow \mathbf {K} ^ {\bullet} \left(\mathbf {x} ^ {n}, \mathrm{M}\right)
$$

定义复形的一个归纳系统；用 $\mathbf{K}^{\bullet}(\mathbf{x}^{\infty},\mathrm{M})$ 表示这个系统的极限，用 $\mathrm{H}^{\bullet}(\mathbf{x}^{\infty},\mathrm{M})$ 表示它的上同调。

**b)** 在 I 上选取一个全序。对 I 的每个子集 J，令 $x_{J} = \prod_{j \in J} x_{j}$。

对 $p \in \mathbf{Z}$，令 $\mathcal{C}^p = \bigoplus_{|J| = p} A_{x_J}$；对 $a \in A_{x_J}$（其中 $\text{Card}(J) = p$），令 $d^p(a) = \sum_{i \notin J} (-1)^{\varepsilon(J, i)} \frac{a}{1}$，这里取值于 $A_{x_{J \cup \{i\}}}$ 中，其中 $\varepsilon(J, i)$ 是 $J$ 中严格小于 $i$ 的元素的个数。证明 $(\mathcal{C}, d)$ 是一个复形，并定义一个从 $\mathbf{K}^\bullet(\mathbf{x}^\infty, M)$ 到复形 $\mathcal{C} \otimes_A M$ 上的典范同构。

## 解答

**a)** 在次数一用 $\Delta(\mathbf x^{n-m})$ 把基元 $e_i$ 送到 $x_i^{n-m}e_i$，故它把关于 $\mathbf x^n$ 的收缩微分变成关于 $\mathbf x^m$ 的收缩微分。取外幂即得 Koszul 链映射（逐项也可核算 $x_i^m x_i^{n-m}=x_i^n$）。当 $n=m$ 为恒等，且逐元指数相加给复合律。沿第一变量作 $\operatorname{Homgr}(-,M)$ 便得到题称归纳系统。

**b)** 以全序写外积基。第 $J$ 个直和项的传递映射 $m\to n$ 是乘 $x_J^{n-m}$，故其极限由阶段 $m$ 的 $u\mapsto u/x_J^m$ 识别为 $M_{x_J}$；空集时就是 $M$。Koszul 余链微分从 $J$ 到 $J\cup\{i\}$ 是乘 $x_i^m$ 再乘符号 $(-1)^{\varepsilon(J,i)}$。所以在极限中它变成带该符号的局部化，因为
$$
\frac{x_i^m u}{(x_Jx_i)^m}=\frac{u}{x_J^m}.
$$
因此这些逐项识别组成与微分相容的规范同构。$d^{p+1}d^p=0$ 也可直接看出：插入两个不同指标的两种顺序给相反符号，目标局部化映射相同。

---
