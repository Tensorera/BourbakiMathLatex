## 题面

**第 11 题**

**(a)** 对于  中的 $x, y$, 定义 $\mathbf{S}_{2n-1} \subset \mathbf{C}^n$$\alpha(x, y) \in [0, \pi]$ 为

$$
\cos \alpha (x, y) = \mathscr {R} ((x | y)).
$$

对于  中的 $s, t$, 记 . 证明 d 是 $\mathbf{U}(n)$ 上左右不变的距离.$d(s, t) = \sup_{x \in \mathbf{S}_{2n-1}} \alpha(sx, tx)$$d$$\mathbf{U}(n)$

**(b)** 设 $s \in \mathbf{U}(n)$. 令 $\theta_1, \ldots, \theta_m$ 为 $\mathbf{J} - \pi, \pi \mathbf{j}$ 中的数, 使 $e^{i\theta_j}$ 是 s 的互异特征值. 令 $s$$\theta(s) = \sup_{1 \leqslant j \leqslant m} |\theta_j|$. 则 $d(e, s) = \theta(s)$. (令 $V_j$ 为 s 对应于 $s$$e^{i\theta_j}$ 的特征子空间. 对 $x \in S_{2n-1}$, 通过按  分解, 求 $\mathcal{R}((x|sx))$ 的一个下界.)$V_j$

**(c)** 设 $s, t$, 满足 $\mathbf{U}(n)$$\theta(t) < \frac{\pi}{2}$, 且 s 与 $s$$(s, t)$ 交换. 则 s 与 t 交换. (在 (b) 的记号下, 令 $s$$t$$\mathrm{V}_j'$ 为 $\mathrm{V}_j$ 的正交补, $\mathrm{W}_j = t(\mathrm{V}_j)$; 证明 $\mathrm{W}_j = (\mathrm{W}_j \cap \mathrm{V}_j) + (\mathrm{W}_j \cap \mathrm{V}_j')$, 然后证明 $\mathrm{W}_j \cap \mathrm{V}_j' = \{0\}$.)

**(d)** 证明存在  中 e 的一个紧邻域 $\mathbf{V}$, 它具有练习 10 的性质, 在 $e$$\mathbf{U}(n)$ 的内自同构下不变, 并且若 x, y 是 $\mathbf{U}(n)$$x, y$$\mathbf{V}$ 中不可交换的元素, 则 x 与 $x$$(x, y)$ 不可交换. (使用 (c).)

**(e)** 令 $\beta$ 为 $\mathbf{U}(n)$ 的归一化 Haar 测度. 令 $\mathrm{V}_1$ 是 $e$$\mathbf{U}(n)$ 中 e 的对称紧邻域, 使 $\mathrm{V}_1^2 \in \mathrm{V}$. 令 p 为满足 $p$ 的整数. 证明对每个 $\beta (\mathrm{V}_1) > 1 / p$$\mathbf{GL}(n,\mathbf{C})$ 的有限子群 F, 都存在 F 的交换正规子群 A, 使 $\operatorname{Card}(\mathrm{F} / \mathrm{A}) \leqslant p$ (Jordan 定理). (将其归约为 $\mathrm{F} \subset \mathbf{U}(n)$ 的情形. 取 A 为由 $\mathrm{F} \cap \mathrm{V}$ 生成的 F 的子群, 并使用 (d).)

## 解答

**(a)** 将 $\mathbb C^n$ 看作实欧氏空间，以 $\operatorname{Re}(\cdot\mid\cdot)$ 为内积。$\alpha$ 正是其单位球面的球面距离，满足三角不等式。对所有单位向量取上确界便给 $d$ 的三角不等式与对称性；$d(s,t)=0$ 则 $sx=tx$ 对所有单位向量成立，故 $s=t$。左乘酉变换保持 $\alpha$，右乘则只是置换所取上确界的单位向量，故 $d$ 双侧不变。

**(b)** 正交分解 $x=\sum_j x_j$（$x_j\in V_j$）给出
$$
\operatorname{Re}(x\mid sx)=\sum_j\|x_j\|^2\cos\theta_j\ge\cos\theta(s).
$$
取某个达最大绝对辐角的特征空间内单位向量可取等。因此 $d(1,s)=\theta(s)$。

**(c)** 采用 $(s,t)=s^{-1}t^{-1}st$。若它与 $s$ 对易，则 $s$ 与 $t^{-1}st$ 对易，再共轭知 $s$ 与 $tst^{-1}$ 对易。故后者的各特征空间 $W_j=tV_j$ 在 $s$ 下稳定，于是按 $s$ 的谱投影分解为 $(W_j\cap V_j)\oplus(W_j\cap V_j^\perp)$。若 $w=tv\in W_j\cap V_j^\perp$ 且 $0\ne v\in V_j$，有 $(v\mid tv)=0$；但 (b) 给出 $\operatorname{Re}(v\mid tv)\ge\|v\|^2\cos\theta(t)>0$，矛盾。故 $W_j\subset V_j$，由维数相等即为相等。于是 $t$ 保持 $s$ 的每个特征空间，二者对易。

**(d)** 取足够小的算子范数闭球 $V=\{t\in\mathrm U(n):\|t-I\|\le r\}$，使它包含在第 10 题的邻域中，并取 $r<1/2$ 且 $\theta(t)<\pi/2$ 在其上成立（由 $|e^{i\theta}-1|$ 和 (b)）。它紧且共轭不变。对 $s,t$ 有
$$
\|(s,t)-I\|=\|st-ts\|\le 2\|s-I\|\|t-I\|,
$$
所以还可保证两个 $V$ 元的交换子仍在 $V$。而 (c) 的逆否命题给出所述不对易性质。

**(e)** 先对 $F$ 平均正定厄米内积，换成相应正交基，便可设 $F\subset\mathrm U(n)$。若 $x,y\in F\cap V$ 不对易，迭代取 $y_{j+1}=(x,y_j)$。由 (d) 所有项在 $F\cap V$ 且 $x$ 与每项不对易；另一方面由第 10 题它们趋于单位。有限群中这要求最终为单位，矛盾。因此 $F\cap V$ 两两交换，生成交换子群 $A$；共轭不变性给出正规性。取彼此不同的 $F/A$ 陪集代表 $s_i$。开集或紧集 $s_i V_1$ 两两不交，因为若相交则 $s_i^{-1}s_j\in V_1^2\cap F\subset V\cap F\subset A$。故 $[F:A]\beta(V_1)\le1$。由 $\beta(V_1)>1/p$ 得 $[F:A]<p$，特别满足所求上界。

---
