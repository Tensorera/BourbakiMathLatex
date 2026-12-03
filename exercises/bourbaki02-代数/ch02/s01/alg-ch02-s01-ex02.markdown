## 题面

设 E 为左 A-模；对于 A 的每个左理想 a，令 aE 表示所有 ax 的和，其中 $x \in E$ ，因此它是 E 的子模。

(a) 证明对于每个 A-模族 $(\mathbf{E}_{\lambda})_{\lambda \in L}$ ，a. $\bigoplus_{\lambda \in L} \mathbf{E}_{\lambda}$ 典范地等同于 $\bigoplus_{\lambda \in L} a E_{\lambda}$ .

(b) 若 $\mathfrak{a}$ 是 $\mathbf{A}$ 的有限生成左理想，证明对每个族 $(\mathbf{E}_{\lambda})_{\lambda \in L}$ （由 $\mathbf{A}$ -模组成）， $\mathfrak{a}$ . $\prod_{\lambda \in L} \mathbf{E}_{\lambda}$ 典范地等同于 $\prod_{\lambda \in L} \mathfrak{a}\mathbf{E}_{\lambda}$ 。给出一个例子，其中 $\mathfrak{a}$ 不是有限生成的且上述性质不成立（取 $\mathbf{A}$ 交换且所有 $\mathbf{E}_{\lambda}$ 都等于 $\mathbf{A}$ ）.

\*(c) 设 K 是一个交换域，A 是 K 上两个未定元的多项式环 K[X,Y] ，m = AX 且 n = AY。若 E 是 $\mathbf{A}^2$ 关于 $\mathbf{A}^2$ 中由 $\mathbf{Xe}_1 - \mathbf{Ye}_2$ 生成的子模的商 A-模 (其中 $(e_1, e_2)$ 是 $\mathbf{A}^2$ 的典范基 )，证明 $(m \cap n)E \neq (mE) \cap (nE)$ .\*

## 解答

**(a)** 一个形如 $\sum_{j=1}^m a_j x_j$ 的元素只有有限支撑，且每个坐标属于 $\mathfrak a E_\lambda$。反过来，若一个族有限支撑且每个坐标属于相应的 $\mathfrak a E_\lambda$，可把各坐标的有限和分别提升到直和中，使用各坐标的包含映射。非零坐标只有有限个，合并后仍为有限和，属于 $\mathfrak a(\bigoplus_\lambda E_\lambda)$。这个识别是逐坐标的，因而是典范的。

**(b)** 总有 $\mathfrak a(\prod_\lambda E_\lambda)\subseteq\prod_\lambda \mathfrak a E_\lambda$。若有有限多个 $a_1,\ldots,a_m\in\mathfrak a$ 使 $\mathfrak a\subseteq\sum_j a_j A$，则每个坐标均可写作 $\sum_j a_j x_{\lambda,j}$，从而每个这样的族等于 $\sum_j a_j(x_{\lambda,j})_\lambda$。这给出反向包含。在交换环中，题给的有限生成条件正保证存在这样的 $a_j$。

对于一般非交换环，仅作为左理想有限生成不足，英文原书也写的是左理想。取 $A=k\langle X,Y\rangle$，$\mathfrak a=AX$，$E_n=A$。族 $(Y^nX)_{n\ge0}$ 属于 $\prod_n\mathfrak a E_n$。若它属于 $\mathfrak a(\prod_n E_n)$，则所有坐标都可写成固定有限多个系数 $b_j\in AX$ 的右倍数之和。每个 $b_j$ 是有限多个以 $X$ 结尾的词的线性组合。右乘词只能延长词尾，不会使其第一个 $X$ 向后移动。故这些右倍数之和所含词的第一个 $X$ 的位置有统一上界，与 $Y^nX$ 的第一处 $X$ 在第 $n+1$ 位矛盾。

交换环中的非有限生成例子为 $A=k[X_1,X_2,\ldots]$、$\mathfrak a=(X_1,X_2,\ldots)$、$E_n=A$。族 $(X_n)_n$ 属于右边。若它属于左边，就有固定有限个 $a_j\in\mathfrak a$ 生成一个含所有 $X_n$ 的理想。令这些 $a_j$ 所涉及的有限多个变元全为零，则所有 $a_j$ 的像都是零，却有未被代入的 $X_n$ 的像非零，矛盾。

**(c)** 在 $E$ 中，$X\bar e_1=Y\bar e_2$，故该元素属于 $mE\cap nE$。又 $m\cap n=(XY)$。若 $X\bar e_1\in XY E$，则在 $A^2$ 中存在 $r,s,h\in A$ 使

$$
Xe_1=XY(re_1+se_2)+h(Xe_1-Ye_2).
$$

比较坐标并消去 $X,Y$ 得 $1=Yr+h$ 和 $h=Xs$，于是 $1\in(X,Y)$，矛盾。故两子模不等。

---
