## 题面

设 $\mathrm{T}, \mathrm{X}, \mathrm{Y}$ 是三个在无穷远处可数的局部紧空间，$\Lambda : t \mapsto \lambda_t$ 是 $\mathrm{T}$ 到 $\mathrm{X}$ 中的一个扩散，$\mathrm{H}: x \mapsto \eta_x$ 是 $\mathrm{X}$ 到 $\mathrm{Y}$ 中的一个扩散；称 $\Lambda$ 与 $\mathrm{H}$ 是可复合的，如果函数 $\Lambda(\mathrm{Hg})$ 在 $\mathrm{T}$ 上局部有界（对每个 $g \in \mathcal{K}_+(\mathrm{Y})$ ）。证明：若 $\Lambda$ 与 $\mathrm{H}$ 可复合，则 $\lambda_t$ 属于 $\mathrm{H}$ 的定义域（对所有 $t \in \mathrm{T}$ ），且映射 $t \mapsto \lambda_t\mathrm{H}$ 是 $\mathrm{T}$ 到 $\mathrm{Y}$ 中的一个扩散。把公式 (15)（命题 13）推广到这一情形。

## 解答

记 \(\mathrm Hf(x)=\eta_x^\bullet(f)\)。因 \(X,Y\) 都是在无穷远处可数的，命题 12 的推论表明，两个扩散将普遍可测非负函数送成普遍可测非负函数，且对其定义域中的测度均有迭代积分等式。

对每个 \(t\) 和 \(g\in\mathcal K_+(Y)\)，
\[
 \lambda_t^\bullet(\mathrm Hg)=\Lambda(\mathrm Hg)(t)<\infty
\]
由可复合性得到；\(\mathrm Hg\) 又普遍可测。因此 \(\mathrm H\) 对 \(\lambda_t\) 标量本质可积，由命题 11，\(\lambda_t\) 属于其定义域。置 \(\gamma_t=\lambda_t\mathrm H\)，则对每个普遍可测的 \(f\ge0\) 已有
\[
 \gamma_t^\bullet(f)=\lambda_t^\bullet(\mathrm Hf)=\Lambda(\mathrm Hf)(t).
\]
所以左侧作为 \(t\) 的函数普遍可测，而对 \(f=g\in\mathcal K_+(Y)\) 又局部有界。

给定 \(T\) 上的紧支撑正测度 \(\mu\)，它属于 \(\Lambda\) 的定义域，且对任意 \(g\in\mathcal K_+(Y)\)，
\[
 (\mu\Lambda)^\bullet(\mathrm Hg)
 =\mu^\bullet(\Lambda(\mathrm Hg))
 =\int\gamma_t(g)\,d\mu(t)<\infty.
\]
故 \(\mu\Lambda\) 属于 \(\mathrm H\) 的定义域，上式还给出 \(\int\gamma_t\,d\mu(t)=(\mu\Lambda)\mathrm H\)。对非负下半连续 \(f\) 用两核的公式 (13)，有
\[
 ((\mu\Lambda)\mathrm H)^\bullet(f)
 =(\mu\Lambda)^\bullet(\mathrm Hf)
 =\mu^\bullet(\Lambda(\mathrm Hf))
 =\mu^\bullet(\gamma_\bullet^\bullet(f)).
\]
这对每个紧支撑 \(\mu\) 成立，故由命题 8，\(t\mapsto\gamma_t\) 是扩散 \(\Lambda\mathrm H\)。

同一论证对任意属于 \(\Lambda\) 定义域且使 \(\mu\Lambda\) 属于 \(\mathrm H\) 定义域的正测度 \(\mu\) 适用，此时对 \(g\) 的有限性来自后一条件。得到 \(\mu\) 亦在 \(\Lambda\mathrm H\) 的定义域中，\(\mu(\Lambda\mathrm H)=(\mu\Lambda)\mathrm H\)、\((\Lambda\mathrm H)f=\Lambda(\mathrm Hf)\)，以及上面三个本质积分相等的式子，正是 (15) 的推广。

---
