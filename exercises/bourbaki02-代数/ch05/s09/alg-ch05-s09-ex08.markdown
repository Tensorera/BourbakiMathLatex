## 题面

设 K 为无限域，E 为 K 的有限次代数扩张，且 $\tau$ 是向量 K-空间 E 的一个自同构，使得对所有 $x \in E$ , $\tau(x)$ 在 K 上与 x 共轭。证明 $\tau$ 是域 E 的一个 K-自同构。（设 N 为由 E 生成的 K 的拟伽罗瓦扩张，并设 $\Gamma$ 为 N 的 K-自同构群， $\Delta$ 为 $\Gamma$ 的由所有 E-自同构组成的子群，并且 $\sigma_{j}$ ( $1 \leqslant j \leqslant r$ ) 是 $\Delta$ 的左陪集的一个代表系。若 $(u_{i})_{1 \leqslant i \leqslant n}$ 是向量 K-空间 E 的一组基，考虑多项式

$$
\mathrm{F} \left(\mathrm{X} _ {1}, \dots , \mathrm{X} _ {n}\right) = \prod_ {j = 1} ^ {r} \left(\sum_ {i = 1} ^ {n} \left(\tau \left(u _ {i}\right) - \sigma_ {j} \left(u _ {i}\right)\right) \mathrm{X} _ {i}\right).
$$

## 解答

设 $E/K$ 的正规闭包为 $N$。每个到 $N$ 的 $K$-嵌入 $E\to N$ 都是某个 $K$-自同构的限制，彼此不同的限制由题给陪集代表列出。对每个 $(a_i)\in K^n$，$\tau(\sum a_i u_i)$ 与 $\sum a_i u_i$ 共轭，因此在某个嵌入下相等。由 $\tau$ 线性，题给多项式在该点为零。因 $K$ 无限，在 $K^n$ 上恒为零的多项式必为零，可逐变量归纳证明。$N[X_1,\ldots,X_n]$ 为整环，故至少一个线性因子为零，即 $\tau(u_i)=\sigma_j(u_i)$ 对全部 $i$ 成立。由线性性 $\tau=\sigma_j|_E$，所以它保持乘法和单位。既然 $\tau:E\to E$ 已是双射，它是域自同构。

---
