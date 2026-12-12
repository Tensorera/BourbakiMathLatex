## 题面

**第 6 题**

设 A 为 Noether 局部环，并设 P 为由平坦 A-模组成的一个长度有限为 $\ell$ 的复形，使得 $\operatorname{Supp}(\mathrm{H}(\mathrm{P})) = \{\mathfrak{m}_{\mathrm{A}}\}$ 。证明每个使得 $\kappa_{\mathrm{A}} \otimes_{\mathrm{A}} \mathrm{M} \neq 0$ 的 A-模 M 的深度都 $\leqslant \ell$ （把命题 3 应用于复形 $\mathrm{P} \otimes_{\mathrm{A}} \mathrm{M}$ ，注意到这个复形不是正合的，并利用习题 4）。

## 解答

把平坦有界复形 $P$ 置于同调次数 $0,\ldots,\ell$，记剩余域为 $k$。先证 $k\otimes_A P$ 非正合。取极大理想的一组生成元并逐个对 $P$ 作乘法映射锥。每次所乘元素在先前复形的同调上局部幂零（支撑仍只有极大理想），非零同调上的局部幂零算子不能为同构，故迭代结果 $K\otimes_A P$ 非正合。这里 $K$ 是相应 Koszul 复形。其各同调有有限长度，因而 $K$ 在导出范畴中由 $k$ 经有限次移位及扩张生成。若 $k\otimes_A P$ 正合，导出张量会使 $K\otimes_A P$ 也正合，矛盾。

有界平坦性使 $C=P\otimes_A M$ 计算 $P\otimes_A^{\mathbf L}M$。在 $k$ 上作导出换基得到
$$
k\otimes_A^{\mathbf L}C
\simeq (k\otimes_A P)\otimes_k(k\otimes_A^{\mathbf L}M).
$$
两个因子都有非零同调（第二个的零阶为 $k\otimes M$），故按向量空间 Künneth 公式，$C$ 非正合。极大理想之外 $P$ 局部化为有界正合平坦复形，代表零导出对象，所以 $C$ 的同调仍支撑于极大理想。

若 $\operatorname{prof}(M)>\ell$，习题 4 说明 $C$ 各项的深度也大于 $\ell$。于是把 $C$ 写在上同调次数 $-\ell,\ldots,0$，逐项计算 $\operatorname{RHom}(k,C)$ 表明其非正次数均消失。反过来若 $j$ 为 $C$ 最小的非零上同调次数，则 $\operatorname{Hom}(k,H^j(C))\ne0$，因为非零的极大理想幂挠模有非零 socle。超 Ext 谱序列中这一项没有入射微分，而出射微分落在更低的上同调次数，故在总次数 $j\le0$ 存活，矛盾。

---
