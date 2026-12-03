## 题面

证明，对每个有限序列 $(x_{i})$ ( $1 \leqslant i \leqslant n$ )（格序群 $G$ 的元素），

$$
\sup \left(x _ {i}\right) = \sum_ {i} x _ {i} - \sum_ {i <   j} \inf \left(x _ {i}, x _ {j}\right) + \dots + (- 1) ^ {p + 1} \sum_ {i _ {1} <   i _ {2} <   \dots <   i _ {p}} \inf \left(x _ {i _ {1}}, \dots , x _ {i _ {p}}\right) +   + \dots + (- 1) ^ {n + 1} \inf \left(x _ {1}, \dots , x _ {n}\right).
$$

（通过基于命题 7（VI，第 10 页）的归纳论证，并利用上确界对下确界的分配性。）

## 解答

记 $J_n=\bigvee_{i=1}^n x_i$。结论对 $n=1$ 成立。使用格序群恒等式 $a\vee b=a+b-a\wedge b$ 和分配律，得
$$
J_n=J_{n-1}+x_n-\bigvee_{i<n}(x_i\wedge x_n).
$$
对第一个和最后一个上确界分别应用归纳式。$J_{n-1}$ 提供所有不含指标 $n$ 的非空指标子集，$x_n$ 提供单指标集 $\{n\}$，最后一个上确界中有关 $I\subset\{1,\ldots,n-1\}$ 的非空项提供 $I\cup\{n\}$ 的下确界，且外面的负号恰好使符号为 $(-1)^{|I|+2}$。这正是所求交替和。

---
