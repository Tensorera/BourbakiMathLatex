## 题面

**第 6 题** ¶

设 G 是有限维李群, g 是其李代数, g* 是 g 的对偶向量空间, σ 是 G 在 g 上的伴随表示, ρ 是 G 在 g* 上的表示, 对所有 g ∈ G 定义为 ρ(g) = tσ(g)-1.

**(a)** 对所有 , $\mathrm{L}(\rho)(x) = -^{t}(\mathrm{ad} x)$.$x \in g$

**(b)** 设 $f \in \mathfrak{g}^*$. 令 $G_f$ 表示 f 在 G 中的稳定子; 它是 G 的李子群, 且 $f$$G$$G$$\mathfrak{g}_f = L(G_f)$ 是满足  的 $x \in G$ 的集合.${}^t (\operatorname{ad}x)f = 0$

**(c)** 对 $x, y$, 记 $\mathfrak{g}$$\mathrm{B}_f(x, y) = f([x, y])$. 证明 $\mathrm{B}_f$ 是 $\mathfrak{g}$ 上的交错双线性形式, 与 $s_f$ 左相关的从 $\mathfrak{g}$ 到 $\mathfrak{g}^*$ 的映射  是映射  , 且相对于 $\mathrm{B}_f$, $x \mapsto {}^t (\mathrm{ad}x)$$f$$\mathfrak{g}$ 的正交补是 $\mathrm{B}_f$$\mathfrak{g}_f$. 令 $\beta_f$ 表示在取商时由  导出的 $\mathfrak{g} / \mathfrak{g}_f$ 上的非退化交错双线性形式 (因而其维数为偶数). 我们将  记为  上 $\mathrm{B}_f$ 的逆形式.$\beta_f'$$\mathrm{B}_f$$(\mathfrak{g} / \mathfrak{g}_f)*$

**(d)** 令 $\Omega$ 表示 G 在 $G$$\mathfrak{g}^*$ 上的一个轨道; 通过结构传递, 赋予它由 $G / G_f$ 上的结构导出的流形结构, 其中 f 是 $f$$\Omega$ 的任意一点. 然后 G 在 $G$$\Omega$ 上解析地左作用. 令 D 为相应的无穷小作用法则. 对所有 $D$$a \in \mathfrak{g}$ 和所有 $f \in \Omega$,

$$
\mathrm{D} _ {a} (f) = - (^ {t} \mathrm{ad} a) f.
$$

切子空间 $\mathrm{T}_{f}(\Omega)$ 是 $s_{f}$ 的像, 即  中 $g_{f}$ 的正交补, 并且典范地与 $g^{*}$$(\mathfrak{g}/\mathfrak{g}_{f})^{*}$ 对应, 因而 $s_{f}$ 定义了从  到其对偶的典范同构 $r_{f}$. 场 $\mathrm{T}_{f}(\Omega)$$f \mapsto \beta_{f}'$ 是  上的 2 次解析微分形式 $\omega$, 且在 G 下不变. 对于 $\Omega$$f \in \Omega$, $a \in g$, $b \in g$, $\omega(\mathrm{D}_{a}(f), \mathrm{D}_{b}(f)) = f([a, b])$.

**(e)** 证明 $d\omega = 0$ .

**(f)** 若 $\alpha$ 是 $\Omega$ 上的 1 次微分形式, 同构 $r_f$ 使我们能够将 $\alpha$ 识别为一个向量场. 令 A 为取值于 K 的 $\Omega$ 上解析函数的集合. 对于 A 中的 $\phi, \psi$, 记 $[\phi, \psi] = \omega(d\phi, d\psi) \in A$ . 证明如此定义的 A 具有李代数结构.

**(g)** 对所有 $a \in \mathfrak{g}$, 令 $\psi_{a}$ 为  上的函数 $f \mapsto f(a)$. 证明 $\Omega$$a \mapsto \psi_{a}$ 是从 $\mathfrak{g}$ 到李代数 A 的同态, 且形式 $d\psi_{a}$ 通过同构 $r_{f}$ 与向量场 $\mathrm{D}_{a}$ 对应.

**(h)** 令 U 是 $\mathfrak{g}^*$ 的开子集, $\phi$ 是 U 上的解析函数. 对于所有 $f\in \mathrm{U}$, $d_{f}\phi$$\phi$ 在 $f$ 处的微分  被识别为 $\mathfrak{g}$ 的一个元素. 假设对 G 在  上的作用所定义的每个向量场 X 都有 $\mathrm{X}\phi = 0$. 证明于是对所有 $\mathfrak{g}^*$$f\in \mathrm{U}$, $d_{f}\phi$ 属于 $\mathfrak{g}_f$ 的中心.

**(i)** 对所有 $f \in \mathfrak{g}^*$, 记 $r_f = \dim \mathfrak{g}_f$. 令 $r = \inf_{f \in \mathfrak{g}^*} r_f$. 证明集合 V = $V$ 在 $f \in \mathfrak{g}^*$$r_f = r$$\mathfrak{g}^*$ 中开且稠密. 证明对所有 $f \in V$, $\mathfrak{g}_f$ 是交换的. (在 f 的某个邻域内构造 r 个满足 (h) 条件的函数 $r$$\phi$, 并使它们在 f 处的微分线性无关.)$(h)$$f$$f$

## 解答

**(a)** $\sigma(\exp ta)=\exp(t\operatorname{ad}a)$，取逆再转置，在 $t=0$ 求导得 $L(\rho)(a)=-{}^t\operatorname{ad}a$。

