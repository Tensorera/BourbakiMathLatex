## 题面

**第 8 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

所考察的所有 g-模（习题14和15中的模除外）均假定为有限维的。

令 g 为半单李代数；特别地，在本习题中不假定 g 是分裂的。令 $\bar{k}$ 为 k 的代数闭包，并令

$$
\pi : \operatorname{Gal} (\bar {k} / k) \to \operatorname{Aut} (\bar {\mathrm{R}}, \bar {\mathrm{B}})
$$

为§5习题8中定义的同态。令 $\operatorname{Gal}(\bar{k}/k)$ 通过 $\pi$ 作用于 $\bar{P}_{++}$（$\bar{R}$ 的相对于 $\bar{B}$ 的支配权集合）；令 $\Omega$ 为商 $\bar{P}_{++}/\operatorname{Gal}(\bar{k}/k)$ 中元素的代表元系。

**a)** 置 $\bar{g} = \bar{k} \otimes_{k} g$。若 I 是 $\bar{P}_{++}$ 的在 $\operatorname{Gal}(\bar{k}/k)$ 下稳定的有限子集，则与 I 相关的双边理想 $\bar{m}_{I}$ 是 $\operatorname{U}(\bar{g})$ 的双边理想，形如 $\bar{k} \otimes_{k} m_{I}$，其中 $m_{I}$ 是 $\operatorname{U}(g)$ 的双边理想。证明 $\operatorname{U}(g)$ 的每个有限余维双边理想都唯一地以这种方式得到。

**b)** 令 $\omega \in \Omega$，令 $\mathrm{I}(\omega)$ 为它在 $\operatorname{Gal}(\bar{k}/k)$ 下的轨道，令 $\mathrm{G}_{\omega}$ 为 $\omega$ 的稳定子；令 $k_{\omega}$ 为 $\bar{k}$ 的子扩张，按 Galois 理论与 $\mathrm{G}_{\omega}$ 对应。证明 $\mathrm{U}(\mathfrak{g})/\mathfrak{m}_{\mathrm{I}(\omega)}$ 是中心同构于 $k_{\omega}$ 的单代数。每个双边理想 $\mathfrak{m}$（$\mathrm{U}(\mathfrak{g})$ 中的），若 $\mathrm{U}(\mathfrak{g})/\mathfrak{m}$ 是有限维单代数，则  恰好是某个 $\mathfrak{m}_{\mathrm{I}(\omega)}$。

**c)** 群 $\operatorname{Gal}(\bar{k}/k)$ 通过 $\pi$ 作用于表示环 $\operatorname{R}(\mathfrak{g})$；以 $\operatorname{R}(\mathfrak{g})^{\mathrm{inv}}$ 表示 $\operatorname{R}(\mathfrak{g})$ 中由 $\operatorname{Gal}(\bar{k}/k)$ 不变元素组成的子环。证明映射 $[E] \to [\bar{k} \otimes_{k} E]$ 延拓为从 $\operatorname{R}(\mathfrak{g})$ 到 $\operatorname{R}(\mathfrak{g})^{\mathrm{inv}}$ 的单射同态，且其余核是挠群；该同态是同构，当且仅当对所有 $\omega \in \Omega$，$\operatorname{U}(\mathfrak{g})/\mathfrak{m}_{\operatorname{I}(\omega)}$ 都是 $k_{\omega}$ 上的矩阵代数；证明当 g 有 Borel 子代数时确实如此。$^{14}$

## 解答

**a)** Galois 在分裂单模标记上的作用为 $\pi$；计算时可先把共轭后的 Borel–Cartan 对内共轭到选定的一对，内共轭保持表示的同构类。由习题 7，有限余维理想与有限最高权集合一一对应。Galois 不变的有限余维子空间按线性下降定理降到 $k$；可对 PBW 的各个有限维子空间应用下降后取并，故无限维的 $U$ 也适用。理想条件可在扩域后检验。

**b)** 有限商扩域后是由一个轨道标记的矩阵代数直积。其中双边理想等价于子集；传递性使下降后的商单。扩域后的中心按轨道分解为 $\bar k^{I(\omega)}$，下降后是 $\bar k^{G_\omega}=k_\omega$。对于多于一个轨道的集合，轨道投影给出非平凡中心幂等元，故不能单。

**c)** 每个有限维单商是 $k_\omega$ 上的中心单代数 $M_s(D)$。取其单模，扩到 $\bar k$ 后对轨道中的每个标记都出现 $d=\sqrt{\dim_{k_\omega}D}$ 次。因此表示环在加法基上的映射为各轨道坐标乘相应的正整数 $d$，故单射且余群为挠群，满射恰当所有 $d=1$。若有 $k$-Borel，取其中的 $k$-Cartan。在 $k_\omega$ 上，最高权 $\omega$ 已定义，赋予 Borel 一维表示 $h\mapsto\omega(h)$、正根幂零理想映零。诱导模扩域后为 Verma 模，其唯一极大真子模按唯一性 Galois 不变，故下降。所得简单商扩域后仍单而且最高权为 $\omega$，由密度定理对应的中心单代数已分裂。

---
