## 题面

**第 2 题**

设 A 为诺特环，B 为忠实平坦的 A-代数。则有 $\mathrm{dh(A)}\leqslant \mathrm{dh(B)}$。

## 解答

若 $\operatorname{dh}(B)=\infty$，不等式自动成立。否则记它为 $d$。给任一有限生成 $A$-模取有限自由模逐级构成的分解（由 $A$ Noether，此处只需前 $d$ 级）。其第 $d$ 个合冲模 $P$ 在张量 $B$ 后变为投射模，因为张量正合且 $\operatorname{pd}_B(B\otimes_A M)\le d$。平坦性由忠实平坦扩张下降，故 $P$ 平坦。它有限呈示，所以投射，得到 $\operatorname{pd}_A M\le d$。对于 $d=0$ 直接取 $P=M$ 即可。

因此每个循环模 $A/I$ 的投射维数至多 $d$，这已经控制所有模：对任意 $N$，在一个内射分解中取第 $d$ 个余合冲模 $Q$，有 $\operatorname{Ext}^1_A(A/I,Q)=\operatorname{Ext}^{d+1}_A(A/I,N)=0$ 对所有理想 $I$ 成立。由 Baer 判据，$Q$ 内射，故所有 $N$ 的内射维数至多 $d$，等价于 $\operatorname{dh}(A)\le d$。

---
