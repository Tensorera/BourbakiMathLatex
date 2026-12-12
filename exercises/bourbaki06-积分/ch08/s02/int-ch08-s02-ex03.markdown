## 题面

设 G 为局部紧群，U 是 G 在一个局部凸空间 E 中的连续线性表示，E' 是赋有强拓扑的 E 的对偶。

**a)** 证明对 G 的每个紧子集 K，${}^{t}U(K)$ 是等度连续的。

**b)** 设 $\mathbf{F}$ 是由这样的 $a' \in \mathbf{E}'$ 所成的集合：映射 $s \mapsto {}^t U(s)a'$ （$\mathbf{G}$ 到 $\mathbf{E}'$ 中的）是连续的。证明 $\mathbf{F}$ 是 $\mathbf{E}'$ 的一个闭线性子空间，在 ${}^t U(\mathbf{G})$ 下稳定，并且限制到 $\mathbf{F}$ 上、由 $U$ 的逆步表示所得的表示是连续的。

**c)** 假设 E 是拟完备的。设 $\alpha$ 是 G 上的一个左 Haar 测度。证明 $f \mapsto U(f \cdot \alpha)$ 是 $\mathcal{K}(\mathrm{G})$ 到赋有有界收敛拓扑的 $\mathcal{L}(\mathrm{E};\mathrm{E})$ 中的连续映射。（利用 Ch. VI, §1, No. 7 的 Prop. 17。）证明 F 在 $E'$ 中弱稠密。（证明 ${}^{t}U(f)a' \in F$ 对所有 $a' \in E'$ 与 $f \in \mathcal{K}(\mathrm{G})$ 都成立，然后利用引理 4 的推论 3。）由此推出：若 E 是半自反的，则 U 在赋有强拓扑的 $E'$ 中的逆步表示是连续的。

**d)** 证明：若取 U 为 G 在 $\mathrm{L}^{1}(\mathrm{G},\alpha)$ 中的左正则表示（$\alpha$ 仍为 G 上的左 Haar 测度），则 F 是由一致连续函数所构成的 $\mathrm{E}' = \mathrm{L}^{\infty}(\mathrm{G},\alpha)$ 的子空间。

## 解答

**a)** 对 $E$ 中有界集 $B$，$B_K=\bigcup_{s\in K}U(s)B$ 仍有界，因为 $U(K)$ 等度连续。于是强半范数 $p_B$ 满足 $p_B(\,{}^tU(s)a')\le p_{B_K}(a')$。

**b)** 线性与不变性由群律得到。若 $a'_i\in F$ 强收敛于 $a'$，则由 **a)**，它们的轨道在每个紧参数集上一致趋于 $a'$ 的轨道。每个点有紧邻域，从而该极限轨道连续。故 $F$ 强闭。将 **a)** 的局部等度连续性与 $F$ 上的轨道连续性合用，得到作用 $(s,a')\mapsto{}^tU(s^{-1})a'$ 联合连续。

**c)** 令 $U(f)=\int f(s)U(s)\,d\alpha(s)$。对固定紧集 $K$ 上支承的 $f$、有界集 $B\subset E$ 和连续半范数 $p$，
$$
\sup_{x\in B}p(U(f)x)\le \alpha(K)\|f\|_\infty
      \sup_{s\in K,\,x\in B}p(U(s)x).
$$
右端最后一项有限，故按 $\mathcal K(G)$ 的归纳极限拓扑得到所需连续性。设 $r_s:G\to G$ 是 $t\mapsto ts$。有 $U(f)U(s)=U((r_s)_*(f\alpha))$，而这一推前的连续密度随 $s$ 在 $\mathcal K(G)$ 中连续变化。对固定 $a'$ 取转置应用即得 $\,{}^tU(f)a'\in F$。若 $x\in E$ 消灭 $F$，则对所有 $f$ 有 $U(f)x=0$。取积分为一且支集缩向单位元的非负 $f$，由轨道连续性得 $x=0$。由对偶分离性，$F$ 弱稠密。半自反时强对偶的连续对偶即 $E$，它的闭线性子空间也是弱闭，故 $F=E'$。

**d)** 对偶轨道连续恰指 $\|f(s^{-1}\cdot)-f\|_\infty\to0$。每个有界右一致连续函数有此性质。反过来，取非负 $\varphi\in\mathcal K(G)$、积分为一，令
$$
f_\varphi(x)=\int \varphi(s)f(s^{-1}x)\,d\alpha(s).
$$
选有界可测代表后，此式处处有定义，改变代表不影响其值，因为 $s\mapsto s^{-1}x$ 保持局部零集。由左 Haar 换元，
$$
\sup_x|f_\varphi(t^{-1}x)-f_\varphi(x)|
\le \|f\|_\infty\|\varphi(t^{-1}\cdot)-\varphi\|_1.
$$
因此 $f_\varphi$ 右一致连续。其与 $f$ 的本性范数距离至多是支集中的 $\|f(s^{-1}\cdot)-f\|_\infty$ 的上确界，这可任意小。Haar 测度全支承，故两个连续有界代表之差的本性范数就是一致范数。取近似序列的一致极限给出 $f$ 的有界右一致连续代表。

---
