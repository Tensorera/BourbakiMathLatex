## 题面

¶ 设 A 为诺特局部环，m 为其极大理想。

a) 证明如果 $0 < \mathrm{dh}(\mathbf{A}) < \infty$ ，则在 $\mathfrak{m} - \mathfrak{m}^2$ 中存在一个非零因子元素（如习题 11，a) 中那样证明，否则 $\mathfrak{m}$ 将与 $\mathbf{A}$ 相伴，由此得到一个正合列

$$
0 \to k \to \mathbf {A} \to \mathbf {N} \to 0;
$$

利用习题 16（第 203 页）得出矛盾。）

b) 对任意整数 n，证明 dh(A) = n 当且仅当存在一个对 A 完全切割的、生成 m 的序列 $(x_{1}, \ldots, x_{n})$ （对 n 归纳论证，利用 a) 以及习题 14，第 203 页）。

一个局部环被称为正则的，如果它是诺特的并且具有有限的同调维数。

## 解答

**(a)** 令 $n=\mathrm{dh}(A)$。第 8 节习题 16(b) 给出 $\operatorname{dp}_A k=n$。若 $\mathfrak m$ 是 $A$ 的一个相伴素理想，则有 $0\to k\to A\to N\to0$。对任意系数模 $T$，因 $n>0$ 且 $\mathrm{dh}(A)=n$，两端 $\operatorname{Ext}_A^n(A,T)$、$\operatorname{Ext}_A^{n+1}(N,T)$ 都为零，于是 $\operatorname{Ext}_A^n(k,T)=0$，矛盾。因此所有相伴素理想都真包含于 $\mathfrak m$。又 $n>0$ 使 $A$ 不是域，故 Nakayama 引理给出 $\mathfrak m^2\subsetneq\mathfrak m$。对有限多个相伴素理想及 $\mathfrak m^2$（至多一个非素理想）用素理想回避，选出 $\mathfrak m\setminus\mathfrak m^2$ 中避开所有相伴素理想的 $x$。此 $x$ 即非零因子。

**(b)** 若 $n=0$，$k$ 投射，局部性使 $A=k$，空序列生成零极大理想。若 $0<n<\infty$，用 (a) 选 $x$，则第 8 节习题 14(d) 给出 $\mathrm{dh}(A/xA)=n-1$。归纳在商环中得到长为 $n-1$ 的极大理想正则生成序列。任意提升，再在前面放上 $x$，得 $A$ 的极大理想正则生成序列，故完全切割。

反过来，若有长为 $n$ 的完全切割生成序列，则 $K(x,A)$ 为 $k$ 的自由分解，模 $\mathfrak m$ 后微分都为零，最高次为 $k$。故 $\operatorname{dp}_A k=n$。再用第 8 节习题 16(b) 得 $\mathrm{dh}(A)=n$。

---
