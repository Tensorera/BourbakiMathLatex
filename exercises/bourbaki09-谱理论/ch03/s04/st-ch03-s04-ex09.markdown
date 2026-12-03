## 题面

设 $r \geqslant 1$ 是整数。若 $f: \mathrm{M}_1 \to \mathrm{M}_2$ 是 $\mathrm{C}^r$ 类流形之间的一个 $\mathrm{C}^r$ 类态射，则称 $x \in \mathrm{M}_1$ 是 $f$ 的临界点，如果 $f$ 在 $x$ 处不是淹没（VAR, R1, 5.9.1）。设 X 是 $f$ 的临界点集。集合 $f(\mathrm{X})$（在 $\mathrm{M}_2$ 中）称为 $f$ 的临界值集，而 $f(\mathrm{M}_1) = f(\mathrm{X})$ 称为 $f$ 的正则值集。

若 $M_{1}$ 和 $M_{2}$ 是 $C^{r}$ 类实流形（VAR, R1, 5.1.5, p. 35），流形的一个态射 $f: M_{1} \to M_{2}$（$C^{r}$ 类）称为弗雷德霍姆的，如果对每个 $x \in M_{1}$ ，切线性映射 $\mathrm{T}_{x}(f)$ 是从巴拿赫空间 $\mathrm{T}_{x}(\mathrm{M}_{1})$ 到巴拿赫空间 $\mathrm{T}_{f(x)}(\mathrm{M}_{2})$ 的弗雷德霍姆自同态。a) 设 $f: M_{1} \to M_{2}$ 是一个弗雷德霍姆态射。若 $M_{1}$ 是连通的，则指标 $\operatorname{ind}(\mathrm{T}_{x}(f))$ 不依赖于 $x \in M_{1}$ 。它称为弗雷德霍姆态射 f 的指标，记作 $\operatorname{ind}(f)$ 。

**b)** 设 U 是巴拿赫空间 E 的一个开子集，满足 $0 \in U$，并设 F 是巴拿赫空间。设 $f: U \to F$ 是一个 $C^{r}$ 类弗雷德霍姆态射，并设 $u = \mathrm{T}_{0}(f)$ 。存在一个巴拿赫空间 $E_{1}$、U 的一个卡 $(\mathrm{U}_{1}, \varphi, \mathrm{E}_{1} \times \mathrm{Ker}(u))$（满足 $0 \in U_{1}$）、F 的一个卡 $(\mathrm{U}_{2}, \psi, \mathrm{E}_{1} \times \mathrm{Coker}(u))$（满足 $f(0) \in U_{2}$），以及一个弗雷德霍姆态射 $g: \varphi(\mathrm{U}_{1}) \to \mathrm{E}_{1} \times \mathrm{Coker}(u)$（$C^{r}$ 类），使得

$$
(\psi \circ f \circ \varphi^ {- 1}) (a, b) = (a, g (a, b))
$$

对所有 $(a,b)\in \varphi (\mathrm{U}_1)\subset \mathrm{E}_1\times \mathrm{Ker}(u).$ 成立。

**c)** 设 $f \colon \mathrm{M}_1 \to \mathrm{M}_2$ 是 $\mathbf{C}^r$ 类流形之间的一个 $\mathbf{C}^r$ 类弗雷德霍姆态射。对每个 $y \in \mathbf{M}_2$，存在一个开邻域 $\mathrm{V}$（$y$ 的），使得 $f$ 通过过渡到子空间定义一个逆紧映射 $f^{-1}(\mathrm{V}) \to \mathrm{V}$ 。

**d)** 设 U 是巴拿赫空间 E 的一个包含 0 的开子集，并设 F 是巴拿赫空间。设 $f \colon \mathrm{U} \to \mathrm{F}$ 是一个 $\mathrm{C}^{\infty}$ 类弗雷德霍姆态射。对每个 $x \in \mathrm{U}$ 和 F 中 $f(x)$ 的每个邻域 V，存在 $f$ 在 V 中的一个正则值。（利用第二萨德定理，VAR, R2, 10.1.3, p. 37。）e) 设 $f \colon \mathrm{M}_1 \to \mathrm{M}_2$ 是 $\mathrm{C}^{\infty}$ 类流形的一个 $\mathrm{C}^{\infty}$ 类弗雷德霍姆态射。若 $\mathrm{M}_1$ 和 $\mathrm{M}_2$ 具有可数基，则 $f$ 的临界值集是贫集（“斯梅尔定理”）。

$f)$ 设 $f\colon \mathrm{M}_1\to \mathrm{M}_2$ 是具有可数基的 $\mathrm{C}^{\infty}$ 类流形的一个 $\mathrm{C}^{\infty}$ 类弗雷德霍姆态射。若 $\operatorname {ind}(f) < 0$，则 $f$ 的像的内部是空的。

