## 题面

**a)** 设 E 是一个完全格序空间。若 $u \neq 0$ 是 E 的任意一个元素，试证由这样的 $x \in E$ 所成的集：存在一个整数 $n$ 使得 $|x| \leqslant n|u|$ ；该集是 E 的一个线性子空间 $C_u$ ，它是 E 的一个完全格序的且余格子的子空间（习题 3）。对每个 $x \in C_u$ ，用 $\|x\|$ 表示标量 $\lambda > 0$ （满足 $|x| \leqslant \lambda |u|$ ）的下确界；试证 $\|x\|$ 是 $C_u$ 上的一个范数（利用 E 是阿基米德的这一事实（习题 5）），赋以此范数的 $C_u$ 是完备的，且 $\|x\| = \sup(\|x^+\|, \|x^-\|)$ 。

**b)** 设 $\mathcal{I}$ 是 $u$ 在空间 $\mathrm{C}_u$ 的诸带中的分量所成的集；试证 $\mathcal{I}$ 是由元素 $c$ （属于 $\mathrm{C}_u$ ，满足 $0 \leqslant c \leqslant u$ 且 $\inf(c, u - c) = 0$ ）组成的集（利用 Riesz 定理）。试证 $\mathcal{I}$ 在赋范空间 $\mathrm{C}_u$ 中是闭的，且对于由 $\mathrm{C}_u$ 的序关系诱导的序关系，$\mathcal{I}$ 是一个完备布尔代数（S, III, §1, 习题 11 与 17；只需证明若 $(c_\iota)$ 是 $\mathcal{I}$ 的元素的一个族，则 $\sup_{\iota} c_\iota$ 属于 $\mathcal{I}$ ）。

**c)** 设 $x$ 是 $\mathbf{C}_u$ 的任意一个元素；对每个 $\lambda \in \mathbf{R}$ ，设 $c(\lambda)$ 是 $u$ 在 $\mathbf{C}_u$ 的由 $(\lambda u - x)^+$ 生成的带中的分量。试证若 $\lambda \leqslant \mu$ ，则 $c(\lambda) \leqslant c(\mu)$ ；$c(\lambda) = 0$ 对 $\lambda < -\|x\|$ ，而 $c(\lambda) = u$ 对 $\lambda > \|x\|$ 。试证若 $c \in \mathcal{I}$ 满足 $c \leqslant c(\lambda)$ ，则 $x$ 在由 $c$ 生成的带中的分量 $\leqslant \lambda c$ （注意由 $c(\lambda)$ 生成的带与由 $(\lambda u - x)^+$ 生成的带是相同的，且 $\lambda u - x$ 在此带中的分量等于 $(\lambda u - x)^+$ 在此带中的分量；由此推出 $x$ 在这同一个带中的分量 $\leqslant \lambda c(\lambda)$ ）。类似地，试证若 $c \in \mathcal{I}$ 满足 $c \leqslant u - c(\lambda)$ ，则 $x$ 在由 $c$ 生成的带中的分量 $\geqslant \lambda c$ 。

**d)** 已知（GT, II, §4, 习题 12）存在一个序结构同构 $c \mapsto \theta_c$ ，它把布尔代数 $\mathcal{I}$ 映到由一个紧全不连通空间 S 中既开又闭的集合的特征函数所组成的布尔代数上。试证关系 $\sum_{i} \lambda_i c_i = 0$ 蕴涵函数 $\sum_{i} \lambda_i \theta_{c_i}$ 在 S 上为 0（利用分解引理）；由这一注记与 c) 推出，映射 $c \mapsto \theta_{c}$ 可以延拓为一个同构 $x \mapsto \theta_{x}$ ，它把赋范空间 $C_{u}$ 映到 S 上连续实值函数所成的赋范空间 $\mathcal{C}(\mathrm{S};\mathbf{R})$ 上，使得 $(\theta_{x})^{+} = \theta_{x^{+}}$ 。（借助 c)，试证对每个 $x \in C_{u}$ 与每个 $\varepsilon > 0$ ，存在实数的一个递增序列 $(\lambda_{i})_{0 \leqslant i \leqslant n}$ ，使得 $\lambda_{i} - \lambda_{i-1} \leqslant \varepsilon$

且 $0 \leqslant x - \sum_{i=1}^{n} \lambda_{i-1} (c(\lambda_{i-1}) - c(\lambda_i)) \leqslant \varepsilon u$ 。

**e)** 为使 S 有限，必须且只须 $C_{u}$ 是有限维的；由此（借助习题 12）推出每个有限维完全格序空间都同构于一个乘积空间 $R^{n}$ （参见 §2, 习题 7）。

**f)** 试证 S 是一个极不连通空间 (GT, I, §11, 习题 21)（利用 $\mathcal{I}$ 是完备布尔代数这一事实）。极不连通紧空间称为 Stone 空间。试证若 X 是一个 Stone 空间，则对 X 上每个下半连续数值函数 $f$ ，上半连续正则化 $g$ （由 $f$ 经正则化而得，GT, IV, §6, No. 2）是连续的（对每个 $a < g(x)$ ，试证 $x$ 不可能属于这样的 $y$ 所成的（开）集的闭包：$g(y) < a$ ；办法是注意 $f(z) \leqslant a$ 在此集闭包的一点 $z$ 处成立）。由此推出 $\mathcal{C}(\mathrm{X};\mathbf{R})$ 这时是一个完全格序空间。试证当 Stone 空间 X 无穷时，一个上有界的集在 $\mathcal{C}(\mathrm{X};\mathbf{R})$ 中的上确界未必等于它的上包络（考虑 X 中一个非闭的开集）；不过这两个函数在一个贫集的余集上相等（考虑使它们的差 $\geqslant 1/n$ 的点所成的集）。

**g)** 设 X 是一个 Stone 空间；试证若 f 是一个有界实值函数，定义在 X 的一个无处稠密子集 M 的余集上且在 X - M 上连续，则 $f$ 可以连续地延拓到整个 X（利用 $\mathcal{C}(X; \mathbf{R})$ 是完全格序的这一事实）。由此推出，若记 $\mathcal{Q}(X; \overline{\mathbf{R}})$ 为 X 上（有限与否皆可的）连续数值函数 $f$ 中满足 $f(+\infty)$ 与 $f(-\infty)$ 在 X 中无处稠密者所成的集，则它是一个完全格序向量空间。

**h)** 试证 E 中由 u 生成的带 $B_{u}$ （作为序空间）同构于 $\mathcal{Q}(\mathrm{X};\overline{\mathbf{R}})$ 的一个孤立子空间（习题 4）（把元素 $f \geqslant 0$ ——它属于 $\mathcal{Q}(\mathrm{X};\overline{\mathbf{R}})$ ——看作诸元素 $\inf(f,n)$ 的上确界）。

## 解答

---
