## 题面

**第 8 题**

在下列习题中，字母 G 表示一个群。

令 $G = \mathbf{S}\mathbf{L}_{2}(\mathbf{Z})$，并令 $x = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}, y = \begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}, w = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}.$

**(a)** 验证公式 $w^4 = 1$、$w = xy^{-1}x$、$wxw^{-1} = y^{-1}$。

**(b)** 若 $g = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$ 是 $G$ 的元素，记 $l(g) = |a| + |b|$。证明 $l(g) = 1$ 当且仅当 $g$ 具有 $y^n w^a$ 的形式，其中 $n \in \mathbf{Z}$ 且 $0 \leqslant a \leqslant 3$。若 $l(g) \geqslant 2$，证明存在某个幂 $h$（它是 $x$ 或 $y$ 的幂），使 $l(gh) < l(g)$。推出 $G$ 由 $\{x, y\}$ 生成。

**(c)** 利用 (a) 和 (b)，证明 G/(G, G) 由 x 的像 $\xi$ 生成，且 $\xi^{12} = e.\ddagger$ 推出 $C^{n}G = (G, G)$ 对 $n \geqslant 2$ 成立。（应用习题 7。）

## 解答

**(a)** 相乘得 $w^2=-I$，故 $w^4=I$；另有
$$
xy^{-1}=\begin{pmatrix}0&1\\-1&1\end{pmatrix},\qquad
xy^{-1}x=w,\qquad wxw^{-1}=\begin{pmatrix}1&0\\-1&1\end{pmatrix}=y^{-1}.
$$

**(b)** 若 $l(g)=1$，首行为 $(1,0)$ 右乘某个 $w^a$（$0\le a<4$）的结果。故 $gw^{-a}$ 的首行为 $(1,0)$，由行列式为 $1$，它一定是某个 $y^n$。反向同样从首行看出。若 $l(g)\ge2$，因首行的两项互素，它们都非零。右乘 $y^k$ 可将首行改为 $(a+kb,b)$；右乘 $x^k$ 可改为 $(a,b+ka)$。对绝对值较大的一项用欧几里得除法，选择 $k$ 使其新的绝对值小于较小的一项（两项相等时可使其为零），故 $l$ 严格下降。归纳使任一 $g$ 成为 $x,y,w$ 的乘积，再用 $w=xy^{-1}x$ 得到生成结论。

**(c)** 在交换化中，$wxw^{-1}=y^{-1}$ 给出 $y$ 的像为 $\xi^{-1}$。因此 $\xi$ 单独生成，且 $w=xy^{-1}x$ 的像为 $\xi^3$，从 $w^4=1$ 得 $\xi^{12}=1$。交换化循环，故第 7 题直接给出结论。

---
