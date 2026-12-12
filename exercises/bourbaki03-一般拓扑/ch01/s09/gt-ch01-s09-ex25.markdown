## 题面

¶ a) 设 X 为可达空间，$\Phi$ 为 X 上具有由闭集组成的基的滤子所成之集。证明：集 $\Phi$ 是归纳的，并设 $X''$ 为 $\Phi$ 中极大滤子所成之集。

b) 对 X 的每个开子集 U，设 $U^{*}$ 为滤子 $F \in X''$（$U \in F$ 者）所成之集。若 U、V 为 X 的两个开子集，则

$$
(\mathrm{U} \cap \mathrm{V}) ^ {*} = \mathrm{U} ^ {*} \cap \mathrm{V} ^ {*} \quad \text { and } \quad (\mathrm{U} \cup \mathrm{V}) ^ {*} = \mathrm{U} ^ {*} \cup \mathrm{V} ^ {*}
$$

（注意：若 $\mathfrak{F} \in \mathbf{X}''$ 满足 $\mathbf{U} \notin \mathfrak{F}$，则 $\mathbf{X} = \mathbf{U} \in \mathfrak{F}$）。证明：诸集 $\mathbf{U}^*$ 构成 $\mathbf{X}''$ 上一个拓扑的基，且在此拓扑下 $\mathbf{X}''$ 是拟紧的[利用上述注意，验证公理 $(\mathbf{C}''')$]并且是可达的[若 $\mathfrak{F}, \mathfrak{G}$ 是 $\mathbf{X}''$ 的两个不同元素，证明存在两个不相交的闭子集 $\mathbf{A}$ 与 $\mathbf{B}$（$\mathbf{X}$ 中的），使得 $\mathbf{A} \in \mathfrak{F}$ 且 $\mathbf{B} \in \mathfrak{G}$]。

c) 对每个 $x \in \mathbf{X}$，设 $\varphi(x)$ 为 $\mathbf{X}$ 上以单个集 $\{x\}$ 为基的超滤子。证明：$\varphi$ 是 $\mathbf{X}$ 到 $\mathbf{X}''$ 的一个稠密子集上的同胚，且若 $\mathbf{X}$ 是拟紧的（且可达的），则 $\varphi(\mathbf{X}) = \mathbf{X}''$。

d) 证明：对每个连续映射 $f$（$\mathbf{X}$ 到紧空间 $\mathbf{Y}$ 中的映射），存在唯一的连续映射 $g: \mathbf{X}'' \to \mathbf{Y}$，使得 $f = g \circ \varphi$。

e) 设 $\tilde{\mathbf{X}}$ 为与 $\mathbf{X}''$ 相伴随的泛豪斯多夫空间（§ 8，习题 27）；证明：典范映射 $\psi: \mathbf{X}'' \to \tilde{\mathbf{X}}$ 是满射，且 $\tilde{\mathbf{X}}$ 是紧的。于是，$\mathbf{X}$ 到紧空间 $\mathbf{Y}$ 中的每个连续映射都可以唯一地写成 $f = h \circ \psi \circ \varphi$ 的形式，其中 $h: \tilde{\mathbf{X}} \to \mathbf{Y}$ 是连续的。

## 解答

**(a)** 非空链的并是真滤子，以链上各闭基之并为基，给上界。因而可沿此类滤子使用 Zorn 引理。若 $\mathfrak F$ 是一个极大者，闭集 $C\notin\mathfrak F$ 必与某闭基元 $D\in\mathfrak F$ 不交；否则加上 $C$ 仍生成一个有闭基的真滤子，矛盾。

**(b)** 特别若 $U$ 开且不在 $\mathfrak F$，则 $X\setminus U\in\mathfrak F$：如该闭补也不在其中，按 (a) 有一个闭基元含于 $U$，矛盾。因此对开集，$U$ 和其补恰有一个属于 $\mathfrak F$。两式由滤子的有限交与这一补集判据得到，故 $U^*$ 成基。非空闭子基可写为
$C^\#=\{\mathfrak F:C\in\mathfrak F\}=X''\setminus(X\setminus C)^*$，
其中 $C$ 闭。若一族这种闭集有有限交性质，则相应的 $C$ 族有有限交性质，可生成有闭基的滤子，延拓为一个极大者，即为总交的点。由子基紧性判据，$X''$ 拟紧。
若 $\mathfrak F\ne\mathfrak G$，有闭集 $C\in\mathfrak F\setminus\mathfrak G$，由 (a) 有闭集 $D\in\mathfrak G$ 与它不交。则 $(X\setminus C)^*$ 含 $\mathfrak G$ 不含 $\mathfrak F$，而 $(X\setminus D)^*$ 反之，这给 $T_1$。

**(c)** $X$ 可达，故单点滤子有闭基且极大。$\varphi^{-1}(U^*)=U$，所以单射 $\varphi$ 是到其像的同胚。每个非空基元 $U^*$ 有 $U\ne\varnothing$，于是含某 $\varphi(x)$，故像稠密。若 $X$ 拟紧，每个极大有闭基的滤子的闭成员有公共点 $x$，它便包含于 $x$ 的主滤子，极大性给等号。

**(d)** 给连续 $f:X\to Y$，$Y$ 紧 Hausdorff。因 $Y$ 拟紧，像滤子 $f_*\mathfrak F$ 有聚点 $y$。对 $y$ 的闭邻域 $K$，$f^{-1}(K)$ 必属于 $\mathfrak F$：若不属于，由 (a) 取与之不交的闭基元 $D$，则 $f(D)$ 避开 $K$，不可能有聚点 $y$。因 $Y$ 正则，像滤子即收敛于 $y$，由 Hausdorff 性唯一。定义 $g(\mathfrak F)=y$。在主滤子上正好是 $f$。给 $y$ 的开邻域 $V$，取开 $W$ 使 $y\in W\subset\overline W\subset V$；则 $(f^{-1}W)^*$ 是 $\mathfrak F$ 的开邻域。对于其中任一滤子，其像极限属于 $\overline W$，故 $g$ 连续。稠密性与目标 Hausdorff 性给唯一。

**(e)** 可按 §8 习题 27(c) 取到所有有界基数候选 Hausdorff 空间的对角像作为泛对象，故其泛映射满射。或者把任一泛映射缩小到像并用泛性质构造逆，得到同一满射性。由 (b) 其像拟紧，且 Hausdorff，故紧。再用 (d) 延拓到 $X''$，用 Hausdorff 反射的泛性质分解经 $\psi$，给唯一 $h$。

---
