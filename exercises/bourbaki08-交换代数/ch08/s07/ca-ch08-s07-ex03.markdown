## 题面

**第 3 题**

设 $k$ 为一个域，$f_{1},...,f_{r}$ 为分次环 $k[X_{1},...,X_{n}]$ 中构成完全相交序列的齐次元素。称商环

$$
\mathbf {H} = k [ \mathrm{X} _ {1},..., \mathrm{X} _ {n} ] / (f _ {1},..., f _ {r})
$$

是分次完全相交环。设 I 为环 $\mathbf{H} = k[\mathbf{X}_1, \ldots, \mathbf{X}_n] / (f_1, \ldots, f_r)$ 的非零分次理想，并赋予其商分次。证明有 $\dim(\mathbf{I}) = \dim(\mathbf{H})$。推出或者 $\dim(\mathbf{H}/\mathbf{I}) < \dim(\mathbf{H})$，或者 $\dim(\mathbf{H}/\mathbf{I}) = \dim(\mathbf{H})$ 且 $c_{\mathbf{M}/\mathbf{I}} < c_{\mathbf{M}}$（$\S 4, \text{n}^{\circ} 2$）。（考虑由 $s \in \mathbf{H}$ 中满足 $s.\mathbf{I} = \{0\}$ 的元素构成的理想 b，并证明若 $\dim(\mathbf{I}) < \dim(\mathbf{H})$，则 b 含有一个非零因子元素；证明方法是考察 b 相对于 H 的极小素理想及 $\mathbf{H}_{+} = \mathbf{H}_{\geqslant 1}$ 的位置。））

## 解答

设 $d=\dim H=n-r$。多项式环是 Cohen–Macaulay，商掉正则序列后 $H$ 仍 Cohen–Macaulay，且各极小素均为高度 $r$ 的方程分支，故都为 $d$ 维；这里可在原多项式环用正则序列的高度公式与等维性。$H$ 没有嵌入伴随素。非零子模 $I\subset H$ 存在伴随素，且其伴随素必属于 $\operatorname{Ass}(H)$，所以具有维数 $d$ 的支撑分支，得 $\dim I=d$。等价地，若 $\dim I<d$，$\operatorname{Ann}_H I$ 不含在任何极小素内，素避让给其中的非零因子，这会迫使 $I=0$。

用维数 $d$ 归一的 Hilbert 最高系数 $c_M=\lim_{T\to1}(1-T)^dP_M(T)$（当 $\dim M=d$）。对 $0\to I\to H\to H/I\to0$ 作 Hilbert 级数相加，$c_I>0$。于是若 $\dim(H/I)=d$，必有 $c_{H/I}=c_H-c_I<c_H$；否则就是另一情形。若记号 $c$ 以原多项式环的变量数作分母，则商去正则序列后可能两者都等于零，严格比较须用同一实际维数 $d$ 的最高项。

---
