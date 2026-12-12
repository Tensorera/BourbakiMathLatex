## 题面

**a)** 设 f 是 T 到拟完备 Hausdorff 局部凸空间 F 中的标量局部可积映射。则 $m = f \cdot \mu$ 是取值于 $F'^{*}$ 的向量测度（对拓扑 $\sigma(F'^{*}, F')$）。试证：若这一测度是绝对连续的（对在 $F'$ 的等度连续子集上一致收敛的拓扑），且此外 f 是 $\mu$-可测的（对 F 的原拓扑），则 m 是取值于 F 的向量测度。（利用 §1 第 2 号命题 8。）若 F 是 Banach 空间，且对某个 p > 1，$\langle z', f \rangle$ 属于 $\overline{\mathcal{L}}^{p}(\mu)$（对一切 $z' \in F'$），则测度 m 是绝对连续的（参见习题 14 a））。

**b)** 设 $\mathrm{I} = [0,1]$，$f$ 是定义在 $\mathrm{I} \times \mathrm{I}$ 上（利用连续统假设）的函数，使得对每个 $t \in \mathrm{I}$，$s \mapsto f(s,t)$ 是一个可数集的特征函数，而对每个 $s \in \mathrm{I}$，$t \mapsto f(s,t)$ 是一个可数集的余集的特征函数（第 V 章 §8，习题 7 c)）。用 $\mathrm{I}_0$ 表示赋有离散拓扑的区间 I，用 F 表示 I 上有界函数的 Banach 空间 $\mathcal{B}(\mathrm{I}) = \mathrm{L}^\infty(\mathrm{I})$；可把 F 与空间 $\mathcal{C}(\widetilde{\mathrm{I}}_0)$——即 $\mathrm{I}_0$ 的 Stone-Čech 紧化上的连续函数所成的空间——等同起来。对每个 $s \in \mathrm{I}$，用 $\mathbf{g}(s)$ 表示 F 的元素 $t \mapsto f(s,t)$；试证 $\mathbf{g}$ 对 I 上的 Lebesgue 测度 $\mu$ 是标量可积的；但 $\int \mathbf{g} d\mu$ 不属于 F。更确切地说，$\mathbf{g} \cdot \mu$ 是取值于 $\mathrm{F}''$ 的向量测度，等于 $\mathbf{c}\mu$，其中 $\mathbf{c}$ 是与 $\widetilde{\mathrm{I}}_0 - \mathrm{I}_0 = \mathrm{E}$ 的特征函数等同的常向量（参见习题 12 a））。（把 $\widetilde{\mathrm{I}}_0$ 上的每个正测度分解为一个原子测度与一个弥散测度之和（第 V 章 §5，第 10 号，命题 15），并注意弥散测度由 E 承载。）由此推出：不存在任何 $\mu$-可测函数 $\mathbf{h}$（取值于 $\mathbf{F}$ 的），使 $\mathbf{h} - \mathbf{g}$ 是标量 $\mu$-可忽略的（利用 $a$））。

## 解答

**a)** 取 $\varphi\in\mathcal K(T)$、紧支集 $K$。由 Lusin 性取递增紧片 $K_n\subset K$，其上 $f$ 连续且 $\mu(K\setminus K_n)\to0$。各 $\int_{K_n}\varphi f\,d\mu$ 属于 $F$，因为 $f(K_n)$ 的闭绝对凸包完备有界，可用 §1 命题 8。强绝对连续性对每个等度连续极集给出尾积分的一致小量估计，因此这些向量对原拓扑为有界 Cauchy 列。拟完备性使极限在 $F$，从标量积分可知极限就是 $m(\varphi)$。在固定紧支集的单位球上，取值后有弱有界性，故得到 $F$ 值向量测度。Banach 情形的额外条件藉闭图定理给出 $F'\to L^p$，$z'\mapsto[\langle z',f\rangle]$ 的连续性；其图闭由逐点极限和 $L^p$ 收敛子列。于是 Hölder 估计如习题 14(a) 给出绝对连续性。

**b)** 记 $X=\beta I_0$，$S_s=\{t:f(s,t)=0\}$，并令
$$
Q=\bigcup_{C\subset I_0,\ C\text{ 可数}}\overline C^{\,X}.
$$
离散子集的闭包在 $X$ 中开闭，故 $Q$ 开。$g(s)$ 的连续延拓是 $\mathbf1_{X\setminus\overline S_s}$。对任一有限正 Radon 测度 $\lambda$，由内正则和有限覆盖，每个紧子集 $L\subset Q$ 包含于某个可数 $C$ 的闭包；再取可数并，得到一个可数 $C_0$ 使 $\lambda(\overline C_0)=\lambda(Q)$。对于每个 $t\in C_0$，$t\notin S_s$ 的 $s$ 至多可数，所以对余可数的 $s$ 有 $C_0\subset S_s$，从而 $\lambda(\overline S_s)=\lambda(Q)$。对正负部分分别应用，得到所有标量化几乎处处等于常数 $\lambda(X\setminus Q)$，故 $g$ 标量可积，且 $g\cdot\mu=c\mu$，其中 $c=\mathbf1_{X\setminus Q}\in F''$。

这里精确公式中的 $X\setminus Q$ 不能换成题面的 $X\setminus I_0$：在可数无穷 $C\subset I_0$ 上任一自由超滤点属于 $\overline C\setminus I_0$，而在该点用 Dirac 测试，上述积分等于零。另一方面，任一包含余可数滤子的超滤点不属于 $Q$，故 $c$ 非零；它在稠密集 $I_0$ 上为零，因而不连续，即 $c\notin F$。$c\mu$ 显然强绝对连续（其各标量密度由测试范数一致控制）。若有强可测的 $h$ 与 $g$ 标量几乎处处相等，则 (a) 使 $c\mu$ 取值于 $F$，特别是 $\int h\,d\mu=c\in F$，矛盾。

---
