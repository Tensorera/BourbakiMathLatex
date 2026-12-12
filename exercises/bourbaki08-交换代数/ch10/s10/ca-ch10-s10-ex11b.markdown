## 题面

**第 11 题**

设 A 为 Noether 局部环，M 为维数 d 的有限生成 A-模；假设 M 是 Buchsbaum 模（§ 2, 习题 7）。

**a)** 证明 $\mathrm{H}_{\mathrm{A}}^{i}(\mathrm{M})$ 被 $m_{A}$ 零化（对 $i \neq d$）（先处理 d = 1 的情形，再对 d 作归纳）。

**b)** 设 $x$ 为关于 $\mathfrak{m}$ 的一个割元素；对 $0 \leqslant i \leqslant d - 2$ 定义正合序列 $0 \to \mathrm{H}_{\mathrm{A}}^{i}(\mathrm{M}) \to \mathrm{H}_{\mathrm{A}}^{i}(\mathrm{M}/x\mathrm{M}) \to \mathrm{H}_{\mathrm{A}}^{i+1}(\mathrm{M}) \to 0$。

**c)** 证明公式 $i(\mathrm{M}) = \sum_{i=0}^{d-1} \binom{d-1}{i} \lg(\mathrm{H}_{\mathrm{A}}^i(\mathrm{M}))$（对整数 $d \geqslant 1$ 作归纳，利用 $b$ ) 与 § 2 习题 8, $d$）。

## 解答

记 $T=H^0_{\mathfrak m}(M)$，$H^i=H_{\mathfrak m}^i$。对 $d>0$，任何参数元 $x$ 以及它的任意正幂都是部分参数序列；Buchsbaum 的弱正则条件给 $0:_M x^n=0:_M\mathfrak m$。故 $T=0:_M\mathfrak m$（$T$ 中每元被某个 $x^n$ 杀掉，反包含显然）。同时 $x$ 在 $\overline M=M/T$ 上正则，因为 $xm\in T$ 会推出 $x^2m=0$，故 $m\in T$。由同一推理，$T\cap x^nM=0$。

**a)** $d=1$ 时前段已证；高于维数的项本来为零。设 $d>1$，取参数元 $x$。$M/x^nM$ 对每个 $n\ge1$ 都是维数 $d-1$ 的 Buchsbaum 模。又 $\overline M/x^n\overline M$ 是 $M/x^nM$ 模掉有限长度子模 $T$ 的商，故高次局部上同调不变，零次是原零次的商。因此归纳给 $\mathfrak mH^j(\overline M/x^n\overline M)=0$ 对 $j<d-1$。从 $0\to\overline M\xrightarrow{x^n}\overline M\to\overline M/x^n\overline M\to0$ 的长列知，对于 $1\le i<d$，$0:_{H^i(M)}x^n$ 是 $H^{i-1}(\overline M/x^n\overline M)$ 的商，因而被 $\mathfrak m$ 零化。取遍 $n$，左侧并为整个 $H^i(M)$，因为该上同调为 $\mathfrak m$-幂挠。零次见开头，$d=0$ 时结论由维数消失立即成立。

**b)** 用同一长列在 $n=1$ 取 $i\le d-2$。对 $i\ge1$，刚证的两次乘 $x$ 均为零，且扔掉 $T$ 不改变高次，得题示列。对 $i=0$，有
$$
0\to T\to H^0(M/xM)\to H^0(\overline M/x\overline M)\to0,
$$
而最后一项由正则元长列等于 $0:_{H^1(M)}x=H^1(M)$。所以同样得到题示列，首箭头是商映射诱导，尾箭头为相应长列的连接映射。

**c)** 当 $d=1$，选参数 $x$；$T\cap xM=0$ 给 $\ell(M/xM)=\ell T+\ell(\overline M/x\overline M)$，而后一长度等于重数，因为 $x$ 在 $\overline M$ 上正则，且 $T$ 维数为零。故 $i(M)=\ell H^0(M)$。对 $d>1$，§2 习题 8(d) 给 $i(M)=i(M/xM)$；将维数 $d-1$ 的公式及 b) 中的长度相加应用于右边，可得
$$
i(M)=\sum_{j=0}^{d-2}\binom{d-2}{j}\bigl(\ell H^j(M)+\ell H^{j+1}(M)\bigr)
=\sum_{i=0}^{d-1}\binom{d-1}{i}\ell H^i(M).
$$
其中各长度有限也由 b) 与归纳得到：较低维商的各项长度有限，所以两侧注入与被商模长度都有限。

---
