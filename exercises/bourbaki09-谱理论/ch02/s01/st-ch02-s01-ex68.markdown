## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

我们把 G 的群运算写成加法。设 $\Gamma$ 为 G 的一个离散子群，使得 $G / \Gamma$ 是紧的。设 $\Lambda = \Gamma^{\perp}$ 为 $\Gamma$ 在 $\widehat{G}$ 中的正交补；由于 $\widehat{G / \Gamma}$ 与 $\Lambda$ 等同（后者是 $\widehat{G}$ 的离散子群），并且 $\widehat{G} / \Lambda$ 是紧的（因为它的对偶与 $\Gamma$ 等同）。

我们假设 G 上的 Haar 测度如此选取，使得对偶测度 $d\chi$ 在 $\widehat{G}$ 上除以 $\Lambda$ 上的计数测度所得之商，是 $\widehat{G}/\Lambda$ 上的规范化 Haar 测度（INT，VII，§ 2，第 2 节，定义 1）。

**a)** 存在 $\Omega$（$\widehat{\mathbf{G}}$ 的一个可测子集），它与 $\mathbf{G}$ 模 $\Lambda$ 的每个类恰好交于一点；$\Omega$ 的测度等于 1。

**b)** 对 $x\in \mathbf{G}$，置

$$
\varphi (x) = \int_ {\Omega} \chi (x) d \chi .
$$

函数 $\varphi$ 是连续的；它满足 $\varphi(0) = 1$ 以及 $\varphi(\gamma) = 0$（对所有 $\gamma \in \Gamma - \{0\}$）。

**c)** 证明 $\varphi$ 属于 $\mathrm{L}^2 (\mathrm{G})$ 且 $\| \varphi \| _2 = 1$。对每个 $\gamma \in \Gamma -\{e\}$，有

$$
\int_ {\mathrm{G}} \varphi (x) \overline {{\varphi (\gamma - x)}} d x = 0.
$$

**d)** 设 $f \in \mathrm{L}^{2}(\mathrm{G})$ 满足：$\mathcal{F}(f)$ 在 $\Omega$ 之外几乎处处为零。证明

$$
f = \sum_ {\gamma \in \Gamma} f (\gamma) \boldsymbol {\delta} _ {\gamma} (\varphi)
$$

（在 $\mathrm{L}^2 (\mathrm{G})$ 中），其中 $\delta_{\gamma}(\varphi)(x) = \varphi (x - \gamma)$。此外，我们有

$$
\int_ {\mathrm{G}} | f (x) | ^ {2} d x = \sum_ {\gamma \in \Gamma} | f (\gamma) | ^ {2}.
$$

**e)** 存在 G 上唯一的连续函数，它与 f 几乎处处相等。若 f 是连续的，则

$$
f = \sum_ {\gamma \in \Gamma} f (\gamma) \boldsymbol {\delta} _ {\gamma} (\varphi)
$$

（在 $\mathcal{C}(\mathrm{G})$ 中）。

**f)** 特殊化到 G = R 且 $\Lambda = hZ$（其中 h > 0）的情形，取 $\Omega = [-h, h[$。

## 解答

**a)** 记 $K=\widehat G$、$p:K\to K/\Lambda$。选取零点开邻域 $U$ 使 $(U-U)\cap\Lambda=\{0\}$。$p$ 在每个 $t+U$ 上是到开集的同胚，因为商映射开且其限制单射。由紧性用有限个 $p(t_j+U)$ 覆盖，按下标顺序减去前面各集得到 Borel 分割 $B_j$。每个 $B_j$ 用相应局部逆像提升，取有限并得到 Borel 基本域 $\Omega$。$\Omega$ 平移分割 $K$；商积分公式和规定的测度归一化对 $1_\Omega$ 给出其测度恰为 $1$。

**b)** $\varphi$ 是 $1_\Omega$ 的 Fourier 逆变换，由 $1_\Omega\in L^1(K)$ 知 $\varphi$ 连续。$\varphi(0)=1$。对 $\gamma\in\Gamma$，函数 $\chi\mapsto\chi(\gamma)$ 下降为 $K/\Lambda$ 的特征标；当 $\gamma\ne0$ 时由 Pontryagin 对偶性它非平凡。由商积分公式，$\varphi(\gamma)$ 等于其 Haar 积分，因此为 $0$。

