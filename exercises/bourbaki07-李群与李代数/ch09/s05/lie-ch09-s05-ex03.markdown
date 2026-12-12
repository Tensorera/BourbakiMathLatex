## 题面

**第 3 题**

设 $f: \tilde{\mathrm{G}} \to \mathrm{G}$ 是 $\mathrm{G}$ 的一个泛覆盖，$\pi$ 是 $f$ 的核（同构于 $\pi_1(\mathrm{G})$）；置 $\mathrm{C} = \mathrm{C}(\mathrm{G})$ 与 $\tilde{\mathrm{C}} = \mathrm{C}(\tilde{\mathrm{G}})$。设 $\sigma$ 是

G 的一个自同构，$\tilde{\sigma}$ 是 $\tilde{G}$ 的一个自同构（由 $\sigma$ 诱导）。用 $G_{\sigma}, C_{\sigma}, \tilde{G}_{\sigma}, \tilde{C}_{\sigma}$ 分别表示 G, C, $\tilde{G}$，$\tilde{C}$ 中被 $\sigma, \sigma, \tilde{\sigma}, \tilde{\sigma}$ 固定的点组成的集合。

**a)** 证明 $(\mathrm{G}_{\sigma})_0$（$\mathrm{G}_{\sigma}$ 的单位元连通分支）是 $f(\tilde{\mathrm{G}}_{\sigma})$。

**b)** 用 s 表示 Z-模 $\pi$ 的由 $\tilde{\sigma}$ 诱导的自同态。证明商群 $\mathrm{G}_{\sigma}/(\mathrm{G}_{\sigma})_{0}$ 同构于 $\operatorname{Coker}(1-s)$ 的一个子群，特别地它是交换的。若 1-s 是满射，则 $G_{\sigma}$ 是连通的。

**c)** 设 $n \in N$ 满足 $s^{n} = \operatorname{Id}_{\pi}$。证明群 $\mathrm{G}_{\sigma}/(\mathrm{G}_{\sigma})_{0}$ 可与商 $\operatorname{Ker}(1 + s + \cdots + s^{n-1})/\operatorname{Im}(1 - s)$ 的一个子群等同；由此推出它被 n 零化。~若 n 与 $\pi$ 的挠子群的阶互素，则 $G_{\sigma}$ 是连通的。

$d$ ) 利用《代数学》（Algèbre）第 X 章第~194 页的习题 23，重新得出 $b$) 与 $c$) 的结果。

**e)** 证明在下列每种情形中 $\mathrm{G}_{\sigma}$ 都是连通的：

**(i)** G 是 $\mathrm{A}_{2n}$ 型（$n \geq 1$）的半单群且 $\sigma$ 不是内的；

**(ii)** G 是 $\mathrm{E}_6$ 型的半单群且 $\sigma$ 不是内的；

**(iii)** G 是 $\mathrm{D}_4$ 型的半单群且 $\sigma$ 是一个三重性（即模 $\operatorname{Int}(\mathbf{G})$ 后的阶为 3）。

$f$ ) 定义一个从 $\mathrm{C}_{\sigma} / (\mathrm{C}_{\sigma}\cap (\mathrm{G}_{\sigma})_{0})$ 到 $((1 - \tilde{\sigma})\tilde{\mathrm{C}}\cap \pi) / (1 - \tilde{\sigma})\pi .$ 的同构。由此推出，若 $1 - s$ 不是满射且 $\pi \subset (1 - \tilde{\sigma})\mathrm{C}$，则 $\mathrm{C}_{\sigma}$ 不包含于 $(\mathrm{G}_{\sigma})_{0}$。对 $\mathrm{G} = \mathbf{SO}(2n,\mathbf{R})$ 且 $\sigma$ 非内时，有 $-I_{2n}\notin (\mathrm{G}_{\sigma})_{0}$，且 $\mathrm{G}_{\sigma}$ 不是连通的。

## 解答

**a)** 普适覆盖写为 $\widetilde G=V\times G_{\mathrm{sc}}$，其中 $V$ 是向量群，$G_{\mathrm{sc}}$ 是单连通紧半单群。自同构保持这两个因子；其不动群分别为线性子空间和由 §3 定理 1 c) 得到的连通群。因此 $\widetilde G_{\widetilde\sigma}$ 连通，像包含于 $(G_\sigma)_0$。像的李代数等于 $L(G)^{L(\sigma)}$，因为覆盖的微分是与两作用相容的同构，故该像是 $(G_\sigma)_0$ 的开子群，从而等于它。

