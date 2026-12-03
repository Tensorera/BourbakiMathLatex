## 题面

\* 设 $\mathbf{K}_0$ 为一个交换域，A 为多项式环 $\mathrm{K}_0[\mathrm{X},\mathrm{Y}]$ （ $\mathbf{K}_0$ 上两个未定元的多项式环，它是一个整环），而 E 为 A 的理想 $\mathrm{AX} + \mathrm{AY}$ 。证明在张量积 $\mathbf{E} \otimes_{\mathbf{A}} \mathbf{E}$ 中，元素 $\mathbf{X} \otimes \mathbf{Y} - \mathbf{Y} \otimes \mathbf{X}$ 是 $\neq 0$ 的，并且 $\mathrm{XY}(\mathbf{X} \otimes \mathbf{Y} - \mathbf{Y} \otimes \mathbf{X}) = 0$ （考虑 $\mathbf{E} \times \mathbf{E}$ 到商模 $\mathbf{A}/\mathbf{E}$ 的 A-双线性映射）。\*

## 解答

令 $k=K_0$，$\mathfrak m=(X,Y)=E$。$\mathfrak m/\mathfrak m^2$ 是 $k=A/\mathfrak m$ 上二维空间，以 $X,Y$ 的类为基（它们是线性项的坐标）。在该二维空间选一个 $k$-双线性形式，令其在有序基元对 $(\overline X,\overline Y)$ 上取 $1$，其他三个有序基元对上取 $0$。经 $\mathfrak m\to\mathfrak m/\mathfrak m^2$ 拉回得到一个 $A$-双线性映射 $\mathfrak m\times\mathfrak m\to A/\mathfrak m$，因为这些商模的 $A$ 作用通过 $k$。它把 $X\otimes Y-Y\otimes X$ 送到 $1$，故该元素非零。

另一方面，由张量平衡关系，
$$
XY(X\otimes Y)=(YX)\otimes(XY)
=(XY)\otimes(YX)=XY(Y\otimes X).
$$
中间相等用 $A$ 交换。因此差被 $XY$ 消去。

---
