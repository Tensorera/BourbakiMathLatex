## 题面

设 B 为加法群 $\mathbf{Z} \oplus (\mathbf{Z}/2\mathbf{Z})$ ，并赋予它由令 $(a, b) \cdot (a', b') = (aa', ab' + ba')$ （对 $(a, b) \in \mathbf{B}$ 与 $(a', b') \in \mathbf{B}$ ）所得到的交换环结构。设 $\varepsilon = (0, 1) \in \mathbf{B}$ ，以及 $f(\mathbf{X}) = \varepsilon \mathbf{X}(\mathbf{X} - 1) \in \mathbf{B}[\mathbf{X}]$ 。则 $f(\alpha) = 0$ 对所有 $\alpha \in B$ 成立。

## 解答

对 $\alpha=(a,b)$，先算 $\alpha-1=(a-1,b)$，这里 $1=(1,0)$。按乘法定义，$\alpha(\alpha-1)$ 的第一坐标为 $a(a-1)$。用 $(0,1)$ 乘任一元素 $(c,d)$ 得 $(0,c\bmod2)$，所以

$$
f(\alpha)=(0,\ a(a-1)\bmod2)=(0,0),
$$

因为两个相邻整数的积总是偶数。这个多项式确实非零，因为其二次系数为 $\varepsilon\ne0$。

---
