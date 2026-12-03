## 题面

设 $f(\mathbf{X}) = \mathbf{X}^{n} + a_{1}\mathbf{X}^{n-1} + \cdots + a_{n}$ 是 Z[X] 中的多项式，且 p 为素数。假设 $a_{i} \equiv 0 \pmod{p}$ , $1 \leqslant i \leqslant n$ ，且 $a_{n} \not\equiv 0 \pmod{p^{2}}$ 。证明 $f(\mathbf{X})$ 在 Q[X] 中不可约。（设 $f(\mathbf{X}) = \mathrm{P}(\mathbf{X}) \mathrm{Q}(\mathbf{X})$ 是 Q[X] 中的一个分解。证明：若 P 和 Q 为首一多项式，则它们具有整数系数。（模 p 约化。）

## 解答

若有两个正次首一有理因子，则由 Gauss 引理它们属于 $\mathbb Z[X]$。模 $p$ 后，乘积为 $X^n$。首一性使两个约化因子仍为正次，因此都为 $X$ 的正幂，两个原常数项都被 $p$ 整除。它们的乘积就是 $a_n$，于是 $p^2\mid a_n$，矛盾。这就是所述 Eisenstein 判据。

---
