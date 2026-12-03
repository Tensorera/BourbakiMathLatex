## 题面

**第 26 题**

设 $(W, S)$ 为 Coxeter 系统，且 S 有限。对 W 的任意子集 H，以 $\mathrm{H}(t)$ 表示由下式定义的整系数形式幂级数

$$
\mathrm{H} (t) = \sum_ {w \in \mathrm{H}} t ^ {l (w)}.
$$

**a)** 假设 $\operatorname{Card}(S) = 2$。证明

$$
\mathrm{W} (t) = \left(1 + t - t ^ {m} - t ^ {m + 1}\right) / (1 - t) \quad \text { if   } \mathrm{W} \text {   is   of   finite   order   } 2 m,
$$

$$
\mathrm{W} (t) = (1 + t) / (1 - t) \quad \text { if   } \mathrm{W} \text {   is   infinite. }
$$

**b)** 假设 W 是有限的。令 $w_0$ 为 W 中长度最大的元素（习题 22），并令 $m = l(w_0)$。证明

$$
\mathrm{W} (t) = t ^ {m} \mathrm{W} (t ^ {- 1})
$$

（使用习题 22）。

**c)** 设 X 是 S 的一个子集。以 $A_{X}$ 表示 W 的 $(X,\varnothing)$ -约化元素的集合（习题 3），以 $W_{X}$ 表示由 X 生成的 W 的子群。我们知道（习题 3），元素 $w \in W$ 属于 $A_{X}$，当且仅当 $l(xw) = l(w) + 1$ 对所有 $x \in X$ 成立；W 的每个元素 $w \in W$ 都能唯一地写成 w = uv 的形式，其中 $u \in W_{X}$、$v \in A_{X}$，且此时 $l(w) = l(u) + l(v)$。推出公式

$$
\mathrm{W} (t) = \mathrm{W} _ {\mathrm{X}} (t). \mathrm{A} _ {\mathrm{X}} (t).
$$

$d$）沿用上述记号，以 $B_{X}$ 表示这样的 $w\in A_X$，使得 $l(sw) = l(w) - 1$ 对所有 $s\in S - X$ 成立。证明

$$
A _ {X} (t) = \sum_ {X \subset Y \subset S} B _ {Y} (t).
$$

推出

$$
\mathrm{B} _ {\mathrm{X}} (t) = \sum_ {\mathrm{X} \subset \mathrm{Y} \subset \mathrm{S}} \varepsilon (\mathrm{Y} - \mathrm{X}) \mathrm{A} _ {\mathrm{Y}} (t) \quad \text { with } \quad \varepsilon (\mathrm{Z}) = (- 1) ^ {\operatorname{Card} (\mathrm{Z})}
$$

（使用习题 25）。

**e)** 假设 W 是有限的，并按 b) 定义 m 和 $w_{0}$。证明 $B_{\varnothing} = \{w_{0}\}$，且

$$
t ^ {m} = \sum_ {\mathrm{Y} \subset \mathrm{S}} \varepsilon (\mathrm{Y}) \frac {\mathrm{W} (t)}{\mathrm{W} _ {\mathrm{Y}} (t)}
$$

（使用 c) 和 d)）。

**f)** 假设 W 是无限的。证明 $B_{\varnothing} = \varnothing$，且

$$
0 = \sum_ {Y \subset S} \frac {\varepsilon (Y)}{W _ {Y} (t)}.
$$

$g$）证明形式幂级数 $W(t)$ 是 $t$ 的有理函数（使用 $f$）并对 $\operatorname{Card}(\mathbf{S})$ 作归纳。证明此有理函数在 $t$ 为单位根时恒为零，并且 $1 / W(\infty)$ 是整数。证明 $\frac{1}{W(t^{-1})} \in \mathbf{Z}[[t]]$。

## 解答

---
