## 题面

**第 8 题** ¶ \*

设 A 为整闭 Noether 整环，$\mathbf{M}_1, \mathbf{M}_2$ 为两个有限生成 A-模。

**(a)** 证明 A-模 $\operatorname{Tor}_i^{\mathbf{A}}(\mathbf{M}_1, \mathbf{M}_2)$、$\operatorname{Ext}_{\mathbf{A}}^{i}(\mathbf{M}_1, \mathbf{M}_2)$ 对 $i \geqslant 2$ 都是伪零的（归结为 $\mathbf{A}$ 是主理想整环的情形）。

**(b)** 若 $\mathbf{M}_1$ 是无扭的，证明 $\operatorname{Tor}_1^{\mathrm{A}}(\mathbf{M}_1, \mathbf{M}_2)$ 与 $\operatorname{Ext}_A^1(\mathbf{M}_1, \mathbf{M}_2)$ 是伪零的（同样的方法）。

**(c)** 若 $\mathbf{M}_1$ 是扭 A-模，证明（用第 5 节的记号）：

$$
\chi (\mathbf {M} _ {1} \otimes_ {\mathbf {A}} \mathbf {M} _ {2}) - \chi (\operatorname{Tor} _ {1} ^ {\mathbf {A}} (\mathbf {M} _ {1}, \mathbf {M} _ {2})) = r (\mathbf {M} _ {2}) \chi (\mathbf {M} _ {1})
$$

$$
\chi (\operatorname{Hom} _ {\mathbf {A}} (\mathbf {M} _ {1}, \mathbf {M} _ {2})) - \chi (\operatorname{Ext} _ {\mathbf {A}} ^ {1} (\mathbf {M} _ {1}, \mathbf {M} _ {2})) = - r (\mathbf {M} _ {2}) \chi (\mathbf {M} _ {1})
$$

$$
\chi (\mathrm{Hom} _ {\mathrm{A}} (\mathrm{M} _ {2}, \mathrm{M} _ {1})) - \chi (\mathrm{Ext} _ {\mathrm{A}} ^ {1} (\mathrm{M} _ {2}, \mathrm{M} _ {1})) = r (\mathrm{M} _ {2}) \chi (\mathrm{M} _ {1}).
$$

**(d)** 证明对有限生成 A-模的每个有序对 $M_{1}$、$M_{2}$：

$$
\begin{array}{r} c (\mathbf {M _ {1}} \otimes_ {\mathbf {A}} \mathbf {M _ {2}}) - c (\mathrm{Tor} _ {\mathbf {1}} ^ {\mathbf {A}} (\mathbf {M _ {1}}, \mathbf {M _ {2}})) = r (\mathbf {M _ {1}}) c (\mathbf {M _ {2}}) + r (\mathbf {M _ {2}}) c (\mathbf {M _ {1}}) \\ c (\mathrm{Hom} _ {\mathbf {A}} (\mathbf {M _ {1}}, \mathbf {M _ {2}})) - c (\mathrm{Ext} _ {\mathbf {A}} ^ {1} (\mathbf {M _ {1}}, \mathbf {M _ {2}})) = r (\mathbf {M _ {1}}) c (\mathbf {M _ {2}}) - r (\mathbf {M _ {2}}) c (\mathbf {M _ {1}}). \end{array}
$$

## 解答

**(a)** 有限生成模的 Ext、Tor 与局部化交换。高度一局部环是离散赋值环，任何有限生成模都有长至多一的自由分解，因为自由模的子模自由。故所列高次项在所有高度一处为零，是伪零模。

**(b)** 无挠的 $M_1$ 在每个高度一局部环上自由，所以其一阶 Tor、Ext 也在这些局部化下消失。

**(c)** 只需在各高度一局部环上验证长度等式。写 $P=A_{\mathfrak p}$，一致化元为 $\pi$。由直和可加，把 $(M_1)_{\mathfrak p}$ 归结为 $P/(\pi^a)$，而 $(M_2)_{\mathfrak p}$ 的每个直和因子是 $P$ 或 $P/(\pi^b)$。对 $F=P/(\pi^a)$，使用分解
$$
0\to P\xrightarrow{\pi^a}P\to F\to0.
$$
与 $P$ 张量时，只有普通张量给出长度 $a$；对 $\operatorname{Hom}(F,P),\operatorname{Ext}^1(F,P)$，前者为零，后者长度为 $a$；对 $\operatorname{Hom}(P,F),\operatorname{Ext}^1(P,F)$，长度分别为 $a,0$。若另一因子是 $P/(\pi^b)$，乘 $\pi^a$ 的核和余核都长 $\min(a,b)$，所以三组差均为零（反向 Hom 交换 $a,b$ 仍如此）。加总即为三个公式。

**(d)** 令两个左端分别为张量和 Hom 的交错类。它们对每个变量的短正合列可加：取 Tor 或 Ext 长正合列并使用类的可加性，再由 (a) 知高次项是伪零、类为零。每个有限生成模 $M$ 都有秩等于 $r(M)$ 的自由子模 $L$，使 $M/L$ 为挠模，并有 $c(L)=0$。因此可用双可加性把验证归结为自由模和挠模两类。两个自由因子时所有类为零。至少有一个挠模时，(c) 与 $c(T)=-[\chi(T)]$ 给出所需符号：张量交错类为对方秩乘挠模的类，Hom 交错类在第一变量为挠模时取负号，在第二变量为挠模时取正号。两个都是挠模时秩为零，两侧亦皆为零。这给出题中的两个公式。

---
