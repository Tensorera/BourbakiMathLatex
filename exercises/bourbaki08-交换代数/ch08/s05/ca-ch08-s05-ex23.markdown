## 题面

**第 23 题**

设 $k$ 为特征指数为 $p$ 的域，A 为有限型 $k$-代数，$\mathfrak{p}$ 为 A 的素理想。证明下列条件等价：

**(i)** 环 $A_{\mathfrak{p}} \otimes_{k} k'$ 对 k 的每个扩张 $k'$ 都是正则环；

**(ii)** 环 $A_{\mathfrak{p}} \otimes_{k} k^{p^{-\infty}}$ 是正则环；

**(iii)** 环 $\mathbf{A}_{\mathfrak{p}} \otimes_{k} k'$ 对每个有限且纯不可分的扩张 $k'$（扩张 $k$）都是正则环。

（为证明 (ii) $\Rightarrow$ (iii)，使用 p.96 习题 14, a)。为证明 (iii) $\Rightarrow$ (i)，只需证明 $A_{\mathfrak p} \otimes_k k'$ 在 $k'$ 是 $k$ 的有限生成扩张时为正则环（习题 21），并且当 $k'$ 是纯超越扩张的纯不可分扩张时（习题 22 和 14, a)），且被纯超越扩张的一个有限拟伽罗瓦扩张所控制时也是如此。然后把 $k'$ 控制在扩张 $k''(\mathrm{X}_1, ..., \mathrm{X}_n)$ 中，其中 $k''$ 是 $k$ 的有限纯不可分扩张，并归约到 $k' = k''(\mathrm{X}_1, ..., \mathrm{X}_n)$ 的情形。由习题 14, a)，置 $\mathbf{B} = \mathbf{A}_{\mathfrak{p}} \otimes_k k''$，根据 (iii) 得到一个正则代数，而 $\mathbf{A}_{\mathfrak{p}} \otimes_k k' = \mathbf{B} \otimes_{k''} k''(\mathbf{X}_1, ..., \mathbf{X}_n)$ 根据 p.94 习题 6, e) 是正则代数。）

若 $p \in \text{Spec}(A)$ 具有上述等价性质，则称 p 为光滑点。

## 解答

记 $D=A_{\mathfrak p}$；对任意扩域 $\ell/k$，$D\otimes_k\ell$ 是有限型 $\ell$-代数的局部化，因而 Noether。

(i) 推出 (ii) 显然。(ii) 推出 (iii)，因为任何有限纯不可分扩张都可视为 $k^{p^{-\infty}}$ 的子域，沿扩域的忠实平坦映射应用习题 14(a)。

设 (iii) 成立。先处理有限生成扩域 $\ell/k$。选超越基 $t_1,\ldots,t_d$，把 $\ell$ 包在 $k(t_1,\ldots,t_d)$ 的有限正规扩张 $L$ 中。令 $F$ 是该有理函数域在 $L$ 中的最大纯不可分子扩张，则 $L/F$ 有限可分。与习题 18 的取根论证相同，$F$ 包含于 $\ell_0(t_1^{1/q},\ldots,t_d^{1/q})$，其中 $\ell_0/k$ 有限纯不可分，$q$ 为特征的幂；特征零时直接取 $F=k(t_1,\ldots,t_d)$。由 (iii)，$D\otimes_k\ell_0$ 正则。再扩到该有理函数域，等于先对 $D\otimes_k\ell_0$ 添有限多个多项式变量、再局部化，仍正则（习题 6）。忠实平坦下降得 $D\otimes_k F$ 正则。由于 $L/F$ 有限可分，有限 étale 基变换保持正则性（习题 22(a) 的纤维论证），所以 $D\otimes_k L$ 正则。再忠实平坦下降得 $D\otimes_k\ell$ 正则。

任意扩域是其有限生成子扩域的有向并，相应的张量环按平坦同态取有向极限，而且极限仍 Noether。用习题 21 得任意 $\ell$ 所需结论。

---
