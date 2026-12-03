## 题面

设 $n \in \mathbf{N}$ ，$\mathrm{U} \subset \mathbf{R}^n$ 是开集。

**a)** 设 $f \in \mathcal{D}'(\mathrm{U})$ 。开集 $\mathrm{W} \subset \mathrm{U}$ （使得 $f$ 到 W 的限制为零）的并 V 在 U 中是开的。

f 的支撑称为 V 的余集；它是 U 的闭子集。

**b)** 设 $f \in \mathcal{D}'(\mathrm{U})$ ，$\varphi \in \mathcal{D}(\mathrm{U})$ 的支撑与 f 的支撑不相交。我们有 $\langle f, \varphi \rangle = 0$ 。

**c)** 设 $f \in \mathcal{D}'(\mathrm{U})$ 且 $\alpha \in N^{n}$ 。$\partial^{\alpha}f$ 的支撑含于 f 的支撑。

**d)** 若 $f \in \mathcal{D}'(\mathrm{U})$ 是与测度 $\nu$ 相伴的广义函数，则 f 的支撑与 $\nu$ 的支撑重合。

**e)** 设 $f$ 是 U 中具有紧支撑的广义函数。线性形式 $f$ 可延拓为空间 $\mathcal{C}^{\infty}(\mathrm{U})$ 上的连续线性形式。

**f)** U 中具有紧支撑的广义函数所成的空间可等同于空间 $\mathcal{C}^{\infty}(\mathrm{U})$ 的对偶。

$g)$ 设 $f \in \mathcal{D}'(\mathbf{R}^n)$ 是具有紧支撑的广义函数。我们有 $f \in \mathcal{S}'(\mathbf{R}^n)$ 。$h)$ 设 $f \in \mathcal{D}'(\mathbf{R}^n)$ 是具有紧支撑的广义函数。$f$ 的傅里叶变换属于 $\mathcal{C}^\infty(\mathbf{R}^n)$ ；它是连同其所有导数都具有多项式增长的函数。

## 解答

**(a, b)** 使 $f$ 的限制为零的开集之并 $V$ 为开集，故其补为相对闭集。若测试函数的紧支撑含于 $V$，可用有限个这样的开集覆盖该支撑，取从属于覆盖的光滑单位分解，并将测试函数写成相应有限和。每项被 $f$ 消去，故所得配对为零。特别地，$f$ 在整个 $V$ 上为零。

**(c)** 在 $f$ 为零的任何开集上，$f$ 消去该开集内任一测试函数的所有导数，故 $\partial^\alpha f$ 的限制仍为零。

**(d)** 若测度在开集上为零，对应分布亦为零。反之，若在该开集上对所有光滑紧支撑函数积分均为零，由光滑逼近（支撑固定在开集的一个紧子集内）可知对所有连续紧支撑函数也如此，因而限制测度为零。两者最大的消失开集相同。

**(e, f)** 若 $C=\operatorname{supp}f$ 紧，取 $\chi\in\mathcal D(U)$ 在 $C$ 的一个邻域上等于 $1$。定义 $f$ 在 $\psi\in C^\infty(U)$ 上的延拓值为 $\langle f,\chi\psi\rangle$。由 (b) 它不依赖于 $\chi$，且 $C^\infty(U)\to C_{\operatorname{supp}\chi}^\infty(U)$ 的乘法映射连续，故延拓连续。测试函数在 $C^\infty(U)$（紧集上的各阶导数拓扑）中稠密，因为可用紧集穷竭的截断逼近，故延拓唯一。反过来，$C^\infty(U)$ 上的连续线性形式受某个紧集上的有限阶导数半范数控制；其限制为分布，且在该紧集的补上为零。

**(g, h)** $\mathcal S(\mathbb R^n)\hookrightarrow C^\infty(\mathbb R^n)$ 连续，故紧支撑分布是缓增的。记 $\widehat f(y)=\langle f,e^{-2\pi i x\cdot y}\rangle$，此处用 (e) 的延拓。可在配对内对 $y$ 任意次求导，所得为 $\langle f,(-2\pi i x)^\alpha e^{-2\pi i x\cdot y}\rangle$。因延拓只由某紧集上的至多 $m$ 阶 $x$ 导数控制，这些值对每个固定 $\alpha$ 都有 $C_\alpha(1+|y|)^m$ 的界。对任意 Schwartz 函数，把其傅里叶积分代入配对，并借该多项式界交换积分和 $f$（截断积分在相应紧集的各阶导数意义下收敛），便验证该函数确实表示分布傅里叶变换。

---
