## 题面

设 $A$ 是 (I, I) 型的正且不可约的实方阵。设 $y \in \mathbf{R}^{\mathrm{I}}$ 是 $A$ 的属于特征值 $\alpha$ 的特征向量，且满足 $y \succcurlyeq 0$ 。则 $\alpha = r$ （沿用习题 12 的记号）且 $y \succ 0$ 。（考虑 $u$ （$^{t}A$ 的一个极端向量），并计算 $\langle y|^{t}Au\rangle = \langle Ay|u\rangle$ 。）

## 解答

转置矩阵的严格正 Perron 向量 $u$ 满足 $A^{\mathsf T}u=ru$。因 $y\ge0$、$y\ne0$，有 $u^{\mathsf T}y>0$。比较 $u^{\mathsf T}Ay=\alpha u^{\mathsf T}y=r u^{\mathsf T}y$，得 $\alpha=r$。再用 $(1+A)^{n-1}$ 的严格正性，或习题 12 g)，得 $y>0$。

---
