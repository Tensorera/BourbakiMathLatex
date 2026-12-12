## 题面

**第 23 题**

**(a)** 设 K 为交换域，n 为与 K 的特征互素的整数，P 为 K[X] 中一个只有单根（在 K 的一个代数闭包中）的多项式。若记 $f(\mathbf{X}, \mathbf{Y}) = \mathbf{Y}^{n} - \mathbf{P}(\mathbf{X})$，证明：当 K 包含 n 次单位根时，整环 $\mathbf{A} = \mathbf{K}[\mathbf{X}, \mathbf{Y}] / (f)$ 是整闭的，并且在其分式域中含有 K(X) 的由 f 的一个根 y 生成的可分扩张 L（f 视为 K(X)[Y] 中的多项式）。（证明：若 L 的元素 z 在 K[X] 上整，则它属于 A；为此，把 z 写成形式

$$
z = \sum_ {i = 0} ^ {n - 1} a _ {i} (\mathbf {X}) y ^ {i},
$$

其中 $a_{i}(\mathbf{X}) \in \mathbf{K}(\mathbf{X})$。证明诸元素 $a_{i}(\mathbf{X})y^{i} (0 \leqslant i \leqslant n - 1)$ 在 $\mathbf{K}[\mathbf{X}]$ 上整，并推出诸 $(a_{i}(\mathbf{X}))^{n}(\mathbf{P}(\mathbf{X}))^{i}$ 是 $\mathbf{K}[\mathbf{X}]$ 的元素；从而诸 $a_{i}(\mathbf{X})$ 也是。

**(b)** 设 K 为特征 $p \neq 2$ 的非完满域；设 $a \in K$ 为一个不属于 $K^{p}$ 的元素，设 E 为域 $\mathrm{K}(a^{1/p})$，并记 $\mathrm{P}(\mathrm{X}) = \mathrm{X}^{p} - a, f(\mathrm{X}, \mathrm{Y}) = \mathrm{Y}^{2} - \mathrm{P}(\mathrm{X})$。若 A 为整闭整环 $\mathrm{K}[\mathrm{X}, \mathrm{Y}]/(f)$，证明 $B = E \otimes_{K} A$ 是整环但不整闭（考虑 B 的分式域中的元素 $y/(\mathrm{X} - a^{1/p})$）。

## 解答

**(a)** 设 $P$ 非常数、$n\ge1$。$P$ 的每个不可约因子在 $K[X]$ 中都只出现一次，故 $Y^n-P$ 关于其中任一因子 Eisenstein，在 $K(X)[Y]$ 中不可约。首一除法表明 $A$ 嵌入域 $L=K(X)[y]$，其分式域就是 $L$。因 $n$ 与特征互素，该扩张可分。当 $K$ 含 $n$ 次单位根时，令 $\zeta$ 为原始单位根，则 $y\mapsto\zeta y$ 给出阶 $n$ 的自同构 $\sigma$。对 $z=\sum_{i=0}^{n-1}a_i y^i$ 若整于 $K[X]$，每个
$$
a_i y^i=\frac1n\sum_{j=0}^{n-1}\zeta^{-ij}\sigma^j(z)
$$
亦整，故其 $n$ 次幂 $a_i^nP^i$ 在 $K(X)$ 中而且整于 $K[X]$，遂属于 $K[X]$。对任一不可约多项式 $\pi$ 有 $nv_\pi(a_i)+i v_\pi(P)\ge0$，且 $0\le v_\pi(P)\le1$、$i<n$，故 $v_\pi(a_i)\ge0$。所以 $a_i\in K[X]$，即 $z\in A$。由于 $A$ 整于 $K[X]$，这证明 $A$ 整闭。

若允许 $P$ 是非零常数，必须另要求 $Y^n-P$ 不可约，方可保证原题所称的整环；例如 $P=1,n>1$ 给出反例。在该常数且不可约的情形，$A$ 是有限域扩张的多项式环，也整闭。

**(b)** $X^p-a$ 在 $K[X]$ 中不可约（$a\notin K^p$），因而按 $K[X]$ 的不可约因子计仍只有一次。上面的证明实际只用这一点和 $n=2$ 可逆，故 $A$ 整闭。写 $b=a^{1/p}\in E$，则
$B=E[X,Y]/(Y^2-(X-b)^p)$。因 $p$ 为奇数，右边的常数项在 $E(X)$ 中不是平方，所以多项式不可约，$B$ 为整环。$y/(X-b)$ 的平方等于 $(X-b)^{p-2}\in B$，故它整于 $B$。但 $B$ 的 $E[X]$ 基为 $1,y$，其 $y$ 的系数 $(X-b)^{-1}$ 不在 $E[X]$，故该整元不在 $B$。

---
