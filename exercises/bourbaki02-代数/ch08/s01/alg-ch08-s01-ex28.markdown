## 题面

设 B 是环，A 是 B 的一个子环，x 是 B 的一个元素，使得 $A + Ax = A + xA$ ，且环 B 由 $A \cup \{x\}$ 生成。

a) 设 M 是诺特的左 A-模；证明 B-模 $\mathrm{M}_{(\mathrm{B})} = \mathrm{B} \otimes_{\mathrm{A}} \mathrm{M}$ 是诺特的。特别地，若环 A 是左诺特的，则 B 亦然。

b) 设 A-模 M 有有限长度 n；证明 $\mathrm{M}_{(\mathrm{B})}$ 的每个 B-子模都容许一个基数 $\leqslant n$ 的生成子集（改编 VIII, p. 6 的定理 1 的证明）。

## 解答

给 $B$ 赋予次数过滤 $B_d=\sum_{i\le d}Ax^i=\sum_{i\le d}x^iA$。这两个表达式由 $A+Ax=A+xA$ 反复移项得到，且 $B$ 由这些 $B_d$ 穷尽。更确切地，对 $a\in A$ 可写 $x^d a=b x^d$ 模 $B_{d-1}$，其中 $b\in A$，这是连续 $d$ 次用 $xA\subset A+Ax$。

令 $F_d$ 为 $B_d\otimes_A M$ 在 $B\otimes_A M$ 中的像，置 $F_{-1}=0$。对任一 $B$-子模 $N$，记
$$
C_d=\{m\in M:\ x^d\otimes m\in (N\cap F_d)+F_{d-1}\}.
$$
这是 $A$-子模：对 $a\in A$，用 $x^d a=b x^d$ 模 $B_{d-1}$，左乘某个见证元以 $b$，便给出 $a m$ 的见证。再由左乘 $x$，得到 $C_d\subset C_{d+1}$。

**a)** 若 $M$ 诺特，$(C_d)$ 平稳，每个商 $C_d/C_{d-1}$ 有限生成，只有有限多个此类商非零。从其各有限生成元的代表 $m$ 选取 $y_{d,m}\in N\cap F_d$，使 $y_{d,m}=x^d\otimes m$ 模 $F_{d-1}$。这些元素生成 $N$。事实上，给定 $y\in N\cap F_d$，按 $B_d$ 的右系数表达式可将其模 $F_{d-1}$ 写成 $x^d\otimes m$，$m\in C_d$。把 $m$ 表成前 $d$ 层所选代表的 $A$-线性组合，先以 $x$ 的适当幂将见证移到第 $d$ 层，再用 $x^d a=b x^d$ 模低次实现系数乘法。由此减去一个所选元素的 $B$-线性组合，剩余属于 $N\cap F_{d-1}$，按 $d$ 归纳即得。因此每个 $N$ 有限生成，$B\otimes_A M$ 诺特。取 $M=A$ 得环的结论。

**b)** 若 $\ell_A(M)=n$，每个非零 $C_d/C_{d-1}$ 可取至多其长度个生成元（沿合成列逐级提升一个简单商的生成元）。全部这些长度相加不超过 $n$，故 a) 的构造给出至多 $n$ 个 $B$-生成元。

---
