## 题面

**第 23 题**

第 6 节的约定除非另有说明均有效。

设 $\mathfrak{g}$ 为任意特征的域 $\mathbf{K}$ 上的 3 维非交换李代数。

**(a)** 若 $\mathfrak{g}$ 的中心 $\mathfrak{z} \neq \{0\}$，则 dim $\mathfrak{z} = 1$（第 1 节练习 2）且 dim $\mathcal{D}_{\mathfrak{g}} = 1$。若 $\mathfrak{z} \neq \mathcal{D}_{\mathfrak{g}}, \mathfrak{g}$ 是 $\mathfrak{z}$ 与 2 维非交换代数的乘积。若 $\mathfrak{z} = \mathcal{D}_{\mathfrak{g}}, \mathfrak{g}$ 是 3 维非交换幂零代数（第 4 节练习 9 (a)）。

**(b)** 若 $\mathfrak{z} = \{0\}$ 但 $\mathfrak{g}$ 中存在 2 维交换子代数，则该子代数唯一且等于 $\mathcal{D}_{\mathfrak{g}}$；对一切 $x \notin \mathcal{D}_{\mathfrak{g}}$，$u$（$ad x$ 在 $\mathcal{D}_{\mathfrak{g}}$ 上的限制）是该向量空间的一个双射，且在相差一个乘法常数下唯一确定。反之，每个自同构 $u$（2 维向量空间 $\mathrm{Ka} + \mathrm{Kb}$ 的）都在 $\mathfrak{g} = \mathrm{Ka} + \mathrm{Kb} + \mathrm{Kc}$ 上由条件 $[a, b] = 0$、$[c, a] = u(a)$、$[c, b] = u(b)$ 确定一个李代数结构。两个如此由自同构 $u_1, u_2$ 定义的李代数同构的充分必要条件是 $u_1$ 与 $u_2$ 的矩阵在相差一个标量因子下相似。

**(c)** 假设 g 中不存在维数 >1 的交换子代数。证明此时存在 $a \in g$，使 $a \notin (\operatorname{ad} a)g$（假设某元素 x 不具有此性质，利用 Jacobi 恒等式证明另一元素具有所需性质）。于是存在 g 的基 $(a, b, c)$，使 $[a, b] = c$、$[a, c] = \beta b$、$[b, c] = \gamma a$，其中 $\beta \neq 0$ 且 $\gamma \neq 0$，且 g 单。设 $\phi$ 为 g 到外幂 $\bigwedge^{2}\mathfrak{g}^{*}$（$\mathfrak{g}$ 的对偶空间的外幂）上的典范同构，它在相差一个可逆常数因子下确定（《代数》第 III 章第 8 节第 5 号）；设 $u$ 为 $\mathfrak{g}$ 到 $\mathfrak{g}^{*}$ 的、由条件 $\langle [x,y],u(z)\rangle = \langle x\wedge y,\phi (z)\rangle$ 定义的线性映射；双线性形式 $\Phi (x,y) = \langle x,u(y)\rangle$（在 $\mathfrak{g}\times \mathfrak{g}$ 上）对称且非退化，且 $2\Phi$ 是 $\mathfrak{g}$ 的 Killing 形式，相差一个 $\neq 0$ 的因子。K 上两个 3 维单李代数同构的充分必要条件是相应的双线性形式在相差一个 $\neq 0$ 的常数因子下等价。

**(d)** 若 $\mathbf{K}$ 的特征不是 2，则 (c) 中定义的单代数 $\mathfrak{g}$ 同构于李代数 $\mathfrak{o}(\Phi)$（即形式正交群 $\mathbf{G}(\Phi)$ 的李代数）（第 1 节练习 26 (a)）。要在 $\mathfrak{g}$ 中存在向量 $x$，使 ad $x$ 容许与 $x$ 不成比例的特征向量，其充分必要条件是 $\Phi$ 的指标 $>0$；此时 $\mathfrak{g}$ 容许一个基 $(a, b, c)$，使 $[a, b] = b$、$[a, c] = -c$、$[b, c] = a$。

**(e)** 若 K 的特征为 2，证明 g 上不存在 2-映射，因而 g 不是某个形式群的李代数。证明 g 容许非内导子的导子。

## 解答

**(a)** 由 §1 第 2 题，非零中心 $\mathfrak z$ 恰为一维。取补基 $a,b$，则导出代数为 $K[a,b]$，一维。若其等于 $\mathfrak z$，这是三维 Heisenberg 代数。若不等，商 $\mathfrak g/\mathfrak z$ 非交换，其二维基可选成 $\bar x,\bar y$ 且 $[\bar x,\bar y]=\bar y$。提升 $\bar x$ 为 $x$，取在导出线上的唯一提升 $y$，则 $[x,y]=y$。于是该二维非交换代数与 $\mathfrak z$ 作直积。