$g)$ 设 $f\colon \mathrm{M}_1\to \mathrm{M}_2$ 是具有可数基的 $\mathrm{C}^{\infty}$ 类流形的一个 $\mathrm{C}^{\infty}$ 类弗雷德霍姆态射。对每个位于一个贫集之外的 $y\in \mathrm{M}_2$，集合 $f^{-1}(y)$ 是维数为 $\operatorname {ind}(f)$ 的纯子流形。

## 解答

本书正文的指标为 $\dim\operatorname{coker}-\dim\ker$。题面的 (f)、(g) 与相反约定相容。正则值若按题面定义，应为 $f(M_1)\setminus f(X)$；在讨论稠密性和空纤维时，另须区别把未取到的值也视为正则值的常用定义。

**(a)** 在源、靶的局部坐标中，导数连续依赖于点，且更换坐标只在其左右复合线性同构。Fredholm 指标局部常值，故在连通的 $M_1$ 上为常数。

**(b)** 取分解 $E=E_1\oplus K$，其中 $K=\ker u$，以及 $F=I\oplus C$，其中 $I=\operatorname{im}u$，$C\simeq\operatorname{coker}u$。记 $u_1:E_1\to I$ 为相应同构。在靶用坐标 $y\mapsto(u_1^{-1}P_I(y-f(0)),P_C(y-f(0)))$，在源用
$$
x\longmapsto \bigl(u_1^{-1}P_I(f(x)-f(0)),P_Kx\bigr).
$$
后者的导数在零点为恒等，由逆函数定理局部是坐标。在此坐标下，$f$ 恰为 $(a,b)\mapsto(a,g(a,b))$，其中第二分量 $g$ 取值于有限维 $C$。原文给 $g$ 标的值域 $E_1\times C$ 应是整个坐标映射的值域。整个映射为 Fredholm，而单独的 $g$ 在 $E_1$ 无限维时一般不为 Fredholm。

**(c)** 上述正常形给出局部真性：在每个源点的坐标附近，可取闭积邻域 $A\times B$，其中 $A\subset E_1$ 闭、$B$ 是核空间中的紧闭球。对靶坐标域的任意紧集 $L$，其逆像在该闭积内闭，且包含在第一坐标的紧投影与 $B$ 的乘积中，故紧。但题面声称整个 $f^{-1}(V)\to V$ 为真映射，一般错误。例如 $f(x)=\sin x$ 从 $\mathbb R$ 到 $\mathbb R$ 在每点都是 Fredholm 态射，而 $f^{-1}(0)$ 为无限离散集，故没有包含 $0$ 的这种 $V$。

**(d)** 若按题面要求正则值必须取到，常值映射 $\mathbb R\to\mathbb R$ 就是反例：它处处 Fredholm，却没有任何取到的正则值。Sard 定理给出的正确局部结论是，对 (b) 的一个坐标邻域，避开该邻域所有临界点像的值在靶坐标域稠密。确实，对固定 $a$，临界条件恰为 $D_b g(a,b)$ 不满射。有限维 Sard 定理说明其临界值在有限维第二坐标中没有内部。因此任一开积邻域都有一个避开这个源坐标块所有临界点像的值。对全局态射，须再控制坐标块的数目，如下一问。

**(e)** 临界点集闭，因为在 Fredholm 映射中，满射有连续右逆且是开条件。在 (c) 的每个闭积坐标块内，临界点像相对于对应靶坐标域是闭的：对收敛序列连同极限取紧集，真性给出临界原像的收敛子列。由 (d) 对固定第一坐标的 Sard 论证，该像没有内部，故在靶坐标域内无处稠密（在全靶空间也无处稠密，闭包额外至多碰到该开坐标域的边界）。这些块的内部覆盖源流形，第二可数性给出可数子覆盖。临界值集合于是被可数个无处稠密集覆盖，即为贫集。

**(f)** 采用核减余核的约定，若指标为负则导数不可能在任何一点满射。于是全部像都是临界值，按 (e) 为贫集；Banach 流形局部满足 Baire 性，所以像无内部。换成本书正文的符号，条件应为 $\operatorname{ind}(f)>0$。按正文符号若仍取负，投影 $\mathbb R^2\to\mathbb R$ 就反驳所述结论。

**(g)** 在临界值的贫集之外，任一非空纤维的每个点都是满射点。其导数为有有限维核的满射，故核有闭补，Banach 隐函数定理使纤维成为子流形，局部维数等于核维数。当指标为常数，这便给出纯维数。采用核减余核的指标，它等于 $\operatorname{ind}(f)$；按本书正文符号则为 $-\operatorname{ind}(f)$。空纤维自然允许，若各连通分量指标不相同，则维数结论分连通分量读。

---
