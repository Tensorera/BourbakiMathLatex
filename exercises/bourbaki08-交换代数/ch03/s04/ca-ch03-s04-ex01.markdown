## 题面

**第 1 题**

设 A 为交换环，带滤过 $(a_{n})_{n\geq0}$ 且关于此滤过是 Hausdorff 且完备的，满足 $a_{0}=A$。令 M、$M'$、N 为三个 A-模，每个都赋予由 A 上滤过诱导的滤过以及由该滤过定义的拓扑；记 $\overline{M}=M/a_{1}M$、$\overline{M}'=M'/a_{1}M'$、$\overline{N}=N/a_{1}N$。令 $f: M\times M'\to N$ 为双线性映射，$\bar{f}: \overline{M}\times\overline{M'}\to\overline{N}$ 为由 f 取商得到的 $(A/a_{1})$-双线性映射。令 $y\in N$、$\bar{x}\in\overline{M}$、$\bar{x}'\in\overline{M'}$ 满足：(1) $\bar{f}(\bar{x},\bar{x}')$ 是 y 在 $\bar{y}$ 中的类 $\overline{N}$；(2) $\overline{N}$ 的每个元素都可写成

$$
\bar {f} (\overline {{{x}}}, \overline {{{z}}} ^ {\prime}) + \bar {f} (\overline {{{z}}}, \overline {{{x}}} ^ {\prime}),
$$

其中 $\bar{z} \in \overline{\mathbf{M}}$，$\bar{z}' \in \overline{\mathbf{M}}'$。证明若 N 是 Hausdorff 的且 M、M' 完备，则存在 $x \in \bar{x}$ 和 $x' \in \bar{x}'$，使得 $f(x, x') = y$（仿照 Hensel 引理的证明作归纳）。在什么条件下 $x$ 和 $x'$ 被唯一确定？

## 解答

选初始提升 $x_1,x_1'$，其误差在 $\mathfrak a_1N$。若已取 $x_n,x_n'$ 使 $y-f(x_n,x_n')\in\mathfrak a_nN$，模 $\mathfrak a_1$ 的满射条件表明线性映射
$$
L_n(z,z')=f(x_n,z')+f(z,x_n')
$$
的像与 $\mathfrak a_1N$ 之和等于 $N$。将这个等式乘 $\mathfrak a_n$，有 $\mathfrak a_n\mathfrak a_1\subseteq\mathfrak a_{n+1}$，所以可取 $z\in\mathfrak a_n M$、$z'\in\mathfrak a_nM'$，使 $L_n(z,z')$ 模 $\mathfrak a_{n+1}N$ 等于误差。把提升改为 $x_n+z,x_n'+z'$，新增二次项 $f(z,z')\in\mathfrak a_{2n}N\subseteq\mathfrak a_{n+1}N$，因而得到下一步。两列 Cauchy，取其极限 $x,x'$，仍在原剩余类中。双线性映射连续，因为 $\mathfrak a_nM$ 或 $\mathfrak a_nM'$ 中的因子使输出在 $\mathfrak a_nN$。误差趋于零且 $N$ 分离，故 $f(x,x')=y$。

一个直接的唯一性条件是 $M,M'$ 分离，且对每个 $n\ge1$，用初始提升定义的线性化
$$
(\mathfrak a_nM/\mathfrak a_{n+1}M)\oplus
(\mathfrak a_nM'/\mathfrak a_{n+1}M')
\longrightarrow \mathfrak a_nN/\mathfrak a_{n+1}N
$$
单射。它与初始提升的选法无关，因为不同提升之差有阶至少 $1$。两解之间若已有阶至少 $n$ 的差，双线性展开及单射性令其有阶至少 $n+1$；从 $n=1$ 归纳即得唯一。题设的满射条件本身不足：取 $A=k[[t]]$、$M=M'=N=A$，$f$ 为乘法，$y=1$，两剩余类都是 $1$。每个 $u\in1+tA$ 都给出解 $(u,u^{-1})$。

---
