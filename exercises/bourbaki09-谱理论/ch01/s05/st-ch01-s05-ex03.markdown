## 题面

在以下习题中，所考虑的代数均以 C 为基域。

设 A 为交换 Banach 代数，A′ 为 A 的对偶 Banach 空间。对每个 $x \in A$，用 $\kappa(x)$ 表示 A′ 中与 A 中乘以 x 的算子相转置的线性算子。对 $x \in A$ 与 $x' \in A'$，记 $x \star x' = \kappa(x)(x') \in A'$。若 A′ 的一个向量子空间在所有 $\kappa(x)$ 之下稳定，则称它是不变的。

**a)** 为使 A′ 的元素 $x'$ 与 A 的一个非零特征标成比例，充要条件是 $Cx'$ 是不变的。

**b)** 映射 $V \mapsto V^{\circ}$ 是从 A 的闭理想集合到 $A'$ 的弱闭不变向量子空间集合上的一个双射。

**c)** 若 W 是 A′ 的不变向量子空间，用 $\sigma(\mathrm{W})$ 表示属于 W 的特征标所成的集合。若 $W_{1}$ 与 $W_{2}$ 是弱闭不变子空间，且 W 是由 $W_{1}$ 与 $W_{2}$ 生成的弱闭向量子空间，则 $\sigma(\mathrm{W}) = \sigma(\mathrm{W}_{1}) \cup \sigma(\mathrm{W}_{2})$。（利用 b)。）

**d)** 设 W 是 A′ 的一个弱闭不变向量子空间。则 $\sigma(\mathrm{W})$ 是由这样的 $\chi \in \widehat{A}$ 组成的集合：条件 $x * x' = 0$（对一切 $x' \in W$）蕴含 $\chi(x) = 0$。

**e)** 若 A 有单位元，则 $A'$ 的每个弱闭不变向量子空间都含有一个非零特征标。

**f)** 在本习题的其余部分，假设 A 是无根、含单位元的正则代数。若 W 是 A′ 的一个弱闭不变向量子空间，而 U 是 $\sigma(\mathrm{W})$ 中 $\mathsf{X}(\mathsf{A})$ 的一个邻域，则 W 含于由 U 生成的 A′ 的弱闭向量子空间之中。

**g)** 设 $x' \in A'$，并设 W 为由 $A'$ 生成的 $x'$ 的弱闭不变向量子空间。令 $\sigma(x') = \sigma(\mathrm{W})$。若 $x \in A$ 使 $\mathcal{G}x = 1$ 在 $\sigma(x')$ 的一个邻域上成立，则 $x \star x' = x'$。（利用 $f$。）

**h)** 若 $\sigma(x')$ 是两个互不相交的闭集 $\sigma_1$ 与 $\sigma_2$ 的并，则存在 $x_1', x_2' \in A'$ 使 $\sigma(x_1') = \sigma_1$、$\sigma(x_2') = \sigma_2$ 且 $x' = x_1' + x_2'$。（令 $x_1' = u_1 \star x'$、$x_{2}^{\prime}=u_{2}\star x^{\prime}$，其中 $\mathcal{G}u_{1}=1$ 在 $\sigma_{1}$（相应地，$\sigma_{2}$）的邻域中取 1（相应地，0），而 $\mathcal{G}u_{2}=1$ 在 $\sigma_{2}$（相应地，$\sigma_{1}$）的邻域中取 1（相应地，0）的。）

## 解答

以下弱闭指配对 $(A',A)$ 的弱星闭；写 $\langle\ell,a\rangle=\ell(a)$，则 $(a\star\ell)(b)=\ell(ab)$。

**a)** 若 $\ell$ 是非零特征的倍数，其直线显然不变。对非零 $\ell$，不变性给出连续的乘法线性形式 $\alpha$，使 $a\star\ell=\alpha(a)\ell$；例如固定 $\ell(b)\ne0$ 后用 $\alpha(a)=\ell(ab)/\ell(b)$。若 $\alpha\ne0$，交换性给 $\alpha(a)\ell(b)=\alpha(b)\ell(a)$，故 $\ell$ 与特征 $\alpha$ 成比例。印本漏掉另一种可能 $\alpha=0$，此时 $\ell$ 消去 $A^2$ 而无需为特征的倍数。以非零零乘法代数为例，其所有直线不变，却无非零特征。含单位或 $A^2$ 稠密时，对非零 $\ell$ 可排除这种情形。

**b)** 若 $I$ 是闭理想，$I^\perp$ 弱星闭且由公式知不变。反之，若 $W$ 弱星闭且不变，$W_\perp$ 范数闭，且对 $a\in W_\perp,b\in A,\ell\in W$，$\ell(ab)=(b\star\ell)(a)=0$，故为理想。Hahn–Banach 双零化子定理给出互逆。