**(b)** 设 $W$ 为交换平面，取 $c\notin W$ 并写 $[c,w]=\ell(w)c+T(w)$。Jacobi 恒等式给 $\ell(w_2)T(w_1)=\ell(w_1)T(w_2)$。若 $\ell\ne0$，取 $0\ne w\in\ker\ell$，则 $T(w)=0$，使 $w$ 中心化 $c$ 和 $W$，矛盾。因此 $W$ 是理想。无中心又迫使 $T$ 单射，从而可逆，并给 $\mathcal D\mathfrak g=W$。另一交换平面若不同，必有一个非零 $W$ 元素与一个平面外元素对易，由 $T$ 可逆知不可能。更换 $c$ 只会按一个非零标量改变 $T$。反过来，任一这样的 $T$ 给出半直积，中心为零。两个同构之间必须把特征理想 $W$ 送到 $W$，并把商基送至非零倍，故必要条件是 $T_1,T_2$ 相差标量后相似；反过来相应的相似映射与商基缩放直接给出李同构。

**(c)** 维数三时每个非零二重外向量可分解成 $x\wedge y$。没有交换平面意味着括号映射 $B:\bigwedge^2\mathfrak g\to\mathfrak g$ 的核为零，故为同构。对任一基 $e_1,e_2,e_3$，令 $C$ 的三列为 $[e_2,e_3],[e_3,e_1],[e_1,e_2]$ 的坐标。把这三个向量代入 Jacobi 恒等式，利用它们线性无关，所得三系数依次是 $C_{32}-C_{23},C_{13}-C_{31},C_{21}-C_{12}$，所以 $C$ 对称。固定非零三重交错形式 $\Omega$，题设配对恰好是
$$
\Phi(B(x\wedge y),z)=\Omega(x,y,z).
$$
其矩阵为 $\Omega(e_1,e_2,e_3)C^{-t}$，因此对称非退化。$\Phi$ 须改变一个非零因子的自由度正来自选择 $\Omega$。

对任意 $a\ne0$，$(\operatorname{ad}a)\mathfrak g=a^\perp$，因为它包含于右侧且维数为二。$\Phi$ 不可能是交错型，因为非退化交错型的维数为偶数。因此存在 $\Phi(a,a)\ne0$，此时 $a\notin(\operatorname{ad}a)\mathfrak g$。还可取 $a$ 使 $a^\perp$ 内有平方值非零的 $b$，即 $\Phi(b,b)\ne0$：若 $a^\perp$ 是交错平面，则只能发生在特征二。取该平面基 $u,v$ 满足 $\Phi(u,v)\ne0$，改取 $a'=a+u$ 和 $b=a-(\Phi(a,a)/\Phi(u,v))v$。它们正交且各自平方值为 $\Phi(a,a)\ne0$。因此取正交且各自平方值非零的 $a,b$，置 $c=[a,b]$，它张成正交补线。由同一配对式可知 $[a,c]=\beta b,\ [b,c]=\gamma a$，且 $\beta\gamma\ne0$。

任意非零理想含一个 $x\ne0$，因而含二维的 $[x,\mathfrak g]$；若理想维数恰二，则其与全体的外积张成 $\bigwedge^2\mathfrak g$，经 $B$ 后已经得到全体，也不可能真包含。故 $\mathfrak g$ 单。写 $\omega=\Omega(a,b,c)$，在此基中 $\Phi$ 的对角为 $(\omega/\gamma,-\omega/\beta,\omega)$。直接由伴随矩阵得 Killing 形式对角 $(2\beta,-2\gamma,2\beta\gamma)$，非对角为零，故它等于 $(2\beta\gamma/\omega)\Phi$，在特征二也给出零形式。

若两个代数同构，则由三重配对式知其 $\Phi$ 相差相似。反之，若线性同构 $F$ 使 $\Phi_2(Fx,Fy)=r\Phi_1(x,y)$，并令 $\Omega_2(Fx,Fy,Fz)=s\Omega_1(x,y,z)$，则 $[Fx,Fy]_2=(s/r)F[x,y]_1$。因此 $(r/s)F$ 是李同构，得所述分类。

**(d)** 配对式给出 $\operatorname{ad}\mathfrak g\subseteq\mathfrak o(\Phi)$，因为 $\Omega(x,y,z)$ 在 $y,z$ 互换时变号。伴随映射单射，而两空间在特征非二均三维，故为同构。若 $y\notin Kx$ 且 $[x,y]=\lambda y$，由于没有交换平面有 $\lambda\ne0$。配对式给 $0=\Phi([x,y],y)=\lambda\Phi(y,y)$，所以有非零各向同性向量，等价于指标正。若有非零各向同性 $y$，选 $x\in y^\perp\setminus Ky$。$[x,y]$ 垂直于 $x,y$，而该二维空间的正交补是 $Ky$，故 $[x,y]$ 是 $y$ 的非零倍；缩放 $x$ 得 $[x,y]=y$。$\operatorname{ad}x$ 迹为零（它关于 $\Phi$ 斜伴随），已有 $0,1$ 两特征值，第三个是 $-1$。取 $-1$ 特征向量 $z$，则 $[y,z]$ 属于零权线 $Kx$ 且非零。调节 $z$ 的倍数便得到题列三条关系。

**(e)** 在（c）的基中，$(\operatorname{ad}a)^2$ 消去 $a$ 且把 $b,c$ 各乘以 $\beta\ne0$。若它等于某个内导子，则该导子的定义元素中心化 $a$，只能在 $Ka$ 中；但 $\operatorname{ad}a$ 把 $b$ 送到 $c$，不可能实现此平方。因此 $2$-映射的伴随公理不能满足，而形式群的李代数必具有此映射（§1 第 24 题）。在特征二，导子的平方仍是导子，所以该平方本身就是非内导子的例子。

---
