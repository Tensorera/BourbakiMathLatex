## 题面

**第 8 题** ¶

设 A 为 Noether 局部环，M 为有限生成 A-模。我们打算证明下列两个条件的等价性：

**(i)** M 是 Buchsbaum 模；

**(ii)** 存在一个正整数 $i(M)$ ，使得有 $\lg(M/qM)-e_{\mathfrak{q}}(M)=i(M)$ （对每个理想 $\mathfrak{q}\subset\mathfrak{m}_{A}$ ，它使 $M/qM$ 具有有限长度）。

**a)** 在条件 (i) 之下，设 x 为对 M 割的一个序列，并用 x 表示它所生成的理想。利用习题 6, d) 的记号，证明等式 $\lg(\mathrm{M}/x\mathrm{M}) - e_{\mathfrak{x}}(\mathrm{M}) = \lg(\mathrm{K}_{n})$ 。设 $\mathbf{x}'$ 为对 M 割的另一个序列，并设 $\mathrm{K}_{n}^{\prime}$ 为相应的模；证明等式 $\lg(\mathrm{K}_{n}) = \lg(\mathrm{K}_{n}^{\prime})$ （对 $n$ 用归纳法推理，考虑一个元素 $t$ （属于 $\mathfrak{m}_{\mathrm{A}}$ ），使得序列 $(x_{1},\ldots,x_{n-1},t)$ 与 $(x_{1}',\ldots,x_{n-1}',t)$ 都对 M 割）。

**b)** 我们假设条件 (ii) 成立。设 $\mathbf{x} = (x_{1}, \ldots, x_{n})$ 为对 M 的一个极大割序列，并设 $M_{n} = \mathrm{M}/(x_{1}\mathrm{M} + \ldots + x_{n-1}\mathrm{M})$ ；对序列 x 与 $(x_{1}, \ldots, x_{n-1}, x_{n}^{2})$ 应用习题 6, d) 的公式（并注意到习题 6, e)），证明有 $\operatorname{Ker}(x_{n})_{\mathrm{M}_{n}} = \operatorname{Ker}(x_{n}^{2})_{\mathrm{M}_{n}}$ 。最后由习题 7, d) 得出结论）。

**c)** 为使 M 是 Buchsbaum 模，必要且充分的是 $\widehat{\mathbf{M}}$ 也是 Buchsbaum 模；此时我们有 $i(\widehat{\mathbf{M}}) = i(\mathbf{M})$ 。

**d)** 设 M 为 Buchsbaum 模，$(x_{1},\ldots,x_{p})$ 为 $\mathfrak{m}_{A}$ 中元素组成的对 M 割的一个序列，且 $p<\dim(M)$ ；证明我们有 $i(\mathrm{M}/(x_{1}\mathrm{M}+\ldots+x_{p}\mathrm{M}))=i(\mathrm{M})$ （利用 a) 中给出的 $i(\mathrm{M})$ 的表达式）。

## 解答

(ii) 的 $\mathfrak q$ 应是由极大割序列生成的参数理想，且 $i(M)$ 可为零。对任意有限余长理想的字面说法，即使正规局部环 $k[[x,y]]$ 也不成立：$\mathfrak m$ 的长度与重数之差为 $1-1=0$，$\mathfrak m^2$ 的为 $3-4=-1$。

**a)** 对极大割序列，习题 6(d) 的 $K_i$ 都被 $\mathfrak m$ 杀掉。对 $i<n$，尾序列非空，在 $K_i$ 上乘法全为零，故 Euler 特征为零。最后一项为 $\ell K_n$，并用习题 5 将总 Euler 特征等同重数。对固定的前 $n-1$ 项，末核正是一维商的有限长度挠子模，因习题 7(d) 的维数一论证已表明它被 $\mathfrak m$ 杀掉。因此可以把末项换成同时适合两组前缀的公共参数 $t$（用素避取）。把这个 $t$ 移到第一项，长度与重数不变。商 $M/tM$ 仍 Buchsbaum，维数少一，且末核公式沿用。于是一维基底和归纳给两组常数相等。

**b)** 对 $\mathbf x$ 与末项平方的序列分别应用 6(d)。将前 $n-1$ 项贡献之和记为 $L$，最后两种核长度记为 $a,b$。由 6(e)，两个差分别为 $L+a$ 与 $2L+b$。每个构成 $L$ 的 Euler 特征非负，由习题 5（尾部至少有支撑维数那么多参数），且 $\ker x_n\subseteq\ker x_n^2$ 给 $b\ge a$。两常数相等迫使 $b=a$，故两核相等。习题 7(d) 给结论。

**c)** 完备化保持长度、维数及 Hilbert–Samuel 函数。反向比较时，任取 $\widehat M$ 上参数理想 $\widehat{\mathfrak q}$，取足够大的 $N$ 使 $\widehat{\mathfrak m}^N\widehat M\subset \widehat{\mathfrak q}\widehat M$。用 $A$ 中元素模 $\widehat{\mathfrak m}^{N+1}$ 近似这组参数。误差的像落在 $\widehat{\mathfrak m}\widehat{\mathfrak q}\widehat M$，故 Nakayama 使新参数生成相同子模。若两个理想在模上的一次乘积相等，由可交换乘法归纳各次乘积都相等。因此长度差与重数都可用 $A$ 中参数产生，从而常数同值。

**d)** 将给定部分割序列补成极大序列。$M$ 及所取商按 a) 计算时，由于还有至少一个参数，均使用同一个最终的一维商和同一个最后参数，其最后核相同，因此常数相同。维数零时，按空参数组令 $i(M)=0$。

---
