## 题面

**第 22 题**

令 $G$ 为群，$B$ 为 $G$ 的子群。

**a)** 证明下列条件等价：

**(i)** $B \cap gBg^{-1}$ 在 $B$ 中对所有 $g \in G$ 具有有限指数；

**(ii)** 关于 B 的每个双陪集 BgB 都是关于 B 的左陪集的有限并。

更精确地，证明对所有 $g \in G$，指数 $q_{g}$（$B \cap gBg^{-1}$ 在 B 中的指数）等于双陪集 BgB 中所包含的关于 B 的左陪集数。证明 $q_{gh} \leqslant q_{g}q_{h}$ 对所有 $g, h \in G$ 成立。

从现在起假设条件 (i) 和 (ii) 均已满足，并记 k 为可交换环。对 $t \in G/B$（分别对 $t \in B \backslash G/B$），记 $a_{t}$ 为从 G 到 k 的映射，其定义为 $a_{t}(g) = 0$（若 $g \notin t$）且 $a_{t}(g) = 1$（若 $g \in t$）。令 L（分别为 H）为由 $a_{t}$（其中 $t \in G/B$，分别 $t \in B \backslash G/B$）生成的 k-模。

**b)** 证明存在唯一的线性形式 $\mu$，定义在 $\mathbf{L}$ 上，使得 $\mu(a_t) = 1$ 对所有 $t \in \mathbf{G} / \mathbf{B}$ 成立。

**c)** 令 $\varphi \in \mathbf{L}$ 且 $\psi \in \mathbf{H}$。证明对所有 $x \in \mathbf{G}$，映射

$$
\theta_ {x}: y \mapsto \varphi (y) \psi (y ^ {- 1} x)
$$

属于 L，且映射 $\varphi * \psi : x \mapsto \mu(\theta_x)$ 属于 L。此外，若 $\varphi \in H$，则 $\varphi * \psi \in H$。证明映射 $(\varphi, \psi) \mapsto \varphi * \psi$ 使 H 成为 $k$ 上的代数，单位元为 $a_B$，并使 L 成为右 H-模。

代数 $\mathbf{H}$ 称为 $\mathbf{G}$ 关于 $\mathbf{H}$ 的 Hecke 代数，记作 $\mathrm{H}_k(\mathbf{G},\mathbf{B})$。

**d)** 证明对 $t, t' \in B \backslash G / B$，

$$
a _ {t} * a _ {t ^ {\prime}} = \sum_ {t ^ {\prime \prime}} m (t, t ^ {\prime}; t ^ {\prime \prime}) a _ {t ^ {\prime \prime}},
$$

其中，$m(t, t'; t'')$ 是包含于 $t \cap gt'^{-1}$ 的关于 B 的陪集数（对所有 $g \in t''$ 均如此）。

**e)** 令 G 通过左平移作用于 L。证明 H 在 L 上的作用定义了从 H 到由此得到的 G 在 L 上的线性表示的交换子的同构。

$^{*}f$ ) 假设 G 有限，且 k 的特征不整除 G 的阶。证明 $H_{k}(G,B)$ 在 k 上绝对半单（《代数》第 VIII 章，§7，第 5 项）（使用 Maschke 定理（第 V 章，附录）以及《代数》第 VIII 章 §5 第 1 项的命题 3）。

**g)** 假设 G 是拓扑群且 B 是 G 的紧开子群。证明条件 (i) 和 (ii) 得到满足，并且当 k = R 或 C 时，乘积 $\varphi * \psi$ 正是相对于 G 上右 Haar 测度的卷积乘积，其归一化条件为 $\mu(B) = 1$（参见《积分》第 VIII 章，§4，第 5 项）。

## 解答

**a)** 左陪集采用 $gB$ 的约定。$B$ 左作用在 $G/B$，$gB$ 的稳定子是 $B\cap gBg^{-1}$，轨道恰是 $BgB$ 内的这些陪集，故轨道–稳定子给精确计数。若 $BgB=\bigcup_i g_iB$、$BhB=\bigcup_j h_jB$，则 $BgBhB=\bigcup_{i,j}g_i h_jB$，包含 $BghB$，故 $q_{gh}\le q_gq_h$。

**b)** 各不同左陪集不交，指标函数组成 $L$ 的一组基。$\mu$ 即对有限系数求和。

**c)** 由于 $\psi$ 左 $B$-不变，$\theta_x$ 为右 $B$-不变，在 $G/B$ 上有有限支撑。于是
$$
(\varphi*\psi)(x)=\sum_{yB\in G/B}\varphi(y)\psi(y^{-1}x).
$$
结果右不变，支撑含于有限多个 $y\operatorname{supp}\psi$，从 a) 看也是有限左陪集并。$\varphi$ 若左不变，换指标 $yB\mapsto byB$ 得结果左不变。对 $\varphi\in L$、$\psi,\rho\in H$，展开 $(\varphi*\psi)*\rho$，固定首个指标 $uB$ 后，把第二指标 $vB$ 换成 $u^{-1}vB$，得到 $\varphi*(\psi*\rho)$；所有求和有限。$a_B$ 在 $H$ 中两侧为单位，在 $L$ 上右乘为恒等，直接代公式可见。这便是 $H_k(G,B)$ 及其右模。

**d)** 对 $x=g$，乘积求和只在 $y\in t$ 且 $y^{-1}g\in t'$ 时贡献一，等价于 $y\in t\cap gt'^{-1}$。因此为题给左陪集数，双不变性保证它只依赖 $t''$。

**e)** 右卷积算子 $R_\psi$ 与所有左平移交换，且 $R_\psi(a_B)=\psi$。反向若 $T$ 与 $G$ 交换，$T(a_B)$ 右不变且受 $B$ 左固定，故属 $H$；$a_B$ 的左平移是一组基，遂 $T=R_{T(a_B)}$。在通常算子复合下 $R_\psi R_\rho=R_{\rho*\psi}$，因此这是反同构，或说 $H^{\mathrm{op}}$ 与交换子同构。取反演 $a_{BgB}\mapsto a_{Bg^{-1}B}$ 在无限群中还须顾及左右指数，故一般直接使用反同构表述。

**f)** 此处应假定 $k$ 是域；只说交换环的特征不整除 $|G|$ 不够（如 $k=\mathbf Z$）。对允许的域及任一扩域，$L$ 就是置换表示 $k[G/B]$，由 Maschke 定理半单。过到代数闭域后，交换子是各等型重数对应的全矩阵代数之积。因 $H$ 的基与卷积公式在扩标量后保持，e) 即给 $H$ 的绝对半单性。

**g)** $B\cap gBg^{-1}$ 在紧群 $B$ 内开，故指数有限。题中的公式以**左** Haar 测度归一化为 $\mu_L(B)=1$，因为每个 $yB$ 是 $B$ 的左平移，积分恰为 c) 的和。若用右 Haar 测度，则同一积写为
$$
\int_G \varphi(xz^{-1})\psi(z)\,d\mu_R(z),
$$
由 $z=y^{-1}x$ 换元得到。字面把 $\varphi(y)\psi(y^{-1}x)$ 对右测度积分一般不同。例如 $G=\mathbf Q_p\rtimes p^{\mathbf Z}$、$B=\mathbf Z_p\rtimes\{1\}$，右 Haar 为加法测度乘离散计数，$g=(0,p)$ 的 $gB$ 测度为 $p^{-1}$。取 $\varphi=a_{gB},\psi=a_B,x=g$，字面右积分值为 $p^{-1}$，而题定乘积为一。

---
