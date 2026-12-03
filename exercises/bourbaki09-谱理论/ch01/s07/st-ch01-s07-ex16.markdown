## 题面

在下面的习题中，所有 Banach 空间都取在 C 上。

设 X 为局部紧空间，$\mu$ 为 X 上总质量为 1 的正测度，$f: X \to X$ 为满足 $f(\mu) = \mu$ 的映射。

**a)** 映射 $\varphi \mapsto \varphi \circ f$ 诱导出酉自同态 $u_{f}$，它定义在 $\mathrm{L}^2 (\mathrm{X},\mu)$ 上。

**b)** 实数 1 是 $u_f$ 的重数为 1 的特征值，其充要条件是：对 X 的每个满足 $f(A) = A$ 的可测子集 A，有 $\mu(A) \in \{0,1\}$。这时称 $f$ 是 $\mu$-遍历的。

**c)** 设 $\mathrm{E}\subset\mathrm{L}^{2}(\mathrm{X},\mu)$ 为 $u_{f}$ 关于特征值 1 的特征子空间。序列 $(v_{\mathrm{N}})_{\mathrm{N}\in\mathbf{N}}$ 定义为

$$
v _ {\mathrm{N}} = \frac {1}{\mathrm{N}} \sum_ {n = 0} ^ {\mathrm{N-1}} u _ {f} ^ {n}
$$

在赋以单收敛拓扑的空间 $\mathcal{L}(\mathrm{L}^{2}(\mathrm{X},\mu))$ 中收敛到 E 上的正交投影（"von Neumann 遍历定理"）。（注意 E 的正交补是 $u_{f}-1_{\mathrm{E}}$ 的像的闭包；然后验证 $v_{\mathrm{N}}(\varphi)\to0$ 当 $\varphi\in\mathrm{E}^{\circ}$ 时成立。）

$d)$ 定义 $\widetilde{u}_f$，即 $\mathrm{L}^1 (\mathrm{X},\mu)$ 的一个如 $a)$ 中那样的自同态，并令

$$
\widetilde {v} _ {\mathrm{N}} = \frac {1}{\mathrm{N}} \sum_ {n = 0} ^ {\mathrm{N-1}} \widetilde {u} _ {f} ^ {n}.
$$

对每个 $\varphi\in\mathrm{L}^{1}(\mathrm{X},\mu)$，序列 $(\widetilde{v}_{\mathrm{N}}(\varphi))_{\mathrm{N}\in\mathbf{N}}$ 在 $\mathrm{L}^{1}(\mathrm{X},\mu)$ 中收敛到元素 $\widetilde{\varphi}$，它属于 $\widetilde{u}_{f}$ 关于特征值 1 的特征子空间。（先考虑 $\varphi$ 有界的情形，并应用前一个问题。）

**e)** 设 I 为有限集，X = I $^{Z}$ 赋以 I 上的测度 $\mu_n$ 的乘积测度，其中 $\mu_n(i) = 1/\text{Card(I)}$ 对一切 $i \in \text{I}$ 成立。令 $f((i_n)) = (i_{n+1})$ 对一切 $(i_n) \in \text{X}$ 成立。那么 $f(\mu) = \mu$，且 $f$ 是 $\mu$-遍历的（“Bernoulli 移位”）。

$f)$ 设 $\mathrm{X} = \mathbf{R} / \mathbf{Z}$，$\mu$ 为 $\mathrm{X}$ 上的规范化 Haar 测度。设 $a \in \mathrm{X}$，令 $f(x) = x + a$。那么 $f(\mu) = \mu$，且 $f$ 是 $\mu$-遍历的当且仅当 $a$ 是某个无理数的类。

## 解答

**a)** 由 $f_*\mu=\mu$，复合保持几乎处处等价及 $L^2$ 范数，因此定义线性等距算子 $U=u_f$。但题面所称“酉”在一般情形需要额外的可逆性；等距不必满射。例如单位圆上的倍增映射保持 Haar 测度，但复合将 Fourier 基元 $e_n$ 送到 $e_{2n}$，像不含 $e_1$。若 $f$ 有保持测度的几乎处处逆，则复合的逆由该逆映射给出，此时确为酉。

**b)** 法文印本写的是 $f^{-1}(A)=A$，而非正像。若 $A$ 逆像不变，则 $\mathbf1_A$ 是 $U$ 的不动向量，故当不动空间只含常数时 $\mu(A)\in\{0,1\}$。反过来，若每个不变集合的测度为 $0$ 或 $1$，对任意不动函数的实、虚部分取有理水平集。它们逆像不变到零测集为止；可令 $B=\limsup_{n\to\infty}f^{-n}(A)$ 取得严格不变且几乎处处相同的集合。故所有水平集测度只有 $0$ 或 $1$，迫使函数各实部、虚部几乎处处为常数。因为 $1$ 本身不动，重数恰为 $1$。

**c)** 等距性已足够。若 $Ux=x$，则 $U^*x=U^*Ux=x$；若 $U^*x=x$，计算 $\|Ux-x\|^2$ 也得零。因此 $\ker(U^*-1)=E$，故 $E^\perp=\overline{\operatorname{ran}(U-1)}$。在 $E$ 上各平均为恒等；在 $x=(U-1)y$ 上，$v_Nx=(U^N-1)y/N\to0$。由 $\|v_N\|\le1$，此结论延及闭像 $E^\perp$，故强极限为到 $E$ 的正交投影。

**d)** $L^1$ 上复合仍为等距，故 $\widetilde v_N$ 都是收缩。对有界 $\varphi$，它同时属 $L^2$，c) 的收敛蕴含 $L^1$ 收敛。由有界函数在 $L^1$ 稠密及统一收缩界，任意 $\varphi$ 的平均是一列 $L^1$ Cauchy 列。又 $(\widetilde U-1)\widetilde v_N=(\widetilde U^N-1)/N$ 逐点强趋零，所以极限是不动向量。

**e)** 任意有限坐标柱集的测度在指标平移下保持，故 Bernoulli 移位保护乘积测度。若两个事件各只依赖有限多个坐标，时间平移足够大时坐标支撑不交，独立性给 $\mu(A\cap f^{-n}B)=\mu(A)\mu(B)$。有限坐标函数在 $L^2$ 中稠密，利用 Cauchy–Schwarz 与 $U$ 等距，将这条混合极限延到任意两个可测事件。对不变事件 $A$ 取 $B=A$，左边始终为 $\mu(A)$，故 $\mu(A)=\mu(A)^2$，由 b) 得遍历。

**f)** 平移保持 Haar 测度。Fourier 基元 $e_n(x)=e^{2\pi inx}$ 在复合下乘以 $e^{2\pi i n a}$，所以不动空间由满足 $na\in\mathbb Z$ 的基元张成。若 $a$ 为无理数类，只有 $n=0$，故遍历；若 $a$ 有理，存在非零 $n$ 满足该条件，故不遍历。

---
