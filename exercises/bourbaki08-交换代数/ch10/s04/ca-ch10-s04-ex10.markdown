## 题面

**第 10 题** ¶

设 A 为 Noether 环，M 为有限生成 A-模。对每个整数 $n \geqslant 0$，用 $X_{n}$ 表示元素 $\mathfrak{p}$（属于 $\operatorname{Spec}(A)$，满足 $\dim_{A_{\mathfrak{p}}}(M_{\mathfrak{p}}) - \operatorname{prof}_{A_{\mathfrak{p}}}(M_{\mathfrak{p}}) \geqslant n$）所成的集合。设 $k$ 为一个整数 $\geqslant 0$。

**a)** 为使 M 满足性质 $S_{k}$（§ 1，习题 8），必须且只需 codim( $X_{n}$，Supp(M)) $\geqslant n + k$ 对每个 $n \geqslant 0$ 成立。

**b)** 假设 $X_{n}$ 在 $\operatorname{Spec}(A)$ 中对每个 $n \geqslant 0$ 都是闭的。设 p 为 $\operatorname{Supp}(M)$ 的一个元素。为使 $A_{p}$-模 $M_{p}$ 满足性质 $S_{k}$（§ 1，习题 8），必须且只需 $\operatorname{codim}(X_{n}^{\prime}, \operatorname{Supp}(M)) \geqslant n + k$ 对每个 $n \geqslant 0$ 以及每个分支 $X_{n}^{\prime}$（属于 $X_{n}$ 且包含 p）成立。

**c)** 假设环 A 可表现。由 b) 推出：A 中使 $M_{p}$ 满足性质 $S_{k}$ 的素理想 p 所成的集合在 Spec(A) 中是开的。

## 解答

**a)** 两处应取 $n\ge1$。若把 $n=0$ 代入，$X_0=\operatorname{Supp}M$ 余维零，会错误排除 $k>0$ 的所有非零 Macaulay 模。令 $d_\mathfrak p=\dim M_\mathfrak p$、$s_\mathfrak p=\operatorname{prof}M_\mathfrak p$。若有缺陷 $e=d_\mathfrak p-s_\mathfrak p>0$，$(S_k)$ 在该点等价于 $s_\mathfrak p\ge k$，亦即 $d_\mathfrak p\ge e+k$。当缺陷零时自动满足。对全体 $\mathfrak p$，把 $e$ 由所有 $1\le n\le e$ 测试，正好得到 $\inf_{\mathfrak p\in X_n}d_\mathfrak p\ge n+k$，左边就是沿支撑余维。

**b)** $\operatorname{Spec}A_\mathfrak p$ 的点是 $\mathfrak q\subset\mathfrak p$。在 $\mathfrak q$ 的进一步局部化维数和深度均和原来相同。闭集 $X_n$ 的一个分支与该局部谱相交恰当其泛点 $\mathfrak q_0$ 包含于 $\mathfrak p$，即分支包含 $\mathfrak p$。该支上 $\dim M_\mathfrak q$ 随特殊化不下降，故最小值在泛点，也就是原支撑中的分支余维。由 a) 得判据。

**c)** 对可表现环，本节命题 7 给每个 $X_n$ 闭。缺陷还有一致上界：表示 $A=R/I$，其中 $R$ Noether 正则。有限 $R$-模 $M$ 的局部投射维数在各点有限，且各“至多 $d$”集合为开（用有限表示 syzygy 的局部自由性）。由谱的准紧性得全局共同上界。Auslander–Buchsbaum 和 $\dim M_\mathfrak q\le\dim R_\mathfrak q$ 给缺陷不超过此界。所以只需删去有限多个 $X_n$ 中余维不够的闭分支，所得为开集，支撑外各零模点也自动满足。

---
