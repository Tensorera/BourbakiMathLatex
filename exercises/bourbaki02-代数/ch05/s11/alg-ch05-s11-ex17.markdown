## 题面

\* 设 $\mathbf{P}_n$ 为首一多项式 $\mathbf{X}^n + a_1\mathbf{X}^{n-1} + \cdots + a_n$ （ $\mathbf{Z}[\mathbf{X}]$ 中的）所成的集合，这些多项式在 $\mathbf{C}$ 中的所有根都具有绝对值 $\leqslant 1$ .

a) 证明集合 $P_{n}$ 是有限的。由此推出，对于每个多项式 $F \in P_{n}$ ，如果 $F_{h}$ 表示以F的根的h次幂为根的多项式，则存在两个不同的整数h、k，使得 $F_{h} = F_{k}$ .

b) 由 a) 推出，多项式 $F \in P_{n}$ 的所有根要么为零，要么是单位根（“克罗内克定理”）。\*

## 解答

**a)** 设根为 $\alpha_1,\ldots,\alpha_n$，按重数列出。由初等对称式，$|a_j|\le\binom nj$。每个 $a_j$ 是整数，故只有有限多种可能。对正整数 $h$，$F_h=\prod_i(X-\alpha_i^h)$ 的系数是原根的对称整系数多项式的值，因而是整数，且各根绝对值仍至多为 $1$。所以必有 $1\le h<k$ 使 $F_h=F_k$。

**b)** 此等式给出一个置换 $\pi$，满足 $\alpha_i^h=\alpha_{\pi(i)}^k$。沿包含 $i$ 的长度为 $t$ 的轮换反复代入，得 $\alpha_i^{h^t}=\alpha_i^{k^t}$。若 $\alpha_i\ne0$，则 $\alpha_i^{k^t-h^t}=1$。

---
