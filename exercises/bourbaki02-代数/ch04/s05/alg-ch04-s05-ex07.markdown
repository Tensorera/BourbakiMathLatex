## 题面

（标量扩张）设 $k$ 是一个交换环， $L$ 为一个结合的交换含幺 $k$ -代数， $E$ 为 $k$ -模。

a) 设 $\Gamma(L \otimes_k E)$ 为 L-模 $L \otimes_k E$ 的伽马代数（练习 2）。证明存在唯一的同态 $\theta$ ，由 $L \otimes_k \Gamma(E)$ 到 $\Gamma(L \otimes_k E)$ 中，与 $L$ 上的代数结构相容，并且满足

$$
\theta (1 \otimes \gamma_ {p} (x)) = \gamma_ {p} (1 \otimes x)
$$

对所有 $x \in \mathbf{E}$ 和 $p \in \mathbf{N}$ 成立。

b) 证明 $\theta$ 是 $L$ 上的分次双代数同构。

## 解答

为区分基环，暂记 $\Gamma_k,\Gamma_L$。

**(a)** 线性映射 $x\mapsto1\otimes x$ 与 $\Gamma_L(L\otimes_k E)$ 的典范指数型序列复合，得到 $E\to\mathcal E(\Gamma_L(L\otimes_k E))$ 的 $k$-线性映射。由第 2 题 (b) 得到 $k$-代数同态 $\Gamma_k(E)\to\Gamma_L(L\otimes_k E)$。将它唯一延拓成 $L$-代数同态，便得到 $\theta$，满足题中公式。由于公式指定了 $L$-代数生成元的像，自然唯一。

**(b)** 在 $B=L\otimes_k\Gamma_k(E)$ 中，$x\mapsto (1\otimes\gamma_p(x))_p$ 是 $k$-线性指数型序列映射。$\mathcal E(B)$ 本身是 $L$-模，故此映射唯一 $L$-线性延拓为 $L\otimes_k E\to\mathcal E(B)$。它在 $a\otimes x$ 的第 $p$ 坐标为 $a^p\otimes\gamma_p(x)$。由第 2 题 (b) 在 $L$ 上的版本，得到 $\psi:\Gamma_L(L\otimes_k E)\to B$。复合 $\psi\theta$ 在 $1\otimes\gamma_p(x)$ 上恒等，故为恒等。另一个复合 $\theta\psi$ 在 $\gamma_p(a\otimes x)$ 上恒等，因为两边都满足标量分幂公式。再用分幂加法公式，可推广到 $\gamma_p(\sum_i a_i\otimes x_i)$，故在生成元上恒等。于是 $\theta$ 为同构。

两边的分次和余积以同一公式给在生成元上，$\theta$ 把每个生成元送到同次并满足

$$
\Delta\gamma_p(1\otimes x)=\sum_{r+s=p}\gamma_r(1\otimes x)\otimes_L\gamma_s(1\otimes x).
$$

这正是标量扩张后的余积公式。余单位也都消去正次数生成元并保持标量。因此 $\theta$ 是 $L$ 上的分次双代数同构。

---
