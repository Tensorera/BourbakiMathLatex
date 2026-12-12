## 题面

**第 3 题** ¶

在下列习题中，字母 G 表示一个群。

设 $(\mathrm{H}_{\alpha})$ 是群 H 上的实滤过，$v_{\mathrm{H}}$ 是相应的阶函数。假设 G 在 H 上左作用，并且对所有 $g \in G$，映射 $h \mapsto g(h)$ 都是滤过群 H 的自同构。

**(a)** 若 $\alpha \in \mathbf{R}$，用 $G_{\alpha}$ 表示满足下列条件的 $g \in G$ 的集合：

$$
v _ {\mathrm{H}} (h ^ {- 1} g (h)) \geqslant v _ {\mathrm{H}} (h) + \alpha \quad \text { for   all } h \in \mathrm{H}.
$$

证明 $(\mathbf{G}_{\alpha})$ 是 $\mathbf{G}$ 上的实滤过，并且 $\mathbf{G}_{\alpha} = \mathbf{G}$ 当 $\alpha \leqslant 0$ 时。令 $v$ 表示相应的阶函数。

**(b)** 假设滤过 $(\mathrm{H}_{\alpha})$ 是中心滤过，且 $\mathrm{G}_0^+ = \mathrm{G}$。证明 $(\mathrm{G}_{\alpha})$ 是 G 上的中心滤过。若 $\xi \in \mathrm{gr}_{\alpha}(\mathrm{G})$、$\eta \in \mathrm{gr}_{\beta}(\mathrm{H})$，令 $g$（相应地，$h$）为 $\xi$（相应地，$\eta$）在 $\mathrm{G}_{\alpha}$（相应地，$\mathrm{H}_{\beta}$）中的代表元；证明 $h^{-1}g(h)$ 在 $\mathrm{gr}_{\alpha + \beta}(\mathrm{H})$ 中的像与 $g$、$h$ 的选择无关；若将其记为 $\mathrm{D}_{\xi}(\eta)$，证明 $\mathrm{D}_{\xi}$ 可延拓为 $\mathrm{gr}(\mathrm{H})$ 的次数为 $\alpha$ 的一个导子，并且 $\xi \mapsto \mathrm{D}_{\xi}$ 是从李代数 $\mathrm{gr}(\mathrm{G})$ 到 $\mathrm{gr}(\mathrm{H})$ 的导子李代数的一个同态。若 $v_{\mathrm{H}}(\mathrm{H}) \cap \mathbf{R}$ 包含于 $\Gamma$（$\mathbf{R}$ 的离散子群），则 $v(\mathrm{G}) \cap \mathbf{R}$ 也包含于该子群，并且对所有 $\alpha \in \mathbf{R}$，上面定义的映射 $\xi \mapsto \mathrm{D}_{\xi}$ 都是单射。

## 解答

记 $\delta_g(h)=h^{-1}g(h)$。用 $w=v_H$，自同构作用保持 $w$。

**(a)** 模型阶满足 $w(ab)\ge\min(w(a),w(b))$。恒等式
$$
\delta_{gk}(h)=\delta_g(h)\,g(\delta_k(h)),\qquad
\delta_{g^{-1}}(h)=\delta_g(g^{-1}(h))^{-1}
$$
表明每个 $G_\alpha$ 为子群。所需条件是对所有 $h$ 的闭阈值不等式，故 $G_\alpha=\bigcap_{\alpha'<\alpha}G_{\alpha'}$。又 $w(g(h))=w(h)$，所以所有 $g$ 都满足 $\alpha\le0$ 的不等式。

**(b)** 由 $G_0^+=G$，各 $g$ 对 $H$ 的每个分次项诱导恒等映射。设 $g\in G_\alpha,k\in G_\gamma$（取 $\alpha,\gamma>0$ 即足够，因每个元已有正下界），$h\in H_\beta$，其中 $\beta>0$。令 $a=\delta_g(h)$、$b=\delta_k(h)$，则
$$
gk(h)=h\,a b\,\delta_g(b),\qquad kg(h)=h\,b a\,\delta_k(a).
$$
$a,b$ 的交换子阶至少为 $2\beta+\alpha+\gamma>\beta+\alpha+\gamma$。另外 $\delta_g(b),\delta_k(a)$ 都在 $H_{\beta+\alpha+\gamma}$。故 $(kg(h))^{-1}gk(h)$ 在该滤子中，其在相应分次项的类为 $[\delta_g(b)]-[\delta_k(a)]$。作用 $(kg)^{-1}$ 后得到 $\delta_{(g,k)}(h)$（取 $(g,k)=g^{-1}k^{-1}gk$），作用在这个分次项上为恒等。由此先得 $G$ 的中心估计，再得下面的导子交换子公式。若某个 $h$ 的阶是 $+\infty$，可令 $\beta$ 遍历任意大的实数，条件也成立。

以 $g$ 为代表定义的 $\eta\mapsto[\delta_g(h)]$ 与代表无关。更换 $g$ 为 $gk'$ 且 $k'\in G_\alpha^+$ 时，用 (a) 的乘积式，新增项的阶严格大于 $\alpha+\beta$。更换 $h$ 为 $hu$ 且 $u\in H_\beta^+$ 时，用
$$
\delta_g(hu)=u^{-1}\delta_g(h)u\,\delta_g(u)
$$
及中心估计，也只有更高阶的改变。相同等式对 $u\in H_\beta$ 表明 $D_\xi$ 加法性，因为正阶元素的共轭不改变分次类；(a) 的第一个等式表明对 $\xi$ 的加法性。

对 $h\in H_\beta$、$h'\in H_{\beta'}$，写 $g(h)=ha$、$g(h')=h'b$。在 $H_{\alpha+\beta+\beta'}$ 的分次层比较 $(ha,h'b)$ 与 $(h,h')$。用群交换子的乘积恒等式展开，含 $a,b$ 两者的项阶至少为 $2\alpha+\beta+\beta'$，而涉及更高的共轭修正亦严格超过所比较次数；余下恰为 $(a,h')$、$(h,b)$ 的类。这证明
$$
D_\xi[\eta,\eta']=[D_\xi\eta,\eta']+[\eta,D_\xi\eta'].
$$
前面对 $(g,k)$ 的计算则给出 $D_{[\xi,\zeta]}=D_\xi D_\zeta-D_\zeta D_\xi$。非正次数的分次项为零，所以这涵盖全部分次。

若 $w$ 的有限值在离散子群 $\Gamma$ 中，则 $g$ 的有限阶是各有限差 $w(\delta_g(h))-w(h)$ 的下确界；这些差在 $\Gamma$ 中且有下界，故有限下确界在其中并取到。这里对 $w(h)=+\infty$ 自动满足任何有限阈值。若 $\xi$ 是非零的次数 $\alpha$ 类，代表 $g$ 的阶恰为 $\alpha$，取达到此下确界的 $h$，则 $\delta_g(h)$ 的类在次数 $w(h)+\alpha$ 非零，从而 $D_\xi\ne0$。若 $\Gamma=\{0\}$，中心滤过的正阶条件直接使相关分次均为零。故所述单射成立。

---
