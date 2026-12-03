## 题面

设 A 是特征 2 的交换环，E 是自由 A-模，$\mathcal{A}$（相应地 $\mathcal{S},\mathcal{Q}$）是 E 上交错（相应地对称双线性、二次）型所成的 A-模。我们有 $\mathcal{A}\subset\mathcal{S}$；再定义线性映射 $\omega$ （$\mathcal{S}$ 到 $\mathcal{Q}$ 中的）与线性映射 $\theta$ （$\mathcal{Q}$ 到 $\mathcal{A}$ 中的）如下：对每个双线性型 $\Phi\in\mathcal{S}$，$\omega(\Phi)$ 是二次型 $x\to\Phi(x,x)$；对每个二次型 $Q\in\mathcal{Q}$，$\theta(Q)$ 是与 Q 相伴的双线性型，它是交错的。证明 $\omega(0)=\mathcal{A}$、$\theta(\mathcal{Q})=\mathcal{A}$ 且 $\bar{\theta}(0)=\omega(\mathcal{S})$。

## 解答

$\omega$ 的核恰为对角值全零的对称双线性型，即 $\mathcal A$，这是交错性的定义。二次型的极化为对称双线性型，其对角值为 $2Q(x)=0$，故落在 $\mathcal A$。给定任一 $\Psi\in\mathcal A$，对一组有序基 $e_i$ 令
$$
Q(\textstyle\sum_i a_i e_i)=\sum_{i<j}a_i a_j\Psi(e_i,e_j).
$$
有限支撑保证有定义，展开可知它的极化就是 $\Psi$，所以 $\theta$ 满射。

若 $\theta(Q)=0$，则 $Q$ 可加，且 $Q(\sum_i a_i e_i)=\sum_i a_i^2 Q(e_i)$。取对角双线性型，令其第 $i$ 个对角值为 $Q(e_i)$，便有 $Q=\omega(\Phi)$。反过来，对称 $\Phi$ 的对角映射的极化是 $2\Phi=0$。故 $\ker\theta=\omega(\mathcal S)$，题中 $\omega(0)$ 与 $\bar\theta(0)$ 应分别读作这两个原像核。

---
