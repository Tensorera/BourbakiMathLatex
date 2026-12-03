## 题面

设 $k$ 为整数 $> 0$ ，使得 $k \cdot 1 = 0$ （在 $\mathbf{A}$ 中）。设 $h$ 为整数 $> 0$ ， $f$ 为多项式 $(\mathbf{X} - \alpha)^{k + h} + (\mathbf{X} - \alpha)^k$ 。则 $\alpha$ 是阶为 $k$ 的根（对 $f$ 而言），且是阶 $\geqslant k + h - 1$ 的根（对 $Df$ 而言）。

## 解答

令 $Y=X-\alpha$。在 $A[Y]$ 中有 $f=Y^k(1+Y^h)$。若 $A$ 非零，括号的常数项为 $1$，故不能再提出因子 $Y$。因此 $\alpha$ 是 $f$ 的恰好 $k$ 重根。又因 $k\cdot1_A=0$，

$$
Df=(k+h)Y^{k+h-1}+kY^{k-1}=hY^{k+h-1}.
$$

所以 $(X-\alpha)^{k+h-1}$ 整除 $Df$，即重数至少为 $k+h-1$。若 $h\cdot1_A=0$，导数恒为零，任意幂都整除它。

---
