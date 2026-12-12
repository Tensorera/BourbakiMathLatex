## 题面

\*设 G 是一个局部紧交换群。用 $\widehat{G}$ 表示 G 的对偶群，用 $\alpha$ 表示 $\widehat{G}$ 上的一个 Haar 测度。对 G 上的每个有界测度 $\mu$，用 $\mathcal{F}\mu$ 表示 $\mu$ 的 Fourier 变换，它是群 $\widehat{G}$ 上的一个函数（cf. Theor. spec., Ch. II, §1, No. 2）。

**a)** Fourier 变换 $\mathcal{F}$ 是从赋以紧拓扑的 $\mathcal{M}_{+}^{b}(\mathrm{G})$ 到赋以紧收敛拓扑的 $\mathcal{C}^b (\widehat{\mathrm{G}})$ 中的一个连续映射。（利用 No. 6 的 Prop. 13 的推论。）

**b)** 设 $\mathfrak{F}$ 是 $\mathcal{M}_+^b (\mathrm{G})$ 上的一个滤子，$\Phi$ 是 $\widehat{\mathrm{G}}$ 上的一个有界连续函数；假设 $\lim_{\lambda ,\mathfrak{F}}(\mathcal{F}\lambda)\cdot \alpha = \Phi \cdot \alpha$（淡收敛）且 $\lim_{\lambda ,\mathfrak{F}}(\mathcal{F}\lambda)(0) = \Phi (0)$。证明滤子 $\mathfrak{F}$ 紧收敛到一个测度 $\mu$，使得 $\mathcal{F}\mu = \Phi$（应用 Stone-Weierstrass 定理证明：G 上具有紧支撑的连续函数的 Fourier 变换所成的集合，是 $\mathcal{C}^0 (\overline{\mathrm{G}})$ 中对一致收敛的稠密线性子空间；接着注意 $\lim_{\lambda ,\mathfrak{F}}\int (\mathcal{F}\lambda)\cdot u d\alpha = \int \Phi u d\alpha$ 对每个 $u\in \mathrm{E}$ 成立，且滤子 $\mathfrak{F}$ 含有有界测度的一个淡紧集合；由此推出滤子 $\mathfrak{F}$ 至多有一个聚点，然后推出它紧收敛）。

**c)** 设 $\mathfrak{F}$ 是 $\mathcal{M}_{+}^{b}(\mathrm{G})$ 上具有可数基的一个滤子。为使 $\mathfrak{F}$ 紧收敛到一个有界正测度 $\mu$，必要且充分的是存在一个连续函数 $\Phi$（在 $\widehat{\mathbf{G}}$ 上），使得 $\mathcal{F}\lambda$ 逐点收敛到 $\Phi$（关于 $\mathfrak{F}$），此时 $\mathcal{F}\mu = \Phi$（$P$ . Lévy 定理）。*

## 解答

**a)** $(x,\gamma)\mapsto\overline{\gamma(x)}$ 在 $G\times\widehat G$ 上连续，且绝对值为 1。No. 6 命题 13 的推论应用于此函数，给出 $\mathcal F\mu$ 连续有界，并且 $\mu\mapsto\mathcal F\mu$ 对正测度紧收敛与变换紧集上一致收敛连续。

**b)** 对 $u\in\mathcal K(\widehat G)$ 定义
\[
v_u(x)=\int_{\widehat G}\overline{\gamma(x)}u(\gamma)\,d\alpha(\gamma).
\]
由 Riemann–Lebesgue，$v_u\in\mathcal C_0(G)$。功能分析部分的稠密性应当使用定义在 $\widehat G$ 上的紧支集函数 $u$，所得变换定义在 $G$ 上。所有 $v_u$ 构成子代数，因乘积来自 $u$ 的卷积、复共轭来自共轭反演；$\mathcal K(\widehat G)$ 对这些运算封闭。它们分离 $G$ 的点且不同时在任意一点消失：由对偶性选相关字符 $\gamma$，在其小邻域以非负紧支集函数聚集积分，便能保留所需的非零值或两点评价之差。局部紧版本的 Stone–Weierstrass 给出它们在 $\mathcal C_0(G)$ 中一致稠密。

题设在 $0$ 处收敛意味着总质量 $\lambda(1)$ 沿滤子有界。因此有一成员落在总质量一致有界的正测度集合内，而该集合对淡拓扑紧。借 Fubini 和题设的淡收敛，
\[
\lambda(v_u)=\int_{\widehat G}(\mathcal F\lambda)u\,d\alpha
\ \longrightarrow\ \int_{\widehat G}\Phi u\,d\alpha.
\]
由于稠密性，所有淡聚点在 $\mathcal C_0(G)$ 上相同，故滤子淡收敛到唯一有限正测度 $\mu$。再由同一积分等式，$\mathcal F\mu=\Phi$ 在 Haar 几乎处处成立；两者连续而 Haar 在每个非空开集上为正，故处处相等。特别 $\mu(1)=\Phi(0)=\lim\lambda(1)$。局部紧空间上，正测度的淡收敛加总质量收敛给出紧收敛：以 $0\le h\le1$ 的紧支集函数使 $\mu(1-h)$ 小，$\lambda(1-h)$ 也趋同一个数，遂可用 $hf$ 逼近任一 $f\in\mathcal C^b(G)$ 的积分。

**c)** 必要性由 **a)**。反之，逐点极限在 $0$ 的值就是质量极限，故滤子某一成员中质量一致有界，且 $\Phi$ 有界。对每个 $u\in\mathcal K(\widehat G)$，积分 $\int(\mathcal F\lambda)u\,d\alpha$ 沿滤子趋于 $\int\Phi u\,d\alpha$：若失败，取一个递减可数基，从每一基成员选出一个使积分偏差保持正下界的 $\lambda_n$；这些变换仍逐点收敛并统一有界，紧支集上的主导收敛给出矛盾。这就是 **b)** 所需的淡收敛，另一个假设也已成立，结论随之得到。

---
