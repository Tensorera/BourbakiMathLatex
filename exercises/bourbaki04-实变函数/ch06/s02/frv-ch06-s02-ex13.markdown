## 题面

设 $f$ 是整数 $\geqslant 1$ ，$\chi$ 是定义在 $\mathbf{Z}$ 上、取复值、且满足 $\chi(x + f) = \chi(x)$ （对每个 $x \in \mathbf{Z}$ ）的函数。若置

$$
\hat {\chi} (y) = \frac {1}{f} \sum_ {x = 0} ^ {f - 1} \chi (x) e ^ {- 2 \pi i x y / f} \quad \text { for } y \in \mathbf {Z},
$$

则有

$$
\chi (x) = \sum_ {y = 0} ^ {f - 1} \hat {\chi} (y) e ^ {- 2 \pi i x y / f} \quad \text {   for   } x \in \mathbf {Z}.
$$

由 exerc. 12 推出：对每个整数 $m \geqslant 2$ ，

$$
\sum_ {n \in \mathbf {Z} \backslash \{0 \}} \frac {\chi (n)}{n ^ {m}} = - \frac {(2 \pi i) ^ {m}}{m !} \sum_ {y = 0} ^ {f - 1} \hat {\chi} (y) \mathrm{B} _ {m} \left(\frac {y}{f}\right).
$$

例如，有

$$
1 - \frac {1}{3 ^ {3}} + \frac {1}{5 ^ {3}} - \dots + \frac {(- 1) ^ {n}}{(2 n + 1) ^ {3}} + \dots = \frac {\pi^ {3}}{3 2}.
$$

## 解答

---
