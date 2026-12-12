## 题面

设 $\mathbf{E}$ 是实希尔伯特空间，$\mathbf{B}$ 是 $\mathrm{E} \times \mathrm{E}$ 上的双线性型，$c_{1}$、$c_{2}$ 是两个数 $> 0$，使得

$$
\left| \mathrm{B} (x, y) \right| \leqslant c _ {1} \| x \|. \| y \| \quad \text { for   every } x, y \text { in } E;
$$

$$
\left| \mathrm{B} (x, x) \right| \geqslant c _ {2} \| x \| ^ {2} \quad \text {   for   every   } x \in \mathrm{E}.
$$

证明：对每个连续线性型 $f$（在 $\mathbf{E}$ 上），存在唯一的元素 $x_{f} \in \mathbf{E}$（相应地 $y_{f} \in \mathbf{E}$），使得 $f(x) = \mathbf{B}(x_{f}, x)$（相应地 $f(x) = \mathbf{B}(x, y_{f})$）对每个 $x \in \mathbf{E}$ 成立。

## 解答

由 Riesz 表示令 $B(x,y)=\langle Tx,y\rangle$，其中 $T$ 有界。对角下界给 $\|Tx\|\ge c_2\|x\|$，同样 $\|T^*x\|\ge c_2\|x\|$，因为实空间中 $\langle T^*x,x\rangle=\langle Tx,x\rangle$。两算子都是单射且值域闭，而 $\operatorname{ran}(T)^\perp=\ker T^*=0$、$\operatorname{ran}(T^*)^\perp=\ker T=0$，故两者满射。令 $f(x)=\langle a,x\rangle$，则唯一的两个解分别为 $T^{-1}a$ 和 $(T^*)^{-1}a$。

---