**b)** 对 $x\in G_\sigma$ 和任一提升 $\tilde x$，令
$$
D(\tilde x)=\tilde x\,\tilde\sigma(\tilde x)^{-1}\in\pi .
$$
$\pi$ 中心化，故 $D$ 在所有这类提升上是同态；改变提升使它增乘 $(1-s)\pi$ 中的因子。由此得 $G_\sigma\to\pi/(1-s)\pi$。其核恰是可选择不动提升的元素，即由 a) 等于 $(G_\sigma)_0$。特别地分支群交换，且在 $1-s$ 满射时平凡。

**c)** 仅假定 $s^n=1$ 不能得出所述结论。取 $G=\mathrm{SO}(3)$、$\sigma$ 为绕一轴旋转 $\pi$ 的内自同构。此时 $s=1$，可取 $n=1$，但 $G_\sigma=\mathrm O(2)$（作为 $\mathrm{SO}(3)$ 中保持一条轴线的子群）有两个分支。

若加强为 $\sigma^n=1$，则 $\tilde\sigma^n=1$，相乘得
$$
D(\tilde x)\,\tilde\sigma(D(\tilde x))\cdots
\tilde\sigma^{n-1}(D(\tilde x))
=\tilde x\,\tilde\sigma^n(\tilde x)^{-1}=1 .
$$
因此 b) 的像确落在 $\ker(1+s+\cdots+s^{n-1})/(1-s)\pi$，后者被 $n$ 零化，因为模 $(1-s)\pi$ 后 $s$ 的作用是恒等。若 $\pi$ 有限且其阶与 $n$ 互素，则该分支群平凡。若 $\pi$ 可有自由部分，题列仅与挠子群的阶互素还不够：在 $G=\mathbb U(1)$ 取反演和 $n=2$，$\pi=\mathbb Z$ 无挠，但不动群为 $\{\pm1\}$。若 $s$ 在 $\pi/\pi_{\mathrm{tors}}$ 上为恒等，则范数核包含在挠子群中，此时题列的互素条件也足够。

**d)** 对中心扩张 $1\to\pi\to\widetilde G\to G\to1$ 应用不动点和一阶上同调的正合序列。对由 $\sigma$ 作用的无限循环群，边界映射把 $x$ 送到由 $D(\tilde x)$ 确定的交叉同态类，一阶群为 $\pi/(1-s)\pi$，恰是 b)。若 $\sigma^n=1$，改用 $n$ 阶循环群；一个交叉同态由生成元的像决定，关系要求该像的范数为零，主交叉同态给出 $(1-s)\pi$，遂得 c) 中的修正版。

**e)** 在 (i)、(ii) 中，$\pi$ 是相应单连通中心的子群；该中心是奇数阶循环群，非平凡图作用在其上为反演。因此 $1-s=2$ 可逆。在 (iii) 中，图三重对称循环置换单连通中心中的三个非平凡元素，故不变子群 $\pi$ 要么平凡，要么是全部二阶二维群；后一情形中 $1-s$ 也可逆。三例均由 b) 得连通。

**f)** 中心的原像是中心：若一个提升覆盖的是中心元，与它的交换子是连通的 $\widetilde G$ 到离散核的连续映射，且在单位元处为 $1$。故 b) 的边界限制到 $C_\sigma$ 正好得到
$$
C_\sigma/\bigl(C_\sigma\cap(G_\sigma)_0\bigr)
\simeq ((1-\tilde\sigma)\widetilde C\cap\pi)/(1-\tilde\sigma)\pi.
$$
若 $\pi\subset(1-\tilde\sigma)\widetilde C$ 且 $1-s$ 不满射，右端非平凡。在 $\mathrm{SO}(2n)$（$n\ge2$）的情形，外自同构在中心作用可由一次正交反射提升到 $\mathrm{Spin}(2n)$ 来计算。覆盖核是 $\{1,-1\}$，作用平凡；覆盖 $-I$ 的 Clifford 体积元被送到其相反数。故 $D$ 在 $-I$ 的值为非平凡覆盖核元，因而 $-I\notin(G_\sigma)_0$。在 $n=1$，唯一非平凡自同构是圆周反演，结论也直接成立。

---
