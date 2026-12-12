## 题面

设 E 是有限维复向量空间，并设 $\phi$ 是一个双射半线性映射（关于 C 的自同构 $\xi \mapsto \overline{\xi}$），从 E 到其对偶 $E^{*}$ 上。设 $\| x\|$ 是 E 上的一个范数，使得对所有 $x \in E$ 有 $|\langle x, \phi(x) \rangle| = \| x\| \cdot \| \phi(x)\|$。证明 $(y, x) \mapsto \langle x, \phi(y) \rangle$ 在相差一个常数因子的意义下是正的非退化埃尔米特型，且 $\langle x, \phi(x) \rangle = \gamma \| x\|^2$（$\gamma$ 为常数）。（按习题 20 的方式论证。）

## 解答

写 $B(x,y)=\phi(y)(x)$，$q(x)=B(x,x)$，$p(x)=\|x\|$。对 $x\ne0$，有 $q(x)\ne0$。若 $B(y,a)=0$ 且 $p(a)=1$，则由题设的范数等号知 $p(a+ty)\ge1$ 对所有复数 $t$ 成立。选 $a$ 使 $|q|$ 在范数单位球面上取最小值 $m>0$，于是 $|q(a+ty)|\ge m p(a+ty)^2\ge m$。由于 $q(a+ty)=q(a)+\bar t B(a,y)+|t|^2q(y)$，分别沿实与虚的 $t$ 微分其模平方，得到 $B(a,y)=0$。在 $H=\ker B(\cdot,a)$ 上，限制后的型仍非退化，且题设的范数等号保持（限制线性型范数至多原范数，反向下界由在 $x\in H$ 求值给出）。归纳便得到一个使 $B$ 对角化的复基，写 $q(x)=\sum_j\lambda_j|x_j|^2$，各 $\lambda_j\ne0$。

为比较这些系数，题设给一个连续变化的范数支撑型 $g_x=p(x)\phi(x)/q(x)$，满足 $\|g_x\|=1$ 及 $g_x(x)=p(x)$。因此
$$
\Re g_x(h)\le p(x+h)-p(x)\le \Re g_{x+h}(h)
$$
在 $x,x+h\ne0$ 时成立。这给出 $p$ 的实微分 $dp(x)h=\Re g_x(h)$，因而沿可微路径 $\frac{d}{dt}\log p(x)=\Re(B(x',x)/q(x))$。取所有坐标非零，并只让第 $j$ 坐标乘 $e^{it}$，则 $q(x)$ 不变，右端是常数 $\Re(i\lambda_j|x_j|^2/q(x))$。由周期性该常数为零，故所有 $\lambda_j/q(x)$ 为实数。若有相反符号，两坐标的平方模可取值使 $q$ 为零，矛盾。乘共同相位后得到正定 Hermite 型。此时 $d\log p=\frac12d\log q$，在连通的非零点集合上积分得 $q$ 为 $p^2$ 的常倍数。恢复此前相位即得结论；零维时结论为空条件。

---
