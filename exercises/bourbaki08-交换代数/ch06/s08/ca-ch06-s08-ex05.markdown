## 题面

**第 5 题**

设 K 为域，A 为 K 的赋值环，L 为 K 的有限代数扩张。令  为 K 的另一个赋值环；令 $A' \supset A$（）为 L 中满足  的赋值环，并令 $A_i' (1 \leqslant i \leqslant m)$$A_i' \cap K = A'$ 为它们各自的剩余域。令 k 为 $k_i'$ 的剩余域，$A'$ 为 A 的典范像所在的 K 的赋值环；最后，令 $A''$（）为  的满足 $A_{ij}' (1 \leqslant j \leqslant n_i)$$k_i'$ 的赋值环，并令 $A_{ij}'' \cap k = A''$ 为 $A_{ij}$ 中 $A_i'$ 的逆像（）。$A_{ij}'' (1 \leqslant i \leqslant m, 1 \leqslant j \leqslant n_i)$）。

**(a)** 证明  是 $\mathbf{A}_{ij}$ 的彼此不同的赋值环，满足 $\mathbf{L}$，并且 $\mathbf{A}_{ij} \cap \mathbf{K} = \mathbf{A}$ 的每个满足 $\mathbf{B}$$\mathbf{L}$ 的赋值环 $\mathbf{B} \cap \mathbf{K} = \mathbf{A}$ 都等于某个 。$\mathbf{A}_{ij}$。

**(b)** 证明

$$
e \left(\mathrm{A} _ {i j} / \mathrm{A}\right) = e \left(\mathrm{A} _ {i} ^ {\prime} / \mathrm{A} ^ {\prime}\right) e \left(\mathrm{A} _ {i j} ^ {\prime \prime} / \mathrm{A} ^ {\prime \prime}\right) \quad \text { and } \quad f \left(\mathrm{A} _ {i j} / \mathrm{A}\right) = f \left(\mathrm{A} _ {i j} ^ {\prime \prime} / \mathrm{A} ^ {\prime \prime}\right).
$$

## 解答

**(a)** 更正错位记号：$A''$ 是 $A$ 在 $k=\kappa(A')$ 中的像。复合赋值正是把剩余域的赋值环取逆像。确实，对 $x\in L^\times$，若其粗赋值非零，则 $x,x^{-1}$ 中粗赋值为正者落在粗赋值环极大理想内，因而落在逆像中；若粗赋值为零，则由剩余域赋值决定哪一个在逆像中。故 $A_{ij}$ 是赋值环，限制至 $K$ 恰为 $A$。

设 $B\cap K=A$，值群为 $\Delta\supset\Gamma=v(K^\times)$。由有限性，$\Delta/\Gamma$ 为挠群，因此每个 $\Gamma$ 的凸子群 $H$ 唯一延为 $\Delta$ 中的凸子群：取所有绝对值被 $H$ 的正元控制的元素，唯一性可对 $\delta\in\Delta$ 取非零整数倍落在 $\Gamma$ 来验证。以对应于 $A'$ 的那个 $H$ 作粗化，得 $B$ 唯一的、限制为 $A'$ 的粗赋值环 $A_i'$。$B$ 是其剩余域中相应赋值环 $A_{ij}''$ 的逆像。粗赋值环及剩余赋值都可从 $B$ 恢复，故各对 $(i,j)$ 给出彼此不同的环。

**(b)** 对下方的赋值，$0\to \Gamma_{A''}\to\Gamma_A\to\Gamma_{A'}\to0$ 是正合的，上方也有相应的正合列。上方核与 $\Gamma_A$ 的交恰为 $\Gamma_{A''}$；因此两列取商得
\[
0\longrightarrow\Gamma_{A_{ij}''}/\Gamma_{A''}
\longrightarrow\Gamma_{A_{ij}}/\Gamma_A
\longrightarrow\Gamma_{A_i'}/\Gamma_{A'}
\longrightarrow0.
\]
取阶得所求的 $e$ 公式。剩余域是复合赋值的最后一次剩余域，故所求 $f$ 公式直接成立。

---
