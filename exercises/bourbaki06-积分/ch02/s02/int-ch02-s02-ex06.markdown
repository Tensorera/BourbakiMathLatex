## 题面

设 E 是一个 Riesz 空间，Ω 是 E 上相对有界线性形式所成的完全格序空间，F 是 Ω 的一个余格子子空间（§1, 习题 3）。对每个 $x \in E$ ，映射 $x' \mapsto \langle x, x' \rangle$ （由 F 到 R 中）是 F 上的一个相对有界线性形式 $u_x$ ，且映射 $x \mapsto u_x$ 是 E 到 F 上相对有界线性形式所成的完全格序空间 Ω' 中的一个递增线性映射。为使 $x \mapsto u_x$ 是 E 到 Ω' 的一个余格子子空间上的同构，也就是说，为使 $u_x > 0$ 蕴涵 x > 0，且 $u_{\text{sup}(x,y)} = \text{sup}(u_x, u_y)$ ，必须且只须下列两个条件成立：1° 对 E 中每个 x > 0，存在 F 中的 $x' > 0$ 使 $\langle x, x' \rangle > 0$ ；2° 对 E 的每对互奇异元素 $y \geqslant 0$ ， $z \geqslant 0$ ，对每个数 $\varepsilon > 0$ 以及 F 中每个 $x' \geqslant 0$ ，存在 F 的两个元素 $y' \geqslant 0$ ， $z' \geqslant 0$ ，使得 $x' = y' + z'$ 且 $\langle y, y' \rangle + \langle z, z' \rangle \leqslant \varepsilon$ 。（注意：若第二个条件成立且 v 是 F 上的一个正线性形式，满足 $v \geqslant u_x$ ，则有 $v(x') \geqslant \langle x^+, x' \rangle - \varepsilon$ ，对 F 中每个 $x' \geqslant 0$ 及每个 $\varepsilon > 0$ 。）

若条件 $2^{\circ}$ 成立而条件 $1^{\circ}$ 不成立，则由元素 $x \in E$ （满足 $\langle x, x' \rangle = 0$ ，对一切 $x' \in F$ ）组成的集是孤立线性子空间 $H$ （在 $E$ 中）。通过过渡到商，映射 $x \mapsto u_x$ 这时定义 Riesz 空间 $E / H$ 到 $\Omega'$ 的一个余格子子空间上的一个同构。

试证当 $\mathbf{F} = \Omega$ 时，上述条件 $2^{\circ}$ 总成立（利用习题 2）。

## 解答

---
