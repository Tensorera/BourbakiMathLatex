## 题面

给定一个整环 $\mathbf{A}$ ，我们称一个映射 $w$ ——从 $\mathbf{A}' = \mathbf{A} - \{0\}$ 到 $\mathbf{N}$ 的映射——为欧几里得函数，如果它满足以下条件：

$(S_{1}) w(xy) \geqslant w(y)$ 对于每一对 $x, y$ ，其元素属于 $\mathbf{A}'$ .

（S $_{II}$ ) 如果 $a \in \mathbf{A}'$ 且 $b \in \mathbf{A}'$ ，则存在元素 $q$ , $r$ 属于 $\mathbf{A}$ ，使得 $a = bq + r$ ，并且要么 $r = 0$ ，要么 $w(r) < w(b)$ .

如果 A 上存在一个欧几里得函数，则称 A 为欧几里得整环。

a) 证明： $\mathbf{Z}$ 和 $\mathbf{K}[\mathbf{X}]$ （其中 $\mathbf{K}$ 是域）都是欧几里得整环。

b) 证明每个欧几里得整环都是主理想整环（如果 $\mathfrak{a}$ 是 $\mathbf{A}$ 的理想，选择 $a \in \mathfrak{a}$ 使得 $w(a)$ 尽可能小）。

c) 证明高斯整数环 A（VII，第～1页）是关于函数 $w(a + bi) = a^2 + b^2 = \mathbf{N}_{\mathbf{Q}(i) / \mathbf{Q}}(a + bi)$ 的欧几里得整环（注意，对所有 $x \in \mathbf{Q}(i)$ ，存在 $y \in \mathbf{A}$ 使得 $\mathbf{N}(x - y) \leqslant 1/2$ ).

$d$ ）证明二次扩张环 $\mathbf{B}$ （$\mathbf{Z}$ 的、以 $(1,e)(e^2 = 2)$ 为基的环）是关于函数

$$
w (a + b e) = \left| a ^ {2} - 2 b ^ {2} \right| = \left| N _ {Q (e) / Q} (a + b e) \right|
$$

（对所有 $x \in \mathbf{Q}(e)$ ，存在 $y \in B$ 使得 $|\mathbf{N}(x - y)| \leqslant 1/2$ )的欧几里得整环.

## 解答

**(a)** $\mathbb Z$ 上取 $w(n)=|n|$。绝对值相乘，且整数带余除法给出小于除数绝对值的非负余数。$K[X]$ 上取 $w(f)=\deg f$。积的次数相加，且多项式除法给出零余数或次数较小的余数。

**(b)** 任一非零理想 $I$ 中取非零 $b$ 使 $w(b)$ 最小。对 $a\in I$ 用 $b$ 作带余除法，余数 $r=a-bq\in I$，最小性迫使 $r=0$，故 $I=Ab$。零理想也为主理想。

**(c)** $N(a+bi)=a^2+b^2$ 对非零高斯整数取正整数值，且范数相乘，故满足 $(S_{\mathrm I})$。对任意 $x\in\mathbb Q(i)$，分别将两个有理坐标取最近整数，得 $y\in\mathbb Z[i]$，且 $N(x-y)\le(1/2)^2+(1/2)^2=1/2$。对 $x=a/b$ 作此近似，令 $q=y$、$r=a-bq$，则 $N(r)\le N(b)/2$，得到 $(S_{\mathrm{II}})$。

**(d)** 同样，非零 $a+be$ 的范数绝对值为正整数，且相乘。将 $x$ 在基 $(1,e)$ 下的两个坐标分别取最近整数，得 $y\in B$，使 $x-y=u+ve$ 满足 $|u|,|v|\le1/2$。因此
$$
|N(x-y)|=|u^2-2v^2|\le\max(u^2,2v^2)\le1/2 .
$$
对 $x=a/b$ 使用此估计即得带余除法，故给定的函数是欧几里得函数。

---
