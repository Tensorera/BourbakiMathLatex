## 题面

**第 8 题**

第 4 节的约定除非另有说明均有效。

令$\mathfrak{g}$为李代数，$\mathfrak{m}$为余维 1 的理想，$x$为$\mathfrak{g}$中不属于$\mathfrak{m}$的元素，且$z \in \mathfrak{g}$。

**(a)** 证明线性映射 D 在 m 上为 0 并将 x 映到 z 时，若 z 属于 g 中 m 的中心化子 a，则 D 是导子。

**(b)** 令$q$为满足$a \subset \mathcal{C}^q\mathfrak{g}$的最大整数。证明若进一步有$z \notin \mathcal{C}^{q+1}\mathfrak{g}$，则$D$不是$\mathfrak{g}$的内导子。

**(c)** 由 (a)、(b) 和习题 7 (c) 推出：若 g 是维数为>1 的幂零李代数，则 g 的内导子空间在全体导子空间中的余维数为$\geqslant2$。

## 解答

**(a)** $\mathfrak m$ 为理想，故对 $(x,m)$ 两边的导子条件分别为 $D[x,m]=0$ 和 $[z,m]=0$。对 $\mathfrak m$ 内的两个元素及 $(x,x)$ 条件也成立，于是由双线性得到结论。

**(b)** 若 $D=\operatorname{ad}t$，从 $D|_{\mathfrak m}=0$ 知 $t\in\mathfrak a\subseteq\mathcal C^q\mathfrak g$，于是 $D(x)=[t,x]\in\mathcal C^{q+1}\mathfrak g$，与假设矛盾。

**(c)** 由第 7 题（c）的 $i=0$ 情形，非交换幂零代数的交换化至少二维；交换且维数大于一时也一样。取 $x_1,\ldots,x_d$ 的像为交换化一组基。令 $C=Z_{\mathfrak g}([\mathfrak g,\mathfrak g])$。它是理想，在 $C$ 上令 $X_j=\operatorname{ad}x_j$。这些算子幂零且相互交换，因为 $[x_i,x_j]\in[\mathfrak g,\mathfrak g]$ 对 $C$ 作用为零。置 $W=\bigcap_{j\ge3}\ker(X_j|_C)$，无这些指标时 $W=C$。它保持于 $X_1,X_2$，且包含非零中心。

取在 $[\mathfrak g,\mathfrak g]$ 及 $x_3,\ldots,x_d$ 上为零的线性映射，令它将 $x_1,x_2$ 分别送到 $u,v\in W$。与（a）同样逐对检查导子条件，得到它是导子当且仅当 $X_1v-X_2u=0$。这类导子若为内导子，则产生它的元素必须中心化 $[\mathfrak g,\mathfrak g]$ 及 $x_j$（$j\ge3$），故属于 $W$，并且所有这种内导子对应于 $(-X_1w,-X_2w)$。所以外导子空间中有子空间同构于下列复形的中间同调：
$$
W\xrightarrow{w\mapsto(X_1w,X_2w)}W^2
 \xrightarrow{(u,v)\mapsto X_1v-X_2u}W.
$$
由维数相减，它的维数等于 $\dim(\ker X_1\cap\ker X_2)+\dim W/(X_1W+X_2W)$。第一项至少一，因为中心非零。第二项也至少一：若两个像张成 $W$，反复代入即得 $W$ 由任意高次的 $X_1,X_2$ 的积的像张成，然而可交换幂零算子的充分高次积全为零。这就给出所需余维。

---