**(b)** 稳定子是闭群，而且在小指数坐标中，$\rho(\exp a)=\exp L(\rho)(a)$。当 $a$ 足够小，$\exp T-I=T(1+T/2!+\cdots)$ 的第二因子可逆并与 $T$ 交换，故 $\rho(\exp a)f=f$ 当且仅当 $L(\rho)(a)f=0$。这也直接给出一个线性形式的局部坐标片，证明它为李子群，且 $\mathfrak g_f=\{a\in\mathfrak g:{}^t(\operatorname{ad}a)f=0\}$。

**(c)** 交错性、双线性来自李括号。定义 $s_f(a)(b)=B_f(a,b)$，则 $s_f(a)={}^t(\operatorname{ad}a)f$，核恰为 $\mathfrak g_f$。所以 $B_f$ 在商上诱导非退化交错形式 $\beta_f$；有限维非退化交错空间有辛基，特别维数偶。通过 $s_f$ 在商及其对偶间的同构，将 $\beta_f$ 传到对偶，即为题中逆形式 $\beta_f'$。明确地，$\beta_f'(s_f(a),s_f(b))=B_f(a,b)$。

**(d)** 轨道的齐性空间结构与代表点无关，因为更换代表由 $G$ 的平移共轭稳定子。由无穷小作用定义，
$D_a(f)=\frac{d}{dt}\rho(\exp ta)f|_{0}=-s_f(a)$。因而切空间在环境对偶中的像是 $\operatorname{im}s_f$，等于 $\mathfrak g_f$ 的消灭子（包含关系来自交错性，维数相同）。定义
$$
\omega_f(D_a(f),D_b(f))=f([a,b]),\qquad
r_f(X)=\omega_f(X,\,\cdot\,).
$$
这正是 (c) 的逆形式，且 $r_f$ 为同构。它解析：在每点附近选若干 $D_{a_i}$ 作解析标架，此式给出解析矩阵系数。又 $g_*D_a=D_{\operatorname{Ad}(g)a}$，且 $\rho(g)f$ 在 $\operatorname{Ad}(g)[a,b]$ 上的值是 $f([a,b])$，故 $\omega$ 在 $G$ 下不变。

**(e)** 左作用的基本场按上述定义满足 $[D_a,D_b]=-D_{[a,b]}$（由流或直接由线性场的导数验证）。而
$$
D_a\bigl(\omega(D_b,D_c)\bigr)=-f([a,[b,c]]).
$$
在 $d\omega(D_a,D_b,D_c)$ 的标准循环展开中，这些导数项的和由 Jacobi 恒等式为零；余下项是 $f([[a,b],c])$ 的循环和，也由同一恒等式为零。基本场逐点张成切空间，故 $d\omega=0$。

**(f)** 对函数 $\phi$ 设 $X_\phi=r^{-1}(d\phi)$，记 $\{\phi,\psi\}=\omega(X_\phi,X_\psi)$，这给出解析、交错、双线性的括号。由 Cartan 恒等式及闭性，$\mathcal L_{X_\phi}\omega=0$。又 $X_\phi\psi=-\{\phi,\psi\}$，故
$$
\iota_{[X_\phi,X_\psi]}\omega
=\mathcal L_{X_\phi}(d\psi)=-d\{\phi,\psi\}.
$$
在等式 $\mathcal L_{X_\phi}\omega=0$ 中代入 $X_\psi,X_\chi$，用上式替换两个向量场括号，得到
$\{\phi,\{\psi,\chi\}\}=\{\{\phi,\psi\},\chi\}+\{\psi,\{\phi,\chi\}\}$，即 Jacobi 恒等式。

**(g)** $d\psi_a(D_b)=-f([b,a])=f([a,b])$，由 (d) 等于 $\omega(D_a,D_b)$。因 $D_b$ 张成可知 $r(D_a)=d\psi_a$。因此 $\{\psi_a,\psi_b\}(f)=f([a,b])=\psi_{[a,b]}(f)$，证明同态。

**(h)** 写 $u_f=d_f\phi\in\mathfrak g$。由假设，对任意 $a$ 在 $U$ 上恒有 $f([a,u_f])=0$，故 $u_f\in\mathfrak g_f$。固定 $f$ 与 $a\in\mathfrak g_f$，沿任意 $\lambda\in\mathfrak g^*$ 方向微分该恒等式，得到 $\lambda([a,u_f])+f([a,D u_f(\lambda)])=0$。后项为零，因为 $a\in\mathfrak g_f$；任意 $\lambda$ 消灭 $[a,u_f]$，故括号为零。于是 $u_f$ 在 $\mathfrak g_f$ 的中心。

**(i)** $s_f$ 的矩阵条目线性依赖 $f$，最大秩条件由某个最大阶子式不为零给出。故 $V$ 开，且稠密，因为非零多项式在非离散域的开集中不能恒零。任选 $f\in V$，取 $\mathfrak g_f$ 的补空间 $E\subset\mathfrak g$ 及轨道切空间像的补空间 $N\subset\mathfrak g^*$。映射 $(u,v)\mapsto\rho(\exp u)(f+v)$ 在 $(0,0)$ 的导数是 $-s_f|_E$ 与 $N$ 的直接和，故在小邻域为解析坐标。缩小到秩恒定的 $V$ 中，固定 $v$ 时 $u$ 方向的切像包含于轨道切空间，且维数等于恒定的轨道秩，故就是全部轨道切方向。于是各个 $v$ 坐标是局部满足 (h) 的函数，并在 $f$ 有 $r$ 个独立微分。按 (h) 它们都在 $\mathfrak g_f$ 的中心，维数又是 $r$，所以整个 $\mathfrak g_f$ 交换。

---
