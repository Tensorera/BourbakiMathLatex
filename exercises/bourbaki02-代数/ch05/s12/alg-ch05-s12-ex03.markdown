## 题面

设 $\mathbf{K}$ 是含 $q$ 个元素的有限域；对每个素数 $l$ ，令 $N_{l}$ 为 $\mathbf{K}$ 的满足下列条件的扩张的并：它们包含在 $\Omega$ —— $\mathbf{K}$ 的一个代数闭包 —— 之中，且次数均为 $l$ 的幂。证明 $\mathbf{N}_{l}$ 是 $\mathbf{K}$ 的一个阿贝尔扩张，其伽罗瓦群同构于群 $\mathbf{Z}_{l}$ ，即 $l$ 进整数所成的群。由此推出 $\Omega$ 同构于张量积 $\otimes \mathbf{N}_{l}$ ，从而

$\operatorname{Gal}(\Omega / \mathbf{K})$ 同构于乘积 $\prod_{l} \mathbf{Z}_l$ 。

## 解答

有限域在代数闭包中每个次数恰有一个子扩张，且 $\mathbf F_{q^{\ell^j}}$ 的群由 $q$-Frobenius 生成，阶为 $\ell^j$；限制映射在这些循环群上是自然取模。因此 $N_\ell$ 为阿贝尔伽罗瓦扩张，且
$$
\operatorname{Gal}(N_\ell/K)\simeq
\varprojlim_j\mathbf Z/\ell^j\mathbf Z=\mathbf Z_\ell.
$$
不同 $\ell$ 的有限层次数两两互素，由次数比较，其有限张量积通过乘法同构于复合域。具体而言，复合域次数是各次数的倍数且至多为其积，故等于其积。取这些有限张量积的有向并，得到 $\bigotimes_{\ell,K}N_\ell\simeq\Omega$，因为每个有限域扩张由其素数幂次数的子域复合而成。各 $N_\ell$ 的若干自同构可在每个有限张量积上逐因子作用，且相容，给出乘积群到 $\operatorname{Gal}(\Omega/K)$ 的逆于限制映射的同构。

---
