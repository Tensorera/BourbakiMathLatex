## 题面

设 $\mathbf{K}$ 是特征为 $p > 0$ 的域。对每个交换 K-代数 $\mathbf{A}$ ，取 $p$ 次幂使环 $\mathbf{A}$ 成为一个 A-代数，从而也是一个 K-代数，记作 $\mathbf{A}^{p^{-1}}$ 。设 $\mathbf{A}$ 是一个交换 K-代数。证明下列条件是等价的：

(i) $\mathbf{A}$ 是一个可分的 K-代数。

(ii) 唯一的 K-同态 $\Phi: \mathbf{A} \otimes_{\mathbf{K}} \mathbf{K}^{p^{-1}} \to \mathbf{A}^{p^{-1}}$ 使得 $\Phi(a \otimes \lambda) = a^p \cdot \lambda (a \in \mathbf{A}, \lambda \in \mathbf{K})$ 是单射的。

(iii) 对每个族 $(b_{i})_{i\in I}$ （在 $\mathbf{K}$ 中、于 $\mathbf{K}^p$ 上线性无关）以及每个族 $(a_{i})_{i\in I}$ （在 $\mathbf{A}$ 中），等式 $\sum_{i}a_i^p b_i = 0$ 蕴含 $a_{i} = 0$ 对所有 $i$ 成立。

（可以验证（ii） $\Leftrightarrow$ （iii），并且（ii）是V，第123页，定理2，e）的推论。）

## 解答

把 $K^{p^{-1}}$ 写成底层域为 $K$、结构同态为 $c\mapsto c^p$ 的扭转。记 $R=A\otimes_K K^{p^{-1}}$。对 $z=\sum_i a_i\otimes\lambda_i$ 有
$$
z^p=\sum_i a_i^p\otimes\lambda_i^p
=\Bigl(\sum_i a_i^p\lambda_i\Bigr)\otimes1.
$$
由于 $A\to R$ 为单射，$\Phi$ 的核等于 $R$ 上 Frobenius 的核。特征 $p$ 的环无非零幂零元，当且仅当其 Frobenius 单射。由第五章可分代数的判据，$A/K$ 可分当且仅当 $R$ 约化，故 (i) 与 (ii) 等价。

扭转模型中，$b_i$ 在 $K^{p^{-1}}$ 作为 $K$-向量空间线性无关，恰等价于它们在通常的 $K$ 中对 $K^p$ 线性无关。于是 $\sum_i a_i\otimes b_i=0$ 当且仅当各 $a_i$ 为零（把 $b_i$ 延长为基）。这证明 (ii) 蕴含 (iii)。反过来，任意张量都可按涉及的有限维右因子子空间的一组基作如此表达，而 (iii) 使 $\Phi$ 不可能将非零张量映为零。

---
