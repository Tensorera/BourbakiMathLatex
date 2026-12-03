## 题面

设 A 为整环，K 为其分式域。

(a) 证明外幂 $\bigwedge^{2}\mathbf{K}$ （即 A-模 $\mathbf{K}$ 的外幂）缩减为 0。

(b) 对每个 A-模 $\mathbf{E} \subset \mathbf{K}$ ，证明每个外幂 $\bigwedge \mathbf{E}$ （$p \geqslant 2$）都是挠 A-模。

(c) 若 E 为 II，§7，习题 31 中定义的 A-模，证明 $\bigwedge$ E 是非零的。给出一个整环 A 和包含在 A 的分式域 K 中的 A-模 E 的例子，使得任何外幂 $\bigwedge^{p}$ E 都不化为 0。

## 解答

**(a)** 任取 $x,y\in K$，取共同分母 $d\in A\setminus\{0\}$，写 $x=a/d$、$y=b/d$，其中 $a,b\in A$。则在 $A$ 上的外平方中，

$$
x\wedge y=ab\bigl((1/d)\wedge(1/d)\bigr)=0.
$$

这类外积生成 $\bigwedge_A^2 K$，故该模为零。

**(b)** 任取一个 $p$ 重外积 $x_1\wedge\cdots\wedge x_p$，其中 $p\geqslant2$。若 $x_1=0$ 或 $x_2=0$，外积为零。否则，因 $x_1,x_2\in K$，可选 $c,d\in A$，$c\ne0$，使得 $cx_2=dx_1$。因此用 $c$ 乘此外积得到零，因为前两因子变成比例于同一个 $x_1$。任一外幂元素是有限个这样的外积之和，取其非零零化元之积便零化该和。由于 $A$ 是整环，此积非零，故 $\bigwedge_A^pE$ 为挠模。

**(c)** 第二章 §7 第 31 题取 $A=K_0[X,Y]$、$E=(X,Y)$。令 $\mathfrak m=(X,Y)$，则 $E/\mathfrak mE=\mathfrak m/\mathfrak m^2$ 是 $K_0$ 上的二维空间，$X,Y$ 的像为基。商映射诱导的外平方把 $X\wedge Y$ 送到这两个基向量的外积，后者在 $K_0$ 上非零。因此 $\bigwedge_A^2E\ne0$。

更一般地，取整环 $A=K_0[X_1,X_2,\ldots]$、$E=\mathfrak m=(X_1,X_2,\ldots)\subseteq A\subseteq\operatorname{Frac}(A)$。$\mathfrak m/\mathfrak m^2$ 有以所有 $X_i$ 的像为元素的 $K_0$ 基。对每个有限 $p\geqslant1$，$X_1\wedge\cdots\wedge X_p$ 在其外幂中有非零像，故 $\bigwedge_A^pE\ne0$。零次外幂就是 $A$，也非零。

---
