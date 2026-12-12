## 题面

**第 21 题**

下文考虑的所有根系都相对于实向量空间。我们用 $(x|y)$ 表示在 Weyl 群下不变的标量积（参见第 3 号）。

令 R 为根系，B 为 R 的一个基。令 $\alpha, \beta \in \mathrm{B}$ 和 $w \in \mathrm{W}(\mathrm{R})$ 满足 $\beta = w(\alpha)$。证明存在一个由 R 的元素组成的序列 $\alpha_1, \ldots, \alpha_n$，以及一个序列 $w_1, \ldots, w_{n-1}$，其元素均属于 $\mathrm{W}(\mathrm{R})$，使得

**(i)** $\alpha_{1} = \alpha, \quad \alpha_{n} = \beta.$

**(ii)** $w = w_{n - 1}\dots w_1$

**(iii)** $w_{i}(\alpha_{i}) = \alpha_{i + 1}$ 对 $1\leqslant i\leqslant n - 1$ 成立

**(iv)** 对所有 $i \in [1, n - 1]$，存在 $\beta_i \in \mathbf{B}$，使得 $w_i$ 属于 $\mathrm{W}(\mathbb{R})$ 中由反射 $s_{\alpha_i}$ 和 $s_{\beta_i}$ 生成的子群。

## 解答

按题面允许中间的 \(\alpha_i\) 为任意根。将 \(w\) 写成简单反射的乘积 \(w=s_{\beta_{n-1}}\cdots s_{\beta_1}\)，其中 \(\beta_i\in B\)。置 \(w_i=s_{\beta_i}\)，从 \(\alpha_1=\alpha\) 递推 \(\alpha_{i+1}=w_i\alpha_i\)。根集在反射下稳定，故这是根序列，末项为 \(w\alpha=\beta\)。另一方面每个 \(w_i\) 本身就是 \(\langle s_{\alpha_i},s_{\beta_i}\rangle\) 的生成元之一，满足 (iv)。若 \(w=1\)，取只有 \(\alpha=\beta\) 的单项序列。

---
