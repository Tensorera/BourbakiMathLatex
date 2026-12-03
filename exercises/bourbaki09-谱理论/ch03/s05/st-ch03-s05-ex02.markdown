## 题面

在下面的习题中，当 E 是巴拿赫空间时，我们用 $\mathcal{C}alk(E)$ 表示卡尔金代数 $\mathcal{L}(E)/\mathcal{L}^{c}(E)$ 。用 $\pi$ 表示从 $\mathcal{L}(E)$ 到 $\mathcal{C}alk(E)$ 上的典范投影 。

若 E 是复希尔伯特空间，我们给 $\mathcal{C}alk(\mathrm{E})$ 赋以由 $\mathcal{L}(\mathrm{E})$ 的对合经取商而诱导的对合。

设 E 是无穷维巴拿赫空间，且 $u \in \mathcal{L}(\mathrm{E})$ 。我们用 $\mathrm{S}(u)$ 表示如下的复数 $\lambda$ 所成的集：存在实数 $\delta > 0$ 和 E 的一个有限余维数子空间 F，使得 $\| u(x) - \lambda x \| \geqslant \delta \| x \|$ 对所有 $x \in \mathrm{F}$ 成立。

**a)** 集合 $S(u)$ 在 C 中是开的，且包含 u 的谱在 C 中的补集。

**b)** 若 $\lambda \in \mathrm{S}(u)$ ，则自同态 $u - \lambda 1_{\mathrm{E}}$ 具有闭的像和有限维的核。

**c)** 补集 $\mathrm{F}(u) = \mathbf{C} - \mathrm{S}(u)$ 非空。（证明 $\mathrm{Sp}_{\mathrm{e}}(u)$ 中一个模最大的元素属于 $\mathrm{F}(u)$ 。）

## 解答

写 $A_\lambda=u-\lambda I$。

**(a)** 若在 $F$ 上有下界 $\delta$，则当 $|\mu-\lambda|<\delta$ 时，在同一个 $F$ 上 $A_\mu$ 的下界至少为 $\delta-|\mu-\lambda|>0$。若 $\lambda$ 在预解集，则 $A_\lambda$ 在整个空间的下界为 $\|A_\lambda^{-1}\|^{-1}$。

**(b)** 可把 $F$ 换为其闭包，因为估计保留且余维不增。$A_\lambda|_F$ 单射有下界，故像闭；加上一个有限维补空间的像仍闭。又 $\ker A_\lambda$ 注入到 $E/F$，故有限维。

**(c)** Calkin 代数是非零复含幺 Banach 代数，所以 $\operatorname{Sp}(\pi(u))=\operatorname{Sp}_{\rm e}(u)$ 非空紧。取其中模最大的一点 $\lambda_0$。它可由谱外点逼近（若 $\lambda_0\ne0$ 则沿径向向外，若 $\lambda_0=0$ 则任取非零小点）。若 $\lambda_0\in S(u)$，由 (b)，$A_{\lambda_0}$ 有闭像和有限维核，即属于前节的 $\mathcal{QM}$。前节命题 12 的推论表明在该类中扩展指标局部常值；这里无限维余核给出无穷指标，而 Fredholm 情形指标有限。因此这样的邻域若含 Fredholm 算子，其中心本身也须 Fredholm。上述谱外点正使 $A_\lambda$ 为 Fredholm，故 $A_{\lambda_0}$ 亦为 Fredholm，与 $\lambda_0$ 属于本质谱矛盾。

---
