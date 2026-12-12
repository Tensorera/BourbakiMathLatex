## 题面

采用习题 2 的记号并对 $[x.y]$ 作同样的假设，设每个函数 $g_{k}$ 都在 I 上 n 次可导；对每个在 I 上 n 次可导、取值于 F 的函数 f，令

$$
[ \mathbf {g} _ {0}. \mathbf {f} ] - [ \mathbf {g} _ {1}. \mathbf {f} ] ^ {\prime} + [ \mathbf {g} _ {2}. \mathbf {f} ] ^ {\prime \prime} + \dots + (- 1) ^ {n} [ \mathbf {g} _ {n}. \mathbf {f} ] ^ {(n)} = [ \mathbf {h} _ {0}. \mathbf {f} ] + [ \mathbf {h} _ {1}. \mathbf {f} ^ {\prime} ] + \dots + [ \mathbf {h} _ {n}. \mathbf {f} ^ {(n)} ],
$$

这便无歧义地定义了诸函数 $\mathbf{h}_i$（$0 \leqslant i \leqslant n$）（习题 2）；证明有

$$
[ \mathbf {h} _ {0}. \mathbf {f} ] - [ \mathbf {h}. \mathbf {f} ] ^ {\prime} + [ \mathbf {h} _ {2}. \mathbf {f} ] ^ {\prime \prime} + \dots + (- 1) ^ {n} [ \mathbf {h} _ {n}. \mathbf {f} ] ^ {(n)} = [ \mathbf {g} _ {0}. \mathbf {f} ] + [ \mathbf {g} _ {1}. \mathbf {f} ^ {\prime} ] + \dots + [ \mathbf {g} _ {n}. \mathbf {f} ^ {(n)} ]
$$

恒成立。

## 解答

由 Leibniz 公式，题中定义的系数为
$$
h_j=\sum_{k=j}^n(-1)^k\binom kj g_k^{(k-j)}.
$$
因此 $h_j$ 至少有 $j$ 阶导数，足以执行第二次展开（题面第二行的 $h$ 是 $h_1$）。对 $[\,\cdot\, .f^{(i)}]$ 的系数，把各项展开后合并同一 $g_k^{(k-i)}$，得到乘子
$$
\sum_{j=i}^k(-1)^{j+k}\binom ji\binom kj
=\binom ki\sum_{r=0}^{k-i}(-1)^{r+i+k}\binom{k-i}{r}.
$$
它在 $k=i$ 时为一，其余为零。故该系数恰为 $g_i$，即所述恒等式。

---
