## 题面

**第 13 题**

**a)** 选取 R(G, T) 的一个基 B，并用 R+ 表示 R(G, T) 的正根集合。证明 $z_{G} = \prod_{\alpha \in R_{+}} \exp(\frac{1}{2} K_{\alpha})$ 是 C(G) 的一个元素，它与 T 和 B 的选取无关；我们有 $z_{G}^{2} = e$。

**b)** 设 H 是另一个连通紧李群。则 $z_{\mathrm{G}\times\mathrm{H}} = (z_{\mathrm{G}}, z_{\mathrm{H}})$；证明若 $f : G \to H$ 是李群的满射态射，则 $f(z_{\mathrm{G}}) = z_{\mathrm{H}}$。

**c)** 置 $\mathrm{R} = \mathrm{R}(\mathrm{G},\mathrm{T})$；假定 $\mathbf{G}$ 是单连通的，从而 $\mathrm{X(T)}$ 可与 $\mathrm{P(R)}$ 等同。证明同态 $\chi \mapsto \chi (z_{\mathrm{G}})$

（从 X(T) 到 $\{1,-1\}$）的核是第 VI 章，§1，习题 8 中定义的子群 $P'(R)$。

**d)** 若 $\mathrm{G} = \mathbf{S}\mathbf{U}(n,\mathbf{C})$，则 $z_{\mathrm{G}} = (-1)^{n + 1}I_n$；

若 $\mathrm{G} = \mathbf{S}\mathbf{U}(n,\mathbf{H})$，则 $z_{\mathrm{G}} = -I_n$；

若 $\mathrm{G} = \mathbf{Spin}(n, \mathbf{R})$ 且 $n \equiv 3, 4, 5$ 或 6 (mod 8)，则 $z_{G} = -1$；

若 $\mathrm{G} = \mathbf{Spin}(n, \mathbf{R})$ 且 $n \equiv 0, 1, 2, 7 \pmod{8}$，则 $z_{G} = 1$；

若 G 是 $E_{6}$、$E_{8}$、$F_{4}$ 或 $G_{2}$ 型的，则 $z_{G} = e$；

若 G 是 $E_{7}$ 型单连通的，则 $z_{G}$ 是 $\mathrm{C}(\mathrm{G})$ 的唯一的非单位元素。

（利用第 VI 章，§4，习题 5。）

## 解答

**a)** 写 $K_\alpha=2\pi i\,\alpha^\vee$，在共同的实根、结点配对的记号下令 $\rho^\vee=\frac12\sum_{\alpha>0}\alpha^\vee$，则 $z_G=\exp(2\pi i\,\rho^\vee)$。标准恒等式 $\langle\beta,\rho^\vee\rangle=1$ 对每一简单根 $\beta$ 成立，因为 $s_\beta$ 置换除 $\beta^\vee$ 外的正结点并反转 $\beta^\vee$。因此每一根在 $z_G$ 的值均为 $1$，故 $z_G\in C(G)$。每个乘积因子是二阶元素或单位元，并且只依赖于无序根对 $\{\alpha,-\alpha\}$；于是 $z_G^2=1$，且选择正根系不影响结果。各极大环面共轭，$z_G$ 是中心元，故也与极大环面的选择无关。

**b)** 直积中根来自两个因子，因而乘积分裂。满射态射在紧李代数的中心上诱导满射，把源的单理想或者零化，或者同构地映到目标的一个单理想；不同的非零像彼此交换，故不能落在同一目标单理想中。选取 $T$ 及其满像极大环面，对每个保留的分量，结点向量被送到目标中对应的结点向量；被零化的分量的乘积成为 $1$。故 $f(z_G)=z_H$。

**c)** 任意权 $\chi$ 满足
$$
\chi(z_G)=\exp(2\pi i\langle\chi,\rho^\vee\rangle)
=(-1)^{\langle\chi,2\rho^\vee\rangle}.
$$
而第 VI 章 §1 习题 8 的 $P'(R)$ 正由使 $\langle\chi,2\rho^\vee\rangle$ 为偶数的权组成。

**d)** $A_{n-1}$ 标准坐标中 $2\rho^\vee=(n-1,n-3,\ldots,1-n)$，故在标准复表示中指数是 $(-1)^{n-1}I$。$C_n$ 的正结点系统为 $B_n$，故 $2\rho^\vee=(2n-1,2n-3,\ldots,1)$，在标准辛表示中指数为 $-I$。

在 $B_l$、$D_l$ 型的正交表示坐标中，$\rho^\vee$ 分别为 $(l,l-1,\ldots,1)$ 及 $(l-1,l-2,\ldots,0)$，坐标均为整数。因此 $z_G$ 在正交群中的像为 $1$。用半整数自旋权 $\tfrac12(e_1+\cdots+e_l)$ 检测覆盖核中的符号，得到
$$
z_{\mathrm{Spin}(2l+1)}=(-1)^{l(l+1)/2},\qquad
z_{\mathrm{Spin}(2l)}=(-1)^{l(l-1)/2}.
$$
逐一代入 $l\bmod4$ 即得到所列余数。秩零或无根的小维情形的乘积也为 $1$。$E_6,E_8,F_4,G_2$ 的单连通中心阶分别为 $3,1,1,1$，故其中的二阶元只能是 $1$，再由 b) 传到中心商。对 $E_7$，第 VI 章 §4 习题 5 给出非根格基本权在 $2\rho^\vee$ 上取奇数，故此权在 $z_G$ 上取 $-1$。单连通中心阶为 $2$，所以 $z_G$ 正是其非单位元。

---
