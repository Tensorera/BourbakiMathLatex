## 题面

¶ 用习题 7) 的记号，把 $\mathbf{O}_2^+ (\mathbf{Q}_p)$ （空间 $\mathbf{Q}_p^2$ 的旋转群）定义为形如

$$
\left( \begin{array}{c c} x & y \\ - y & x \end{array} \right)
$$

的矩阵所成的群，其元素属于 $\mathbf{Q}_p$ ，满足 $x^2 + y^2 = 1$ ，该群赋有 Gen.~Top., VIII, p.~125, exerc. 2 中定义的拓扑。

a) 用 $G_{n}$ 表示 $\mathbf{O}_{2}^{+}(\mathbf{Q}_{p})$ 中由满足 $t=y/(1+x)\in\mathfrak{p}^{n}$ 的矩阵所成的子群。试证：$G_{n}$ 是紧群，$G_{n}/G_{n+1}$ 同构于 Z/pZ，且 $G_{1}$ 的仅有的紧子群就是诸群 $G_{n}$ （cf.~Gen.~Top., III, p.~323, exerc. 24）。

b) 试证：$G_{1}$ 与由矩阵

$$
\left( \begin{array}{c c} x & y \\ - y & x \end{array} \right)
$$

所成的子群相同，其中 $x^{2} + y^{2} = 1$ ，且 $x \in 1 + p^{2}$ ， $y \in p$ （若 $p \neq 2$ ）；$x \in 1 + p^{3}$ ， $y \in p^{2}$ （若 p = 2）。

c) 试证：通项为 $(-1)^{n} x^{2n}/(2n)!$ 与 $(-1)^{n-1} x^{2n+1}/(2n+1)!$ 的级数对每个 $x \in p$ 收敛（若 $\neq 2$ ），对每个 $x \in p^{2}$ 收敛（若 p = 2）；设 $\cos x$ 与 $\sin x$ 是这两个级数的和。试证映射

$$
x \mapsto \left( \begin{array}{c c} \cos x & \sin x \\ - \sin x & \cos x \end{array} \right)
$$

是加法拓扑群 $\mathfrak{p}$ （相应地，$\mathfrak{p}^2$ ）到群 $G_1$ 上的同构。

$d$ ) 若 $p$ 形如 $4h + 1$ （ $h$ 为整数），则 $\mathbf{Q}_p$ 中存在元素 $i$ 使得 $i^2 = -1$ 。对每个 $z \in \mathbf{Q}_p^*$ 关联矩阵

$$
\left( \begin{array}{c c} \frac {1}{2} \left(z + \frac {1}{z}\right) & \frac {1}{2 i} \left(z - \frac {1}{z}\right) \\ - \frac {1}{2 i} \left(z - \frac {1}{z}\right) & \frac {1}{2} \left(z + \frac {1}{z}\right) \end{array} \right)
$$

便定义了乘法群 $Q_{p}^{*}$ 到群 $\mathbf{O}_{2}^{+}(\mathbf{Q}_{p})$ 上的一个同构；在这个同构下，群 $1 + p$ 对应于 $G_{1}$ ，并且有 $\cos px + i \sin px = e_{p}^{ix}$ （III, p.~126, exerc. 8）。

