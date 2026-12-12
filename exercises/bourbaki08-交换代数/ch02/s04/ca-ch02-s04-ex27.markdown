## 题面

**第 27 题**

给出一个局部同态 $\rho: \mathbf{A} \to \mathbf{B}$ 和一个 A-模 $\mathbf{M}$ （不是有限生成的）的例子，使得 $\operatorname{Supp}(\mathbf{M}_{(\mathbf{B})})$ 不等于 $a\rho^{-1}(\operatorname{Supp}(\mathbf{M}))$ （取 $\mathbf{A} = \mathbf{Z}_{(p)}$ 和 $\mathbf{B} = \mathbf{Z}/p\mathbf{Z}$ ，这里 $p$ 是某个素数）。

## 解答

取 $A=\mathbb Z_{(p)}$、$B=\mathbb F_p$ 及自然剩余局部同态，令 $M=\mathbb Q$。$M$ 非有限生成：有限多个有理数的 $\mathbb Z_{(p)}$-线性组合的 $p$-进赋值有统一下界，而 $\mathbb Q$ 没有这种下界。$M\otimes_A B=\mathbb Q/p\mathbb Q=0$，故支撑为空。可是 $B$ 的唯一素点收缩为 $(p)$，而 $M_{(p)}=M\ne0$，故支撑逆像非空。

---