**c)** Plancherel 给出 $\varphi\in L^2(G)$ 和 $\|\varphi\|_2=\|1_\Omega\|_2=1$。平移的正确正交式为
$$
\int_G\varphi(x)\overline{\varphi(x-\gamma)}\,dx
=\int_\Omega\chi(\gamma)\,d\chi=\varphi(\gamma).
$$
法文版也把第二个自变量印成 $\gamma-x$ 并加了共轭。该积分实际等于 $\int_{\Omega\cap(-\Omega)}\chi(\gamma)\,d\chi$，一般不等于 $0$。例如 $G=\mathbf R$、$\Gamma=\Lambda=\mathbf Z$，取基本域 $\Omega=[-1/2,0)\cup[1,5/4)\cup[1/4,1/2)$，对 $\gamma=1$ 该积分等于 $2\int_{1/4}^{1/2}\cos(2\pi t)\,dt=-1/\pi$。保留 $\gamma-x$ 并去掉共轭也可得到正确的式子，此时卷积的 Fourier 变换是 $1_\Omega^2=1_\Omega$。

**d)** 经 a) 的 Borel 分割，取商映射和测度识别得到 $L^2(\Omega)\simeq L^2(K/\Lambda)$；同一商积分公式对任意非负函数给出测度对应。紧群的 Fourier 基定理表明 $\chi\mapsto\overline{\chi(\gamma)}$（$\gamma\in\Gamma$）构成 $L^2(\Omega)$ 的正交归一基。又 $\widehat f\in L^1(K)$，因为它的支集测度为 $1$；故可用 Fourier 逆积分选取 $f$ 的连续代表。$\widehat f$ 在上述基的系数为
$$
\int_\Omega\widehat f(\chi)\chi(\gamma)\,d\chi=f(\gamma).
$$
将正交展开逆变换，即得 $L^2$ 中的题式及 Parseval 等式。

**e)** 连续代表由上一问的逆积分给出，唯一性来自每个非空开集都有正 Haar 测度。令 $f_F$ 是 d) 中在有限 $F\subset\Gamma$ 上的部分和，$\widehat f_F$ 也支撑于 $\Omega$。因此
$$
\|f-f_F\|_\infty\le\|\widehat f-\widehat f_F\|_1
\le\|\widehat f-\widehat f_F\|_2\longrightarrow0.
$$
所以级数按所有有限部分和收敛，且在全群上一致。

**f)** 若 $\Lambda=h\mathbf Z$，则 $\Gamma=h^{-1}\mathbf Z$，基本域可选 $\Omega=[-h/2,h/2)$。题面的 $[-h,h)$ 长度为 $2h$，每个陪集交两点。以频域 $d\chi=d\xi/h$、时域 $dx=h\,dt$ 归一化，得到
$$
\varphi(t)=\frac{\sin(\pi ht)}{\pi ht},\qquad
f(t)=\sum_{n\in\mathbf Z}f(n/h)\frac{\sin(\pi(ht-n))}{\pi(ht-n)},\qquad
h\int_{\mathbf R}|f(t)|^2\,dt=\sum_{n\in\mathbf Z}|f(n/h)|^2.
$$
每个商在分母为零时取连续延拓值 $1$。级数在 $L^2(h\,dt)$ 中和一致范数下收敛。若保留带宽区间 $[-h,h)$，应改取 $\Lambda=2h\mathbf Z$，采样步长相应为 $1/(2h)$。

---
