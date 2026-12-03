## 题面

设 E 和 F 是巴拿赫空间，u 是 $\mathcal{Q}\mathcal{M}(\mathrm{E};\mathrm{F})$（相应地，$\mathcal{Q}\mathcal{E}(\mathrm{E};\mathrm{F})$）的一个元素。设 h 是 $\mathcal{L}(\mathrm{E};\mathrm{F})$ 的一个元素。假设存在正实数 a 和 b，使得 $a + b((u))^{-1} < 1$，从而

$$
\| h (x) \| \leqslant a \| u (x) \| + b \| x \|\tag{2}
$$

对所有 $x \in E$ 成立。

证明 $u + h \in \mathcal{Q}\mathcal{M}(\mathrm{E};\mathrm{F})$（相应地，$u + h \in \mathcal{Q}\mathcal{E}(\mathrm{E};\mathrm{F})$）且

$$
\begin{array}{c} \dim \operatorname{Ker} (u + h) \leqslant \dim \operatorname{Ker} (u), \\ \dim \operatorname{Coker} (u + h) \leqslant \dim \operatorname{Coker} (u), \\ \operatorname{ind} (u + h) = \operatorname{ind} (u). \end{array}
$$

（化归到 $a$ 和 $b$ 都 $>0$ 的情形，并设 $c > 0$ 满足 $a + b/c < 1$ ；考虑 E 上由下式定义的范数 $p$

$$
p (x) = a \| u (x) \| + b \| x \| \quad \text {   for   } x \in \mathrm{E},
$$

并设 $E_{1}$ 是赋有范数 p 的巴拿赫空间 E；我们有 $\mathcal{Q}\mathcal{M}(E_{1};F)=\mathcal{Q}\mathcal{M}(E;F)$，$\mathcal{Q}\mathcal{E}(E_{1};F)=\mathcal{Q}\mathcal{E}(E;F)$ 且 $\mathcal{L}(E_{1};F)=\mathcal{L}(E;F)$ 。然后应用 III, p. 62 的引理 2。）

## 解答

取 $0<c<((u))$ 使得 $a+b/c<1$。这一选择在 $((u))=+\infty$ 时也可做到。题中 $p(x)=a\|ux\|+b\|x\|$ 与原范数等价，因为 $b>0$ 且 $u$ 有界，故不变更闭像、核、余核或相应的拓扑向量空间性质。

对于每个 $z$ 属于 $u$ 的像，由 $c<((u))$ 可选原像 $x$ 使 $c\|x\|\le\|z\|$，因而 $p(x)\le(a+b/c)\|z\|$。所以以 $p$ 为源范数时，$u$ 的余范数至少为 $(a+b/c)^{-1}>1$。与此同时，(2) 给出 $\|h\|_{\mathcal L(E_1,F)}\le1$。对 $E_1,F$ 应用本节命题 12（若 $u\in\mathcal{QM}$）或命题 13（若 $u\in\mathcal{QE}$），即得类的保留、两个维数上界以及指标相等。再使用范数等价性，所得正是原空间上的结论。

---
