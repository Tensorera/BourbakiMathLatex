## 题面

设 E 是一个 Riesz 空间，Ω 是 E 上相对有界线性形式所成的完全格序空间，F 是 Ω 的一个余格子子空间（§1, 习题 3）。对每个 $x \in E$ ，映射 $x' \mapsto \langle x, x' \rangle$ （由 F 到 R 中）是 F 上的一个相对有界线性形式 $u_x$ ，且映射 $x \mapsto u_x$ 是 E 到 F 上相对有界线性形式所成的完全格序空间 Ω' 中的一个递增线性映射。为使 $x \mapsto u_x$ 是 E 到 Ω' 的一个余格子子空间上的同构，也就是说，为使 $u_x > 0$ 蕴涵 x > 0，且 $u_{\text{sup}(x,y)} = \text{sup}(u_x, u_y)$ ，必须且只须下列两个条件成立：1° 对 E 中每个 x > 0，存在 F 中的 $x' > 0$ 使 $\langle x, x' \rangle > 0$ ；2° 对 E 的每对互奇异元素 $y \geqslant 0$ ， $z \geqslant 0$ ，对每个数 $\varepsilon > 0$ 以及 F 中每个 $x' \geqslant 0$ ，存在 F 的两个元素 $y' \geqslant 0$ ， $z' \geqslant 0$ ，使得 $x' = y' + z'$ 且 $\langle y, y' \rangle + \langle z, z' \rangle \leqslant \varepsilon$ 。（注意：若第二个条件成立且 v 是 F 上的一个正线性形式，满足 $v \geqslant u_x$ ，则有 $v(x') \geqslant \langle x^+, x' \rangle - \varepsilon$ ，对 F 中每个 $x' \geqslant 0$ 及每个 $\varepsilon > 0$ 。）

若条件 $2^{\circ}$ 成立而条件 $1^{\circ}$ 不成立，则由元素 $x \in E$ （满足 $\langle x, x' \rangle = 0$ ，对一切 $x' \in F$ ）组成的集是孤立线性子空间 $H$ （在 $E$ 中）。通过过渡到商，映射 $x \mapsto u_x$ 这时定义 Riesz 空间 $E / H$ 到 $\Omega'$ 的一个余格子子空间上的一个同构。

试证当 $\mathbf{F} = \Omega$ 时，上述条件 $2^{\circ}$ 总成立（利用习题 2）。

## 解答

若 $-L_0\le L\le L_0$ 在 $F$ 中成立，则 $|L(x)|\le L_0(|x|)$。所以每个求值 $u_x$ 序有界，线性与保序也直接。条件 $2^\circ$ 按 Riesz–Kantorovich 的下确界公式恰说 $u_y\wedge u_z=0$ 对互奇异正元成立；由习题 5(b) 的判据（$u$ 已经正），这等价于 $u$ 保格。再加 $1^\circ$ 时，核为零，因为 $u_x=0$ 蕴涵 $u_{|x|}=|u_x|=0$，而每个非零 $|x|$ 可由正形式检出。保格的线性单射反映序（用负部），因此是到其子格像的有序同构。反过来这样的同构必保格，并把每个 $x>0$ 送到非零正形式；后者因 $F$ 由正锥生成，必在某个正 $x'$ 上取正值，给 $1^\circ$。

若只满足 $2^\circ$，格映射的核 $H$ 为序理想：$|y|\le|x|$ 且 $u_x=0$ 使 $|u_y|\le|u_x|=0$。商后成为格线性单射，仍有上述同构结论。最后若 $F=\Omega$，给 $y,z\ge0$ 奇异及 $x'=L\ge0$，用习题 2 的 $L_y$（$y=0$ 时直接取 $L_y=0$）。取 $y'=L-L_y$、$z'=L_y$，则 $y'(y)=0$、$z'(z)=0$ 且两者正，所要求的和恰为零。

---
