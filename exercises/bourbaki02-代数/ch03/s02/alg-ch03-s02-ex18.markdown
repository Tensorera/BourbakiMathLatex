## 题面

设 K 是一个交换域，K[X] 是 K 上单不定元的多项式环。证明环 K[X] 的每个自同构 s 保持 K 不变（习题 14(c)），并在 K 上诱导出该域的一个自同构；进一步证明必然有 $s(\mathbf{X}) = a\mathbf{X} + b$ ，其中 $a \neq 0$ （在 K 中）， $b \in \mathbf{K}$ （参见习题 17）。反之，证明给定一个自同构 $\sigma$ （ $\mathbf{K}$ 的）和两个元素 $a, b$ （ $\mathbf{K}$ 的，满足 $a \neq 0$ ），就定义了且仅定义了一个自同构 $s$ （ $\mathbf{K}[\mathbf{X}]$ 的），使得 $s|_{\mathbf{K}} = \sigma$ 且 $s(\mathbf{X}) = a\mathbf{X} + b$ 。若 $G$ 是环 $\mathbf{K}[\mathbf{X}]$ 的所有自同构构成的群， $N$ 是 $G$ 的由 $\mathbf{K}[\mathbf{X}]$ 的 K-代数结构组成的子群，证明 $N$ 是 $G$ 的一个正规子群，且 $G / N$ 同构于域 $K$ 的自同构群；群 $N$ 同构于定义在集合 $K^* \times K$ 上、以合成律 $(\lambda, \mu)(\lambda', \mu') = (\lambda\lambda', \lambda' \mu + \mu')$ 定义的群。

## 解答

由第 14 题，$K[X]^\times=K^\times$。环自同构保持单位，且连同 $0$ 便得到 $K$，所以它保持 $K$ 并限制为域自同构 $\sigma$。令 $f=s(X)$、$g=s^{-1}(X)$。两者都非常数，否则 $s$ 或其逆的像只在 $K$ 中。将 $s$ 应用于 $g$，先把 $g$ 的系数经 $\sigma$ 变换，再代入 $f$，结果为 $X$。由第 17 题，$1=\deg g\,\deg f$，所以 $f=aX+b$，且 $a\ne0$。

反过来，给定 $\sigma,a,b$，唯一可能的定义是

$$
s\!\left(\sum_i c_i X^i\right)=\sum_i\sigma(c_i)(aX+b)^i,
$$

它确为环同态。取反向同态在 $K$ 上为 $\sigma^{-1}$，在 $X$ 上取值 $\sigma^{-1}(a)^{-1}(X-\sigma^{-1}(b))$。验证两个复合在 $K$ 和 $X$ 上都是恒等，即知两者互逆。故这样的自同构存在且唯一。

限制到 $K$ 给出满同态 $G\to\operatorname{Aut}(K)$，因为可取 $a=1,b=0$。其核 $N$ 是所有固定 $K$ 的 $K$-代数自同构，因而正规且 $G/N\simeq\operatorname{Aut}(K)$。令 $s_{\lambda,\mu}$ 在 $K$ 上恒等且把 $X$ 送到 $\lambda X+\mu$。按从右向左的复合，

$$
s_{\lambda,\mu}s_{\lambda',\mu'}(X)
=\lambda'(\lambda X+\mu)+\mu'.
$$

故 $s_{\lambda,\mu}$ 的参数之积恰为题给的 $(\lambda\lambda',\lambda'\mu+\mu')$，得到 $N$ 的所求描述。

---
