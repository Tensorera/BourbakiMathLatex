## 题面

**第 3 题**

设 E 是由 2 行 2 列复对称矩阵组成的复向量空间. 对所有 $s \in \mathbf{SL}(2, \mathbf{C})$, 定义 E 的自同构 $\varphi(s)$, 使 $\varphi(s).m = s.m.^t s$ .

**(a)** 证明 $\rho$ 是 $\mathbf{SL}(2, \mathbf{C})$ 的解析线性表示. 将 $\begin{pmatrix} a & b \\ b & c \end{pmatrix} \in \mathrm{E}$ 识别为 $(a, b, c) \in \mathbf{C}^3$ 后, $\rho\begin{pmatrix} \alpha & \beta \\ \gamma & \delta \end{pmatrix}$ 的矩阵为

$$
\left( \begin{array}{c c c} \alpha^ {2} & 2 \alpha \beta & \beta^ {2} \\ \alpha \gamma & \alpha \delta + \beta \gamma & \beta \delta \\ \gamma^ {2} & 2 \gamma \delta & \delta^ {2} \end{array} \right).
$$

**(b)** 证明 $m \mapsto \det(m)$ 是非退化二次型

$$
q (a, b, c) = a c - b ^ {2}
$$

在 E 上, 并且 $\rho$ 是从 $\mathbf{SL}(2,\mathbf{C})$ 到 $\mathbf{SO}(q)$ 的满射态射, 核为 $\{I, - I\}$ . (关于满射性, 注意 $\mathbf{SO}(q)$ 中一个元素的矩阵的第 1 列可表示为 $(\alpha^2,\alpha \gamma ,\gamma^2)$ 的形式, 第 3 列可表示为 $(\beta^2,\beta \delta ,\delta^2)$ 的形式, 其中 $\alpha^2\delta^2 +\beta^2\gamma^2 -2\alpha \gamma \beta \delta = 1$ . 然后注意, 在一个非各向同性平面上相同的 $\mathbf{SO}(q)$ 中两个元素彼此相等.)

**(c)** 推出复李群 $\mathbf{SO}(3, \mathbf{C})$ 同构于复李群 $\mathbf{SL}(2, \mathbf{C}) / \{I, -I\}$ .

## 解答

**(a)** 乘法恒等式 $\rho(s)\rho(t)m=st\,m\,(st)^t$ 给出表示性质。坐标直接相乘即得所列三行；它们是 $s$ 的矩阵条目的多项式，所以表示解析。

**(b)** 行列式为 $ac-b^2$，其极化双线性形式将 $a,c$ 非退化配对且在 $b$ 方向非零，所以非退化。$\rho(s)$ 保持该行列式，又由 (a) 的矩阵展开得 $\det\rho(s)=(\det s)^3=1$。若 $\rho(s)$ 为恒等，固定 $E_{11},E_{22}$ 迫使 $s$ 的两列分别为 $\pm(1,0)^t,\pm(0,1)^t$，而 $\det s=1$ 使两符号相同，故核为 $\{I,-I\}$。

设 $T\in\mathrm{SO}(q)$。$T(E_{11})$ 与 $T(E_{22})$ 非零且行列式为零，故是复对称秩一矩阵，可分别写为 $u u^t,v v^t$（因复数有平方根）。由 $q(E_{11}+E_{22})=1$ 得 $\det[u,v]^2=1$。更换一列符号后设 $\det[u,v]=1$，取 $s=[u,v]$。则 $\rho(s)$ 与 $T$ 在 $W=\langle E_{11},E_{22}\rangle$ 上相同。该平面非退化，故 $\rho(s)^{-1}T$ 在它的一维正交补上作用标量，且行列式 $1$ 迫使该标量为 $1$。所以 $T=\rho(s)$，满射得证。

**(c)** 切映射的核为核群的李代数，后者因离散为零；两群的复维数均为三，故切映射为同构。取商后是双射局部解析同构，因而全局同构。最后任一非退化三元复二次型线性等价于标准型，故 $\mathrm{SO}(q)\simeq\mathrm{SO}(3,\mathbb C)$。

---
