## 题面

**第 28 题**

设 $k$ 为一个域，$k'$ 为 $k$ 的扩张。证明对于每个扩张 $k''$（它是 $k$ 的扩张），$k' \otimes_k k''$ 是正则诺特环当且仅当 $k'$ 是 $k$ 的有限型可分扩张。

## 解答

先设对每个 $k''/k$，$k'\otimes_k k''$ 都是 Noether 正则环。对 $k^{p^{-\infty}}$ 应用该假设，所得环整于域 $k'$，是零维局部环；正则使其约化，故 $k'/k$ 可分（同习题 26）。

再取 $k''=k'$，设 $I$ 为乘法映射 $k'\otimes_k k'\to k'$ 的核。$I$ 由有限多个元素生成。它们只涉及有限多个来自两因子的 $k'$ 元素，令 $\ell$ 是这些元素生成的有限生成 $k$-子扩域。各生成元属于 $\ell\otimes_k\ell$，在 $\ell$ 中乘法像为零，故在 $k'\otimes_\ell k'$ 中的像为零。因此从 $k'\otimes_k k'$ 到 $k'\otimes_\ell k'$ 的商映射的核包含 $I$。反向包含由这个映射后仍可取乘法得到。故 $k'\otimes_\ell k'\to k'$ 是同构。若 $a\in k'\setminus\ell$，可选 $\ell$-线性泛函 $\lambda:k'\to\ell$ 使 $\lambda(1)=0$、$\lambda(a)\ne0$，从而 $(\lambda\otimes1)(a\otimes1-1\otimes a)\ne0$，但括号内乘法像为零，矛盾。所以 $k'=\ell$，即有限生成。

反过来，若 $k'/k$ 有限生成且可分，取分离超越基 $t_1,\ldots,t_d$，使 $k'/k(t_1,\ldots,t_d)$ 有限可分。对任意 $k''/k$，$k(t_1,\ldots,t_d)\otimes_k k''$ 是 $k''[t_1,\ldots,t_d]$ 的局部化，正则且 Noether。其通过该有限可分扩张的基变换正是所求张量环，它有限自由且所有纤维是可分代数。因此由习题 14 的局部判据，仍正则且 Noether。

---
