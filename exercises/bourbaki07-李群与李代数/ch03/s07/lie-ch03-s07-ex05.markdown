## 题面

**第 5 题** ¶

(a) 设 $\Gamma$ 是 $G = \mathbf{GL}(n, \mathbf{Q}_p)$ 的紧子群. 证明 $\Gamma$ 的某个共轭子群包含于 $\mathbf{GL}(n, \mathbf{Z}_p)$. (若 T 是相对于 $T$ 的 $\mathbf{Q}_p^n$ 的格 (《交换代数》第 VII 章 § 4 定义 1), 证明 T 在 $\mathbf{Z}_p$$T$$\Gamma$ 中的稳定子是 $\Gamma$ 的开子群, 因而指数有限, 且 $\sum_{\gamma \in I} \gamma T$ 是一个在 $\Gamma$ 下不变的格.)

**(b)** 推出 $\mathbf{G}_f$ 是 $\mathbf{GL}(n,\mathbf{Z}_p)$ 的各共轭子群的并.

**(c)** 推出  的每个有限子群 $\Phi$ 的阶都是 $\mathbf{GL}(n, \mathbf{Q}_p)$$a_n(p)$ 的一个因子, 其中 $a_n(p)$ 定义为

$$
\begin{array}{l l} a _ {n} (p) = (p ^ {n} - 1) (p ^ {n} - p) \ldots (p ^ {n} - p ^ {n - 1}) & \text {if} p \neq 2 \\ a _ {n} (p) = 2 ^ {n ^ {2}} (2 ^ {n} - 1) (2 ^ {n} - 2) \ldots (2 ^ {n} - 2 ^ {n - 1}) & \text {if} p = 2. \end{array}
$$

(利用 (a), 可假设 $\Phi \subset \mathbf{GL}(n, \mathbf{Z}_p)$. 然后使用练习 4.)

**(d)** 证明 $\mathbf{SL}(n, \mathbf{Q}_p)$ 的每个有限子群的阶都是 $s_n(p)$ 的一个因子, 其中 $s_n(p) = \frac{a_n(p)}{p - 1}$ (当 $p \neq 2$) 且 $s_n(2) = \frac{a_n(2)}{2}$.

## 解答

**(a)** 取任一满格 $T\subset\mathbb Q_p^n$。其在 $\mathrm{GL}(n,\mathbb Q_p)$ 的稳定子，以格基表示即 $\mathrm{GL}(n,\mathbb Z_p)$，是开子群。因此其在紧群 $\Gamma$ 中的交有有限指数，格 $T$ 的 $\Gamma$ 轨道有限。取轨道各格之和，仍是满格（有限个满格之和含一个满格且被另一个满格界住），且受 $\Gamma$ 保持。选该格的 $\mathbb Z_p$ 基，即得到所求共轭。

**(b)** 本节局部紧群的 $G_f$ 恰为其紧子群之并。由 (a)，每个这样的紧子群包含在某个 $\mathrm{GL}(n,\mathbb Z_p)$ 的共轭中。反过来这些共轭自身紧，故整个并就是 $G_f$。

**(c)** 用 (a) 先共轭，再用第 4 题的约化嵌入。有限域中逐列选线性无关的列，得到
$|\mathrm{GL}(n,\mathbb F_p)|=\prod_{j=0}^{n-1}(p^n-p^j)$。
对模 $4$ 的一般线性群，约化到模 $2$ 为满射，核为 $I+2M_n(\mathbb Z/4\mathbb Z)$，基数 $2^{n^2}$，所以阶恰为题列 $a_n(2)$。由 Lagrange 定理即有整除性。

**(d)** 上述共轭保行列式，约化后的有限群落在相应的特殊线性群内。有限域以及模 $4$ 的一般线性群的行列式都满射到各单位群（用对角矩阵即可），其大小分别为 $p-1$ 或 $2$，故相应核的阶恰为 $s_n(p)$。再用 Lagrange 定理。

---
