## 题面

**第 14 题** ¶

设 K 为交换域，C 为环 K[X, Y]，p 为 C 的极大理想 CX + CY，A 为局部环 C $_{p}$，m 为其极大理想，$\hat{A}$ 为 A 的完备化，它被识别为形式幂级数环 K[[X, Y]]（第 4 节，命题 8）。令 B 为 $\hat{A}$ 的子环，由形如 Xf(X, Y) + (P(Y)/Q(Y)) 的形式幂级数组成，其中 $f \in \hat{A}$，且 P 和 Q 是 K[Y] 中满足 Q(0) ≠ 0 的两个多项式。

**(a)** 证明 $\mathbf{A} \subset \mathbf{B}$，$\mathbf{B}$ 是极大理想 $\mathfrak{n}$ 等于 $\mathbf{B}\mathfrak{m}$ 的局部环，且对每个整数 $\mathfrak{n}^k = \mathbf{B} \cap \hat{\mathfrak{m}}^k$，$k \geqslant 1$；因此 $\mathbf{B}$ 在 $\hat{\mathbf{A}}$ 中处处稠密，且 $\mathbf{B}$-进拓扑在 $\hat{\mathfrak{m}}$ 上诱导到 $\hat{\mathbf{A}}$ 的拓扑是 $\mathfrak{n}$-进拓扑。

**(b)** 证明 B 中由所有形如 $\mathbf{X}f(\mathbf{Y})$ 的元素生成的理想 b（其中 $f(\mathbf{Y}) \in \mathbf{K}[[\mathbf{Y}]]$）不是有限生成的（参见~代数，第 V 章，第 5 节，习题 13），因而 B 不是 Noether 环，尽管 B/n 和 $\mathrm{gr}(\mathbf{B}) = \mathrm{gr}(\hat{\mathbf{A}})$ 是 Noether 环且理想 n 是有限生成的；$b = B \cap \hat{A}X$，b 是主理想（非闭）BX 在 B 中的闭包；最后 B 不是平坦 A-模，且 $\hat{B} = \hat{A}$ 不是平坦 B-模（使用第一章，第 3 节，第 5 节，命题 9）。

**(c)** 设 $f(\mathbf{Y})$ 为 $\mathbf{K}[[\mathbf{Y}]]$ 中的可逆形式幂级数，但不是 $\mathbf{K}(\mathbf{Y})$ 中的元素。若 $c$ 是 $\mathbf{B}$ 中由 $\mathbf{X}$ 和 $\mathbf{X}f(\mathbf{Y})$ 生成的理想 $c$，证明 $n$-进拓扑在 $c$ 上严格细于 $n$-进拓扑在 $\mathbf{B}$ 上诱导的拓扑。证明典范映射 $\hat{\mathbf{B}} \otimes_{\mathbf{B}} c \to \hat{c}$（其中 $\hat{c}$ 是 $c$ 关于 $n$-进拓扑的完备化）不是单射（考察 $f(\mathbf{Y}) \otimes \mathbf{X}$ 和 $1 \otimes \mathbf{X}f(\mathbf{Y})$ 的像；为证明这两个元素在 $\hat{\mathbf{B}} \otimes_{\mathbf{B}} c$ 中不同，将此张量积看作张量积 $\hat{\mathbf{B}} \otimes_{\mathbf{K}(\mathbf{Y})} c$ 的商）。

**(d)** 设 $f_{1}(\mathbf{Y}), f_{2}(\mathbf{Y})$、$\mathbf{K}[[\mathbf{Y}]]$ 为 $1, f_{1}$ 中的两个可逆形式幂级数，使得 1、$f_{2}$ 和 $\mathbf{K}(\mathbf{Y})$ 在 $c_{1}, c_{2}$ 上线性无关。令 $\mathbf{B}$、$\mathbf{X}f_{1}(\mathbf{Y})$ 分别为 $\mathbf{X}f_{2}(\mathbf{Y})$ 中由 $c_{1}$ 和 $c_{2}$ 生成的主理想；c＿1 和 c＿2 上的 n-进拓扑分别与由 $\mathbf{B}$ 上拓扑诱导的拓扑相同，而这些理想在 $\hat{\mathbf{A}} = \hat{\mathbf{B}}$ 中的闭包都与 $\hat{\mathbf{A}}\mathbf{X}$ 的主理想 $\hat{\mathbf{A}}$ 相同。推出 $c_{1} \cap c_{2}$ 在 $\hat{\mathbf{A}}$ 中的闭包不等于 $\bar{c}_{1} \cap \bar{c}_{2}$，且 $c_{1}: c_{2}$ 的闭包不等于 $\bar{c}_{1}: \bar{c}_{2}$。

## 解答

记 $D=K[[X,Y]]$、$R=K[Y]_{(Y)}$，则 $B=R+XD$，而 $\hat{\mathfrak m}=(X,Y)D$。

**(a)** 模 $X$ 将 $A$ 送入 $R$，故 $A\subseteq B$。若 $b\in B$ 常数项非零，它在 $D$ 中的逆模 $X$ 为 $b(0,Y)^{-1}\in R$，故逆在 $B$ 内；常数项为零者构成唯一极大理想 $\mathfrak n=YR+XD$。直接比较模 $X$ 给
$$
B\cap\hat{\mathfrak m}^k=Y^kR+X\hat{\mathfrak m}^{k-1}.
$$
对次数为 $k$ 而含 $X$ 的单项式 $X^{i+1}Y^j$，乘任意 $d\in D$ 时，可将 $d$ 写为 $d_0+Xh+Yg(Y)$，其中 $d_0\in K$。前两项的和在 $B$，而第三项可写作 $X^iY^{j+1}\cdot Xg(Y)$，系数仍在 $B$。故右端包含于 $(X,Y)^kB$，反向显然。取 $k=1$ 得 $\mathfrak n=B\mathfrak m$，所有 $k$ 的等式给出诱导拓扑。$B$ 含稠密的 $A$，所以 $\hat B=D$。

