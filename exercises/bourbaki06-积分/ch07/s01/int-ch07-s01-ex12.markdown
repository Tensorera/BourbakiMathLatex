## 题面

令 $\mathbf{K}$ 为非离散局部紧域，$\mathbf{E}$ 为 $\mathbf{K}$ 上的左拓扑向量空间。

**a)** a) 若 E 是 1 维的，则 E 同构于 $\mathbf{K}_s$（仿照 TVS, I, §2, No. 2 的命题 2 的证明，将绝对值替换为函数 mod $_K$）。

**b)** b) 若 E 是 n 维的，则 E 同构于 $K_{s}^{n}$（仿照 TVS, I, §2, No. 3 的定理 2 的证明）。

**c)** c) 假设 E 局部紧。令 F 为 E 的一个有限维 n 的线性子空间。 对每个 $a \in K$，令 $\text{mod}_{\mathbf{E}}(a)$ 为 E 中映射 $x \mapsto ax$ 的模。由于根据 b)，F 在 E 中是闭的，可以构造 $\text{mod}_{\mathbf{E}/\mathbf{F}}(a)$。证明 $\text{mod}_{\mathbf{E}}(a) = \text{mod}_{\mathbf{K}}(a)^n \text{mod}_{\mathbf{E}/\mathbf{F}}(a)$。证明，若 $\text{mod}_{\mathbf{K}}(a) < 1$ 且 $F \neq E$，则 $\text{mod}_{\mathbf{E}/\mathbf{F}}(a) < 1$。（有 $a^n \to 0$，当 $n \to +\infty$ 时；由此仿照 No. 10 的命题 12 的论证，推出 $\text{mod}_{\mathbf{E}/\mathbf{F}}(a^n) \to 0$。）由此推出 $n \leqslant \log \text{mod}_{\mathbf{E}}(1/a)/\log \text{mod}_{\mathbf{K}}(1/a)$，从而 E 是有限维的。

（我们将在 CA, VI 中看到，局部紧域的拓扑可以由一个绝对值定义。于是 c) 的最终结果将成为 TVS, I, §2, No. 4 的定理 3 的特例。）

## 解答

**(a)、(b)** 这里须取 Hausdorff 拓扑向量空间。若允许非分离拓扑，$K$ 上的不分离拓扑本身给出一维反例。以下同时证明有限维坐标同构与有限维子空间闭的结论。

令 $u:K^n\to E$ 为由线性无关组给出的坐标单射，其连续。记 $m(x)=\operatorname{mod}_K(x)$，由本节命题 12、13，$m$ 连续，集合 $m(x)\le c$ 给出紧零邻域基。取 $a\in K^*$，使 $q=m(a)<1$，则 $a^j\to0$。给定 $\varepsilon>0$，令 $S$ 为坐标最大模介于 $q\varepsilon$ 与 $\varepsilon$ 的闭壳，它紧且不含原点。因 $u$ 单射，选 $E$ 的零邻域 $W$ 与紧集 $u(S)$ 不交。$\{a^j:j\ge0\}\cup\{0\}$ 紧，故可取零邻域 $U$，使所有 $a^j U\subset W$。

若 $u(x)\in U$ 而 $\max_i m(x_i)\ge\varepsilon$，取 $j\ge0$ 使缩放向量 $a^jx$ 的最大坐标模落在 $[q\varepsilon,\varepsilon]$。则其像 $a^j u(x)$ 同时在 $W$ 与 $u(S)$，矛盾。因此 $u^{-1}$ 在其像上连续。该像作为局部紧子群在 Hausdorff 加法群 $E$ 中闭：其一个紧零邻域在环境中闭，故子群在自身闭包内含一个相对开零邻域，从而开闭。于是得到一维、有限维同构以及有限维子空间闭。

**(c)** 对 $a\ne0$，乘法 $x\mapsto ax$ 是保持 $F$ 的连续加法自同构。用本章 §2 第 7 小节的正规子群与商群的自同构模公式，及 $F\simeq K^n$ 中的乘积 Haar 测度，得
\[
\operatorname{mod}_E(a)=\operatorname{mod}_K(a)^n\operatorname{mod}_{E/F}(a).
\]
$a=0$ 时并无自同构，若将非零向量群上的零映射的模约定为零，可按此约定另行取值。

若 $m(a)<1$ 且 $F\ne E$，则 $a^j\to0$。商向量空间 $E/F$ 非离散：若离散，任给非零向量的连续标量映射 $K\to E/F$ 将使 $\{0\}\subset K$ 开。故其 Haar 测度 $\lambda$ 的零点质量为零。取有正测度的紧集 $C\subset E/F$。乘法连续和 $C$ 紧使 $a^jC$ 最终包含在任何给定的零邻域中；由外正则性 $\lambda(a^jC)\to0$。于是 $\operatorname{mod}_{E/F}(a)^j\to0$，所得模严格小于 $1$。

固定一个这样的非零 $a$。若 $F\ne E$，有 $\operatorname{mod}_{E/F}(1/a)>1$；若 $F=E$，平凡商上的自同构模为 $1$。两种情况下乘积公式均给
\[
n\log\operatorname{mod}_K(1/a)\le\log\operatorname{mod}_E(1/a).
\]
分母严格正，故所有有限维子空间的维数都被同一有限常数所界。无限维空间可取任意长线性无关组，矛盾，因此 $E$ 有限维。

---