**c)** 令 $I_i=(W_i)_\perp$，则 $(\overline{W_1+W_2}^{\,w^*})_\perp=I_1\cap I_2$。由 b)，$\sigma(W_i)=V(I_i)$。若特征在 $I_1,I_2$ 上都非零，选各一元素使其值非零，则乘积在 $I_1\cap I_2$ 中且特征值非零。故 $V(I_1\cap I_2)=V(I_1)\cup V(I_2)$，得到结论。

**d)** 令 $I=W_\perp$。满足 $a\star\ell=0$ 对所有 $\ell\in W$ 的 $a$ 组成 $J=\{a:aA\subset I\}$。有 $I\subset J$；反过来，若 $\chi\in V(I)$、$a\in J$，取 $\chi(b)\ne0$ 得 $\chi(a)\chi(b)=\chi(ab)=0$。故 $V(J)=V(I)=\sigma(W)$，恰为所述条件。

**e)** 这里须排除 $W=\{0\}$。若 $W\ne0$，$I=W_\perp$ 是真理想，所以 $A/I$ 是非零交换幺 Banach 代数，存在特征，其拉回属于 $I^\perp=W$。

**f)** 若 $a$ 在 $U$ 上的 Gelfand 变换为零，则其支撑与 $\sigma(W)=V(I)$ 不交，因为 $U$ 包含该集合的邻域，且支撑在含单位的紧特征空间中自动紧。由 I 第 91 页命题 4，$a\in I$。即 $U_\perp\subset W_\perp$，取零化子便得 $W$ 包含于 $U$ 张成的弱星闭子空间。

**g)** 在 $\mathcal Gx=1$ 的邻域中，各特征 $\chi$ 都满足 $x\star\chi=\chi$。该等式对弱星极限保持，由 f) 可延及 $W$，特别延及 $\ell=x'$。类似地，若 $\mathcal Gx$ 在谱的一邻域上为零，则 $x\star\ell=0$。这里 $W$ 指由 $x'$ 生成的最小弱星闭不变子空间。

**h)** 由正则性，可取 $u_i$ 使 $\mathcal Gu_i=1$ 于 $\sigma_i$ 的一邻域、且在另一闭集的邻域上为零。置 $\ell_i=u_i\star\ell$。因为 $u_1+u_2$ 的变换在总谱的邻域等于 $1$，由 g) 有 $\ell=\ell_1+\ell_2$。又 $\sigma(\ell_i)\subset\sigma(\ell)$。若 $\chi$ 在另一部分，选 $v$ 的变换在 $\chi$ 取 $1$、支撑含在 $u_i$ 的变换为零的邻域中，则 $v u_i=0$（无根性），故 $v\star\ell_i=0$，并且因交换性也消去 $\ell_i$ 的整个循环子空间。由 d) 排除 $\chi\in\sigma(\ell_i)$，所以 $\sigma(\ell_i)\subset\sigma_i$。最后 $\ell=\ell_1+\ell_2$ 的循环子空间包含于两者循环子空间之和的弱星闭包；c) 给出 $\sigma(\ell)\subset\sigma(\ell_1)\cup\sigma(\ell_2)$。两部分互不相交，故各取等号。

---
