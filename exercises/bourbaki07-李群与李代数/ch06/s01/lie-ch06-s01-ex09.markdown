## 题面

**第 9 题**

下文考虑的所有根系都相对于实向量空间。我们用 $(x|y)$ 表示在 Weyl 群下不变的标量积（参见第 3 号）。

令 $\mathbb{R}$ 为根系，$\mathbb{C}$ 为一个室。置 $\mathrm{B}(\mathbb{C}) = \{\alpha_1, \ldots, \alpha_l\}$，

$$
\mathrm{R} _ {+} (\mathrm{C}) = \left\{\alpha_ {1}, \dots , \alpha_ {l}, \alpha_ {l + 1}, \dots , \alpha_ {s} \right\}
$$

（其中 $\alpha_{i}$ 两两不同），并令 $\alpha = \alpha_{1} + \dots +\alpha_{s}$。

**a)** 对 $i = 1, 2, \ldots, s$ ，置 $\varepsilon_{i} = \pm 1$。令 $\alpha^{*} = \varepsilon_{1}\alpha_{1} + \cdots + \varepsilon_{s}\alpha_{s}$。若 $(\alpha^{*}|\alpha_{i}) > 0$ 对 $i = 1, \ldots, l$ 成立，则 $\alpha^{*} = \alpha$ 且对所有 i 都有 $\varepsilon_{i} = 1$。（令 $\gamma$（分别为 $\delta$）为 $\alpha_{i}$ 之和，其中 $\varepsilon_{i} = 1$（分别为 -1）。则 $(\gamma|\alpha_{i}) - (\delta|\alpha_{i}) > 0$，$(\gamma|\alpha_{i}) + (\delta|\alpha_{i}) = (\alpha_{i}|\alpha_{i})$，所以

$2(\gamma|\alpha_{i})>(\alpha_{i}|\alpha_{i});$ 由于 $2(\gamma|\alpha_{i}) / (\alpha_{i}|\alpha_{i})\in \mathbf{Z},(\gamma |\alpha_{i})\geqslant (\alpha_{i}|\alpha_{i}) = (\alpha |\alpha_{i}),$ 因而 $\gamma -\alpha \in \overline{\mathrm{C}}. \gamma \geqslant \alpha ,$ $\gamma = \alpha$ 且 $\delta = 0.)$

**b)** 对 $i = 1,2,\ldots,s$，令 $\varepsilon_{i} = \pm 1$。$\varepsilon_{i}\alpha_{i}$（$>0$）所成的集合是相对于某个室的正根集合，当且仅当 $\alpha^{*} = \sum_{i}\varepsilon_{i}\alpha_{i}$ 属于某个室。（为证明充分性，令 $\mu_{i} = \pm 1$ 满足 $(\alpha^{*}|\mu_{i}\alpha_{i}) > 0$。存在 $w\in W(R)$，将 $\mu_{i}\alpha_{i}$ 的集合变为 $\alpha_{i}$ 的集合，从而将 $\alpha^{*}$ 变为 $\alpha^{**} = \sum_{i}\varepsilon_{i}\mu_{i}\alpha_{\sigma(i)}$，其中 $\sigma \in \mathfrak{S}_s$。应用 $a$，证明 $\alpha^{**} = \alpha$，所以 $\mu_{i}\varepsilon_{i} = 1$。)

## 解答

题面须加约化性。反例是秩一非约化根系 \(\{\pm a,\pm2a\}\)：取签名使 \(\alpha^*=-a+2a=a\)，它在正室，而符号选择并非全正，也未给任何室的全部正根。以下设 \(R\) 约化。

a) 简单反射 \(s_i\) 置换除 \(\alpha_i\) 外的正根并把该根变号，故 \(s_i\alpha=\alpha-2\alpha_i\) 及 \((\alpha|\alpha_i)=\|\alpha_i\|^2\)。按提示写 \(\alpha=\gamma+\delta,\ \alpha^*=\gamma-\delta\)。由严格正性得 \(2(\gamma|\alpha_i)>\|\alpha_i\|^2\)。因 \(2(\gamma|\alpha_i)/\|\alpha_i\|^2\) 为整数，故 \((\gamma|\alpha_i)\ge\|\alpha_i\|^2\) 及 \((\delta|\alpha_i)\le0\)。另一方面 \(\delta=\sum d_i\alpha_i\) 的系数非负，所以 \(\|\delta\|^2=\sum d_i(\delta|\alpha_i)\le0\)。于是 \(\delta=0\)，且非空正根和不可能为零，因此所有符号均正。

b) 若这些有符号根是一个正系统，则其和在对应室内，由 a) 开头的简单配对恒等式可见。反之，若 \(\alpha^*\) 在某室，选 \(w\) 把该室移至 \(C\)，则 \(w\) 把每对 \(\{\pm\alpha_i\}\) 置换到另一对。于是 \(w\alpha^*\) 是原正根以每对任选符号的和，且在 \(C\) 中。由 a) 这些符号全正，故原集合就是所求室的正根。

---