e) 若 p 形如 $4h + 3$ （h 为整数），则 $\mathbf{O}_{2}^{+}(\mathbf{Q}_{p})$ 的矩阵的元素必为 p 进整数。此时多项式 $X^{2} + 1$ 在 $Q_{p}$ 中不可约；设 $\mathbf{Q}_{p}(i)$ 是 $Q_{p}$ 的一个二次扩张，由添加 $X^{2} + 1$ 的一个根 i 得到；给 $\mathbf{Q}_{p}(i)$ 赋以 Gen.~Top., VIII, p.~127, exerc. 2 中定义的拓扑。群 $\mathbf{O}_{2}^{+}(\mathbf{Q}_{p})$ 同构于 $\mathbf{Q}_{p}(i)$ 中范数为 1 的元素所成的乘法群 N，同构的方式是把矩阵 $\begin{pmatrix} x & y \\ -y & x \end{pmatrix}$ 对应于元素 $z = x + iy$ 。试证：有 $p + 1$ 个数满足方程 $x^{p+1} = 1$ （在 $\mathbf{Q}_{p}(i)$ 中），且它们构成 N 的一个循环子群 R（论证方法同 Gen.~Top., III, p.~323, exerc. 24；然后证明有 $p + 1$ 个不同的根满足同余式 $x^{p+1} \equiv 1 \pmod{p}$ （在 $\mathbf{Q}_{p}(i)$ 中），并对该同余式的每个根 a 作序列 $(a^{p2n})$ ）。由此推出：群 $\mathbf{O}_{2}^{+}(\mathbf{Q}_{p})$ 同构于群 R 与 $G_{1}$ 的乘积。

$f$ ) 试证：当 $p = 2$ 时，群 $\mathbf{O}_2^+ (\mathbf{Q}_p)$ 同构于群 $\mathrm{G}_1$ 与 4 阶循环群的乘积。

{}

## 解答

令 $M(X,Y)=\begin{pmatrix}X&Y\\-Y&X\end{pmatrix}$。以下把 $\sin$ 的级数取为通常的 $\sum_{n\ge0}(-1)^n u^{2n+1}/(2n+1)!$。题面 c) 印出的符号给出它的负值，仍可用于 c) 的群同构（将参数取负），但与 d) 采用的 $X+iY$ 和指数公式相配的是通常符号。

a)、b) 对 $v_p(t)\ge1$，有 $1+t^2$ 为单位，直接反解得到
$$
X=\frac{1-t^2}{1+t^2},\qquad Y=\frac{2t}{1+t^2}.
$$
矩阵相乘使参数按 $t\oplus u=(t+u)/(1-tu)$ 合成，逆元参数为 $-t$。故每个 $\mathfrak p^n$（$n\ge1$）对应紧子群 $G_n$，映射 $t\mapsto t/p^n\bmod p$ 是满同态，核为 $G_{n+1}$。由参数式，$X-1=-2t^2/(1+t^2)$、$Y=2t/(1+t^2)$，得到 b) 的包含关系。反向在奇素数时 $X+1$ 是单位，在 $p=2$ 时 $v_2(X+1)=1$；故所列 $Y$ 条件都推出 $Y/(1+X)\in\mathfrak p$。

c) 令 $\mathfrak a=p\mathbb Z_p$（奇素数）或 $4\mathbb Z_2$。由第 8 题的阶乘估计，正弦、余弦级数在 $\mathfrak a$ 上都一致收敛。从形式级数的乘法恒等式（或对矩阵 $\begin{pmatrix}0&1\\-1&0\end{pmatrix}$ 取指数）得 $M(\cos u,\sin u)$ 是连续同态，并满足 $\cos^2u+\sin^2u=1$。阶乘估计给出 $v_p(\cos u-1)\ge2$（奇素数）或 $\ge3$（$p=2$），故像在 b) 所给的 $G_1$ 内。并且对 $u,v\in\mathfrak a$，
$$
v_p\bigl((\sin u-u)-(\sin v-v)\bigr)\ge v_p(u-v)+1,
$$
因为 $u^j-v^j$ 可分出 $u-v$，且对奇数 $j\ge3$ 有 $(j-1)v_p(\mathfrak a)-v_p(j!)\ge1$。因此 $u\mapsto\sin u$ 以收缩迭代证明为 $\mathfrak a$ 到自身的等距双射。给定 $M(X,Y)\in G_1$，选择唯一的 $u$ 使 $\sin u=Y$；$\cos u$ 和 $X$ 都满足 b) 所给的同一个接近 $1$ 的同余条件，且平方相同，所以两者相等。这就证明所给同构，逆映射也连续。

