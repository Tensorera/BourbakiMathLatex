## 题面

**第 2 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $\mu$ 为 $Z(\lambda)$（分别地，$E(\lambda)$）的一个权。证明存在权序列 $\mu_0, \ldots, \mu_n$，属于 $Z(\lambda)$（分别地，$E(\lambda)$），使得 $\mu_0 = \lambda, \mu_n = \mu$，且 $\mu_{i-1} - \mu_i \in B$ 对 $1 \leq i \leq n$ 成立。

## 解答

$Z(\lambda)$ 和 $E(\lambda)$ 都由最高权向量经负单根向量的字生成。取权为 $\mu$ 的非零向量并按权分解，在展开中必有同权的一个非零字 $X_{-\alpha_n}\cdots X_{-\alpha_1}v_\lambda$。该字每一个从右边开始的中间结果都非零，权依次为 $\mu_i=\lambda-\alpha_1-\cdots-\alpha_i$。

---
