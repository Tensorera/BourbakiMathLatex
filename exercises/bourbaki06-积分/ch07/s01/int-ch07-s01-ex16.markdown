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

**(a)** 令 $c=\int_G f\,d\mu$。给定 $\varepsilon>0$，因 $G$ 紧且 $(x,a)\mapsto f(xa)$ 连续，可在 $a$ 变量取有限开覆盖，使每个成员中用一个 $a_i\in E$ 替代 $a$ 时，所有 $x\in G$ 的 $f(xa)$ 变化不超过 $\varepsilon$（可先取小的统一围道，再用 $E$ 稠密选中心）。取从属于此覆盖的连续单位分解 $(\varphi_i)$，令 $\alpha_i=\int_G\varphi_i\,d\mu$。则 $\alpha_i\ge0$、$\sum_i\alpha_i=1$，且由 Haar 不变性
\[
\left|c-\sum_i\alpha_i f(xa_i)\right|\le\varepsilon\qquad(x\in G).
\]
在 $E$ 上把这条不等式的两边分别与常数函数比较，使用题给 $M$ 的不等式及 $M(1)=1$，得到 $c-\varepsilon\le M(f|_E)\le c+\varepsilon$。任意 $\varepsilon$ 即给结论。

**(b)** 题给条件还推出 $M$ 单调：若 $u\le v$ 于 $E$，任选一个 $a\in E$ 同时平移两者，因为 $E$ 对乘法稳定，便可用题给条件且两个系数都为 $1$。若 $U$ 开，对所有满足 $0\le f\le1_U$ 的连续 $f$，有 $\nu(U\cap E)\ge\int f\,d\mu$。内正则性与紧集上的截断函数给这些积分的上确界为 $\mu(U)$。若 $F$ 闭，对所有连续 $1\ge f\ge1_F$ 作反向比较，外正则性给 $\nu(F\cap E)\le\mu(F)$。若 $\mu$-求积集 $P$ 的边界零测，则 $\mu(\operatorname{int}P)=\mu(P)=\mu(\overline P)$。利用两个不等式及单调性夹逼，即得 $\nu(P\cap E)=\mu(P)$。

---