再补 a) 的子群结论。由 $v_p(Y)=v_p(t)+v_p(2)$ 和正弦的等距性，$G_n$ 对应 $\mathfrak a$ 中赋值至少为 $n+v_p(2)$ 的理想。$\mathbb Z_p$ 的非零闭加法子群若有最小非零赋值 $k$，则包含一个赋值为 $k$ 的元素的所有整数倍；取闭包便含 $p^k\mathbb Z_p$，而最小性给出反向包含。因此 $G_1$ 的非平凡紧子群恰为各 $G_n$，此外还有平凡子群。

d) 若 $p\equiv1\pmod4$，则 $\mathbb F_p^\times$ 的循环性给出 $-1$ 的平方根，导数 $2i$ 模 $p$ 非零，逐次提升该单根即得 $i\in\mathbb Q_p$。映射 $M(X,Y)\mapsto X+iY$ 是群同态，因 $(X+iY)(X-iY)=1$，解这两个等式即得题给逆式，两方向都连续。由 b)，$G_1$ 对应 $1+\mathfrak p$：反向若 $z\in1+\mathfrak p$，则 $X-1=(z-1)^2/(2z)\in\mathfrak p^2$、$Y=(z-z^{-1})/(2i)\in\mathfrak p$。指数的级数给出 $\cos(px)+i\sin(px)=E(ipx)=e_p^{ix}$（$x\in\mathbb Z_p$，用第 8 题）。

e) 若 $p\equiv3\pmod4$，则 $-1$ 在 $\mathbb F_p$ 中非平方，且在 $\mathbb Q_p$ 中的假想平方根必须为单位，这排除了该平方根。对 $X,Y\in\mathbb Q_p$ 非同时为零，约去二者共有的最小赋值再模 $p$，得到 $v_p(X^2+Y^2)=2\min(v_p(X),v_p(Y))$，因为归一化后不会平方和消去。这证明范数为 $1$ 的元素具有整数坐标。设 $L=\mathbb Q_p(i)$，其整数环为 $\mathbb Z_p[i]$，剩余域为 $\mathbb F_{p^2}$。$M(X,Y)\mapsto X+iY$ 立即给出题中的范数一群同构。

在剩余域中，范数为 $1$ 的元素恰是循环群 $\mathbb F_{p^2}^\times$ 中的 $p+1$ 次单位根。每个都是 $Z^{p+1}-1$ 的单根。逐次提升（每次加 $p^k$ 乘一个剩余域元素，按非零导数唯一消去当前误差）给出唯一的整数环根。所有这些根的范数仍为 $p+1$ 次根，且模 $p$ 为 $1$，由同一唯一性得范数为 $1$。这些根构成群 $R$，约化给出它与剩余域中该循环群的同构。对整个范数一群，约化的核恰为 $G_1$：核意味着 $X\equiv1,Y\equiv0\pmod p$，继而 $(X-1)(X+1)=-Y^2$ 给出 $X-1\in\mathfrak p^2$。所以 $R$ 给出约化的分裂，整个群为 $R\times G_1$。

f) 若 $p=2$，范数为 $1$ 的坐标也必须为整数。若最小赋值 $m<0$，则约去 $2^m$ 后，平方和赋值在两坐标不同奇偶时为 $0$、两者都奇时为 $1$；原平方和赋值只能为 $2m$ 或 $2m+1$，不可能为零。现有且仅有一个坐标奇。利用乘以 $i$ 所对应的四分之一周旋转，可使 $X$ 为奇、$Y$ 为偶。模 $8$ 考察平方和，得到 $Y\equiv0\pmod4$；再模 $16$ 得 $X^2\equiv1\pmod{16}$，故 $X\equiv\pm1\pmod8$。如需再乘 $-1$，即可使 $X\equiv1\pmod8$。由 b)，调整后的元素属于 $G_1$。四阶群 $\{1,i,-1,-i\}$ 与 $G_1$ 只交于单位元，故得到所求直积。各分解是拓扑分解，因为 $G_1$ 为开子群而有限因子离散。

---