**(b)** $Xf(X,Y)=Xf(0,Y)+X^2h$，两项均在题定理想，故 $\mathfrak b=XD=B\cap XD$。$\mathfrak b/X\mathfrak b\simeq K[[Y]]$，其 $B$ 作用经 $R$；$K[[Y]]$ 不是有限生成 $R$ 模，否则模 $Y$ 的类由 $1$ 生成，Nakayama 便给 $K[[Y]]=R$，而例如有任意长零系数间隔后接非零项的间隙级数 $\sum_{j\ge2}Y^{j!}$ 不是有理函数（有理级数的系数从某一步起服从固定长度的线性递推）。所以 $\mathfrak b$ 非有限生成，尽管由 (a) 得 $\operatorname{gr}B=\operatorname{gr}D=K[x,y]$ 及 $B/\mathfrak n=K$。由于 $B$ 在 $D$ 稠密，$XB$ 在 $XD$ 稠密，且 $XD$ 闭；而 $XB$ 不含 $Xf(Y)$ 若 $f(Y)\notin R$。于是 $XB$ 的闭包为 $\mathfrak b$，大于自身。

$D$ 作为 $B$ 模不平坦，否则它由 $\mathfrak nD\ne D$ 和 $B$ 局部而忠实平坦，理想 $XB$ 扩张后应收缩回 $XB$，但收缩是 $\mathfrak b$。原书第 249 页还断言 $B$ 非平坦 $A$ 模；实际上 $B$ 在 $A$ 上平坦。确有正合列 $0\to B\to D\to K[[Y]]/R\to0$。末项是 $K(Y)$ 向量空间：对任意 $0\ne r\in R$，乘 $r$ 在该商单射（形式级数若与 $r$ 的积有理，自己也有理），且满射（$r$ 是单位乘 $Y^j$，从任一级数减去前 $j$ 次的多项式即可除以 $Y^j$）。又 $K(Y)=A_{(X)}/X A_{(X)}$ 在 $A$ 上有长度一的平坦解消 $0\to A_{(X)}\xrightarrow{X}A_{(X)}\to K(Y)\to0$。所以末项的二阶 Tor 为零，$D$ 是 Noether 环 $A$ 的完备化而平坦，Tor 长正合列遂令 $B$ 平坦。

**(c)** 令 $P_j$ 为 $f$ 的次数截断，$X(f-P_j)$ 在诱导拓扑趋零。模 $X^2D$，$\mathfrak c$ 对应于 $X(R+Rf)$，而 $\mathfrak n\mathfrak c$ 的像在 $XY(R+Rf)$。$1,f$ 在 $K(Y)$ 上独立，故 $-P_j+f$ 的 $f$ 系数 $1$ 不能属于 $YR$。所以这列不在内在 $\mathfrak n$-进拓扑趋零，严格性成立。

原书明确指定用内在 $\mathfrak n$-进完备化 $\hat{\mathfrak c}$；所述非单射性对这个目标却不成立。由正合列 $L\to B^2\to\mathfrak c\to0$，后一箭头 $(a,b)\mapsto X(a+bf)$，关系模为
$$
L=\{(-bf,b):b\in XD\}.
$$
因为从 $a+bf=0$ 模 $X$ 得 $a_0+b_0 f=0$ 且 $a_0,b_0\in R$，从而 $b_0=0$；反向每个 $b\in XD$ 都给出关系。这个 $L$ 已是 $D^2$ 的闭 $D$-子模，所以 $D\otimes_B\mathfrak c\simeq D^2/L$。此外，$B^2/L$ 的内在进拓扑正是从 $D^2/L$ 诱导，因为 $(\hat{\mathfrak m}^kD^2+L)\cap B^2=\mathfrak n^kB^2+L$。它在 $D^2/L$ 中稠密，而后者为完备 Noether 环 $D$ 的有限模，故 $\hat{\mathfrak c}\simeq D^2/L$，典范映射同构。

若将目标换成按**诱导拓扑**完备化所得的 $XD$，典范映射由同式 $(a,b)\mapsto X(a+bf)$ 给出，核为 $\{(-bf,b):b\in D\}/L\simeq D/XD$。此时两给定张量的差确实是一个非零核元。

**(d)** 此小题按原文取 $\mathfrak c_i= X f_i B$，其中 $1,f_1,f_2$ 在 $K(Y)$ 上线性无关。乘 $Xf_i$ 在 $D$ 中恰使 $(X,Y)$ 阶数增加 $1$，因为 $f_i$ 为单位且 $\operatorname{gr}D$ 为整环；结合 (a)，每个 $\mathfrak c_i$ 的内在与诱导拓扑相同。其在 $D$ 中的闭包均为 $XD$。若 $Xf_1b_1=Xf_2b_2$，除以 $X$ 再模 $X$，独立性令 $b_1,b_2\in XD$。反之 $X^2D\subseteq\mathfrak c_i$，因为 $f_i$ 为单位且 $XD\subseteq B$。故 $\mathfrak c_1\cap\mathfrak c_2=X^2D$，是闭的且小于两个闭包的交 $XD$。又 $b\in\mathfrak c_1:\mathfrak c_2$ 等价于 $bf_2/f_1\in B$，模 $X$ 同样令 $b\in XD$，而这样的 $b$ 均符合条件。故冒号理想的闭包为 $XD$，严格小于 $XD:XD=D$。

---
