## 题面

设 G 为紧交换群，E 为 G 的稠密子集，且在 G 的运算下稳定。假设对 E 上的每个有界数值函数 f，都定义了一个数 M(f)，具有如下性质：对于 E 上任意两个有界函数 f、g，E 中任意元素 $a_{i}, b_{k}$（$1 \leqslant i \leqslant m, 1 \leqslant k \leqslant n$），以及任意实数 $\alpha_{i}, \beta_{k}$（$1 \leqslant i \leqslant m, 1 \leqslant k \leqslant n$），若

$$
\sum_ {i} \alpha_ {i} f (x a _ {i}) \leqslant \sum_ {k} \beta_ {k} g (x b _ {k})
$$

对所有 $x \in \mathbf{E}$ 都有上述不等式，则有不等式

$$
\left(\sum_ {i} \alpha_ {i}\right) \mathrm{M} (f) \leqslant \left(\sum_ {k} \beta_ {k}\right) \mathrm{M} (g).
$$

另假设 $\mathbf{M}(1) = 1$（cf. TVS, IV, Appendix）。

**a)** 令 $\mu$ 为 G 上的归一化 Haar 测度。证明，对 G 上的每个连续数值函数 $f$，都有 $\int f d\mu = \mathrm{M}(f|\mathrm{E})$。（通过取适当的单位分解，先在 E 上考虑恒等于 $\int f d\mu$ 的常值函数，再用形如 $x \mapsto \sum_{i} \alpha_i f(xa_i)$ 的函数（其中 $a_i \in \mathrm{E}$）去逼近它。）

**b)** b) 由 a) 推出：若对 E 的每个子集 B 置 $\nu(B) = M(\varphi_B)$，则对 G 的每个开子集 U，有 $\nu(U \cap E) \geqslant \mu(U)$，对 G 的每个闭子集 F，有 $\nu(F \cap E) \leqslant \mu(F)$。对于 G 的每个 $\mu$-二次集 P（Ch. IV, §5, Exer. 17 d)），有 $\nu(P \cap E) = \mu(P)$。

## 解答

---
