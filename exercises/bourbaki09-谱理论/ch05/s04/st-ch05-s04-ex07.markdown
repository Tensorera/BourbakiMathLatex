## 题面

对每个整数 $n \geqslant 1$ ，我们用 $\mu_n$ 表示 $\mathbf{C}$ 上群 $\mathbf{U}(\mathbf{C}^n) \subset \mathrm{GL}(\mathbf{C}^n)$ 的规范化哈尔测度在迹映射 $g \mapsto \mathrm{Tr}(g)$ 下的像；它是总质量为 1 的紧支集测度。

**a)** 设 $a$ 与 $b$ 为自然数，满足 $a + b \leqslant n$ 。我们有

$$
\int_ {\mathbf {C}} z ^ {a} \overline {{z}} ^ {b} d \mu_ {n} (z) = \left\{ \begin{array}{l l} 0 & \text{若 } a \neq b \\ a! & \text{若 } a = b. \end{array} \right.
$$

**b)** 测度序列 $(\mu_{n})_{n\geqslant1}$ 狭收敛于实向量空间 C 上协方差为 $\mathrm{Q}(z)=|z|^{2}$ 的高斯测度。

## 解答

**(a)** 记 $V=\mathbb C^n$。将酉群元素乘以单位标量不改变 Haar 测度，故当 $a\ne b$，积分因获得因子 $e^{it(a-b)}$ 而为零。若 $a=b$，积分为字符 $\chi_{V^{\otimes a}}$ 的平方范数，即 $\dim\operatorname{End}_{U(n)}(V^{\otimes a})$。Schur–Weyl 对偶性表明这个交换子由置换张量因子的算子张成；当 $n\ge a$ 时，这些算子线性无关，因为它们把 $e_1\otimes\cdots\otimes e_a$ 送到互不相同的基向量。因此维数是 $a!$，且题设 $2a\le n$ 足够。

**(b)** 二阶矩对充分大的 $n$ 恒为 $1$，故由 Markov 不等式概率测度族紧。任取弱收敛子序列。利用更高偶阶矩的一致有界性作截断，(a) 的每个固定混合矩都传递给极限。密度 $\pi^{-1}e^{-|z|^2}$ 的标准复高斯通过极坐标正好有这些混合矩。它们唯一确定概率测度：已知 $|z|^{2k}$ 的矩为 $k!$，故任一这样的测度对 $0<s<1$ 有 $\int e^{s|z|^2}=1/(1-s)$（展开后单调收敛）。于是实二维特征函数可逐项展开，且各项由这些矩唯一决定。每个子序列极限相同，所以整个序列弱收敛。极限按复范数归一化有 $\mathbb E|Z|^2=1$，两个实坐标各为方差 $1/2$ 的独立高斯。

---
