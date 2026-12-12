## 题面

**第 3 题**

设 $k$ 为域，S 为环 $k[\mathrm{T}_{1},\ldots ,\mathrm{T}_{d}]$，$\mathfrak{m}$ 为理想 $(\mathrm{T}_1,\dots ,\mathrm{T}_d)$。用 $\mathrm{S^{*gr}}$ 表示 S 的分次对偶（第 6 节），$(\mathbf{T}^{-\alpha})_{\alpha \in \mathbf{N}^d}$ 表示 $(\mathbf{T}^{\alpha})_{\alpha \in \mathbf{N}^d}$ 的对偶基（在该处记作 $(u_{\alpha})_{\alpha \in \mathbf{N}^d}$）。

**a)** 对 S*gr 的每个有限生成子 S-模 M，对应 S 的理想 Ann(M)。证明这在 S*gr 的有限生成子模与 S 的含于 m 且使 S/a 为有限长度的理想 a 之间定义了一个双射对应；逆双射把理想 a 对应到 S*gr 中由被 a 零化的元素组成的子模 M（注意 M 是一个 Matlis S/a-模）。

**b)** 为使 S/a 是 Gorenstein 环，必须且只需 S-模 M 是循环的。

**c)** 设 $f$ 为元素 $\sum \mathrm{T}_i^{-2}$（属于 $\mathrm{S}^{*\mathrm{gr}}$）；证明理想 $\mathfrak{a}$（它对应于子模 $A f$，后者属于 $\mathrm{S}^{*\mathrm{gr}}$）由二次型 $\mathrm{T}_i\mathrm{T}_j$（对 $i < j$）与 $\mathrm{T}_i^2 - \mathrm{T}_1^2$（对 $i > 1$）生成。若 $d \geqslant 3$，理想 $\mathfrak{a}$ 不是完全割的；Gorenstein 环 $A / \mathfrak{a}$ 不是完全交环（参见 § 5, 习题 5）。

## 解答

**a)** 对应的非零情形需要 $\mathfrak a$ 为 $\mathfrak m$-准素，而仅有“$\mathfrak a\subset\mathfrak m$ 且有限长度”不足，例如 $k[T]$ 中 $(T(T-1))$ 有第二个支撑点。零子模则对应单位理想。一个有限生成子模的生成元只有有限个逆单项式坐标，故它被某个 $\mathfrak m^N$ 杀掉。在 $S/\mathfrak m^N$ 的有限维代数和其 $k$-对偶之间，子模的正交补是理想，因为子模在乘法下稳定。双取正交补回到子模，且该正交补恰等于零化理想：若对每个 $f$ 有 $f(a)=0$，则也有 $f(sa)=(sf)(a)=0$。反过来任意所需准素理想含某个 $\mathfrak m^N$，所以此有限维对偶构造给题述双射，并识别 $M$ 为 $S/\mathfrak a$ 的 Matlis 模。

**b)** $M$ 等于 $S/\mathfrak a$ 的 $k$-对偶。对 Artin 局部代数，该对偶循环时自然是自由秩一（一个生成元给同维满射），等价于 Gorenstein（§3 习题 5）。

**c)** 对 $f=\sum_iT_i^{-2}$，乘 $T_iT_j$（$i\ne j$）得零，乘任意 $T_i^2$ 得同一非零的常数对偶基向量。故题列二次式均杀掉 $f$。它们生成的商只有常数、$d$ 个一次类、一个平方类，因为次数三以上均消去（$d\ge2$，可用另一个变量的平方代换）。另一方面 $Sf$ 的基正是 $f$、各 $T_i f$ 和 $T_1^2f$，维数也为 $d+2$，故无额外关系。$d=1$ 时需另加 $T_1^3$，原列为空，不能生成零化理想。$d\ge3$ 时所列二次式线性独立，最小生成数为 $\binom d2+d-1>d=\operatorname{ht}\mathfrak a$，所以不完全割；由 b) 商 Gorenstein。

---
