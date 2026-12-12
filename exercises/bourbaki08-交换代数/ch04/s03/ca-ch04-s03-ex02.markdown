## 题面

**第 2 题**

在型为 $\Delta$ 的分次环 A 中（其中 $\Delta$ 无挠），设 p 是 A 的素理想集的一个极小元，它必然是分次的（习题 1）。证明对每个齐次元素 $t \in p$ ，存在齐次元素 $s \notin p$ 及整数 n > 0 使 $st^{n} = 0$ 。由此把命题 3、4 和 5 推广到未必 Noether 的分次环（采用 §2 习题 12 与 20 中的定义）。

## 解答

在 $A_\mathfrak p$ 中，极小性使 $\mathfrak pA_\mathfrak p$ 为唯一素理想和零根。因此 $t^n/1=0$ 对某个 $n>0$，即有 $s\notin\mathfrak p$ 使 $st^n=0$。因 $t$ 齐次，各齐次分量 $s_d t^n$ 次数不同而分别为零；$\mathfrak p$ 分次，故至少一个 $s_d\notin\mathfrak p$，取它作为齐次的 $s$。

**命题 3 的推广。** 不必假设 Noether。由第 1 题，任何 $\mathfrak q\in\operatorname{Ass}_f(M)$ 分次。对任意齐次 $a\in\mathfrak q$，由 §1 第 17 题的倍乘判据，它不是单射倍乘，故按假设 $a\in\mathfrak p$。反向，$\mathfrak p$ 的齐次元是殆幂零倍乘，依同一判据在每个 $\mathfrak q$ 内。故 $\mathfrak q=\mathfrak p$。$M\ne0$ 使弱伴随集合非空，故 $\mathfrak p$ 素且 $0$ 为其准素子模。

**命题 4 的推广。** $\mathfrak p$ 的最大分次子理想 $\mathfrak p^{\mathrm h}$ 为素，由第 1 题开头。若 $N$ 为 $\mathfrak p$-准素，令 $N^{\mathrm h}$ 是其最大分次子模。对 $\mathfrak p^{\mathrm h}$ 中齐次 $t$，每个齐次 $x$ 的某个 $t$ 幂落在 $N$，且齐次，所以落在 $N^{\mathrm h}$。对一元素的有限个分量取统一指数，得该倍乘殆幂零。若齐次 $s\notin\mathfrak p^{\mathrm h}$ 且 $sx\in N^{\mathrm h}$，则 $s$ 零化模 $N$ 的每个齐次分量；因 $s\notin\mathfrak p$ 单射，故各分量早已在 $N^{\mathrm h}$。于是对 $M/N^{\mathrm h}$ 用推广后的命题 3，得到 $\mathfrak p^{\mathrm h}$-准素。

**命题 5 的推广。** 对有限准素分解，逐项取最大分次子模，仍保持分次 $N$，且交仍为 $N$。若原分解既约，其根是 $\operatorname{Ass}_f(M/N)$，由第 1 题已分次，故新分量的根不变；§2 第 20 题使分解仍既约。若某根在弱伴随集中极小，原与新分量都等于 $N$ 在该素处的饱和，因为局部化只保留这个根（同第 20 题），故原分量自身已分次。

---
