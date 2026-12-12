## 题面

**第 20 题** ¶

下文考虑的所有根系都相对于实向量空间。我们用 $(x|y)$ 表示在 Weyl 群下不变的标量积（参见第 3 号）。

令 $(\alpha_{1},\ldots,\alpha_{l})$ 为不可约约化根系 R 的一个基。令 r 和 p 为两个整数，其中 $p\geqslant2$，并满足：

$$
\left(\alpha_ {1} \mid \alpha_ {1}\right) = \dots = \left(\alpha_ {r} \mid \alpha_ {r}\right) = p. \left(\alpha_ {r + 1} \mid \alpha_ {r + 1}\right) = \dots = p. \left(\alpha_ {l} \mid \alpha_ {l}\right).
$$

**a)** 令 $\alpha = c_{1}\alpha_{1} + \cdots + c_{l}\alpha_{l}$ 为一个根。证明 $(\alpha|\alpha) = (\alpha_{1}|\alpha_{1})$（换言之，$\alpha$ 是长根）当且仅当 p 整除 $c_{r+1},\ldots,c_{l}$。

**b)** 令 h 为 W(R) 的 Coxeter 数。证明 R 的最长根（分别为最短根）的数目等于 hr（分别为 $h(l - r)$）。

## 解答

a) 若 \(\alpha\) 长，习题 13 给 \(c_i/p\in\mathbb Z\) 对各短指标 \(i>r\)。反过来，令
\[
L=\sum_{i\le r}\mathbb Z\alpha_i+\sum_{i>r}p\mathbb Z\alpha_i.
\]
它在 \(W\) 下稳定。在长简单根方向反射只减去某个整数倍的长简单根；在短简单根 \(\alpha_j\) 方向，来自长根 \(\alpha_i\) 的配对为 \(\langle\alpha_i,\alpha_j^\vee\rangle=p\langle\alpha_j,\alpha_i^\vee\rangle\)，来自短根项的系数也自带 \(p\)。所以各反射保持格 \(L\)。但没有短简单根属于 \(L\)，而每条短根都共轭于某条短简单根，故 \(L\) 不含短根。这证明充分性。

b) 命题 33 给 Coxeter 循环群在根上的 \(l\) 个轨道，每个大小 \(h\)，代表元 \(\theta_i=s_l\cdots s_{i+1}\alpha_i\) 与 \(\alpha_i\) 等长。因此长轨道有 \(r\) 个、短轨道有 \(l-r\) 个，得到题式。

---
