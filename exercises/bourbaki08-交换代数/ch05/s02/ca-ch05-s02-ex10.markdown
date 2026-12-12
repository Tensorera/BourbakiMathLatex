## 题面

**第 10 题**

**(a)** 设 $\mathbf{A}'$ 是两个未定元的多项式环 $\mathbf{Z}[\mathbf{X},\mathbf{Y}]$，$\sigma$ 是 $\mathbf{A}'$ 的保持 $\mathbf{Y}$ 不变且满足 $\sigma (\mathbf{X}) = -\mathbf{X}$ 的自同构；$\sigma$ 与恒等自同构构成一个自同构群 $\mathcal{G}$，作用于 $\mathbf{A}'$，$\mathcal{G}$ 的不变量环为 $\mathbf{A} = \mathbf{Z}[\mathbf{X}^2,\mathbf{Y}]$。设 $\mathfrak{p}'$ 为素理想 $\mathrm{A}'(\mathrm{Y} - 2\mathrm{X})$，$\mathfrak{p} = \mathrm{A}\cap \mathfrak{p}'$；分解群 $\mathcal{G}^{\mathbb{Z}}(\mathfrak{p}')$ 即单位元。证明 $\mathrm{A / p}$ 与 $\mathrm{A}' / \mathfrak{p}'$ 不同构（考虑这两个环与 $\mathbf{Z} / 2\mathbf{Z}$ 的张量积）。

**(b)** 设 K 是特征 $\neq2$ 的域，A' 是多项式环 K[X, Y]，G 是 A' 的自同构群，由恒等映射与 A' 的 K[Y]-自同构 $\sigma$（满足 $\sigma(\mathbf{X}) = -\mathbf{X}$）组成；G 的不变量环 A 为 $K[X^{2}, Y]$。设 $p'$ 是 A' 的素理想 $\mathbf{A}'(\mathbf{X}^{3} - \mathbf{Y})$，$p = A \cap p'$；分解群 $\mathcal{G}^{\mathrm{Z}}(p')$ 即单位元，但 A/p 与 $A'/p'$ 不同构。

## 解答

**(a)** 模 $\mathfrak p'$ 相当于置 $Y=2X$，故 $A'/\mathfrak p'=\mathbb Z[x]$，而 $A/\mathfrak p=\mathbb Z[x^2,2x]$。后者有表示
$$
\mathbb Z[U,V]/(V^2-4U),\qquad U\mapsto x^2,\quad V\mapsto2x .
$$
确实按 $V$ 首一除法后，$P(x^2)+2xQ(x^2)$ 的奇偶次项不能互相抵消，因此映射单射。对 $\mathbb F_2$ 张量后，后环有非零幂零元 $\bar V$，前环 $\mathbb F_2[x]$ 约化，故原环不同构。$\sigma$ 把 $Y-2X$ 的理想送到不同的 $Y+2X$ 的理想，分解群确为单位群。

**(b)** 模 $\mathfrak p'$ 后 $A'/\mathfrak p'=K[x]$，而 $A/\mathfrak p=K[x^2,x^3]$。后者非整闭：$x=x^3/x^2$ 在分式域中，整于该环但不属于它。故它不能同构于整闭的 $K[x]$。另 $\sigma$ 把 $X^3-Y$ 的理想送到 $X^3+Y$ 的理想，因特征非二而不同，所以分解群仍平凡。

---
