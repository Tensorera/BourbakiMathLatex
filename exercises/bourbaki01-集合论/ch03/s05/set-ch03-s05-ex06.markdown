## 题面

证明公式

$$
\begin{array}{r l} \binom {n + h} {h} = 1 + \binom {h} {1} \binom {n + h - 1} {h} - \binom {h} {2} \binom {n + h - 2} {h} + \dots \\ & + (- 1) ^ {h} \binom {h} {h} \binom {n} {h}. \end{array}
$$

（若 $\mathbf{F}$ 表示由从 $[1, h]$ 到 $[0, n]$ 中的映射 $u$ 组成的集合，使得

$$
\sum_ {x = 1} ^ {h} u (x) \leqslant n,
$$

对于 [1, h] 的每个子集 H ，考虑所有 $u \in F$ （满足 $u(x) \geqslant 1$ ，对每一个 $x \in H$ ）组成的集合，并使用练习5。）

## 解答

在题定 $F$ 中，除全零映射外，每个映射至少一处取正值。令 $F_i=\{u\in F:u(i)\ge1\}$。若 $|H|=j$，在每个 $i\in H$ 处减去 $1$，得到从 $\bigcap_{i\in H}F_i$ 到和不超过 $n-j$ 的非负整数 $h$ 元组的双射，因此交集有 $\binom{n+h-j}{h}$ 元（$j>n$ 时为零）。由第 4 题及容斥，
\[
\binom{n+h}{h}
=1+\sum_{j=1}^{h}(-1)^{j+1}\binom hj\binom{n+h-j}{h}.
\]
所以题面最后一项的符号应为 $(-1)^{h+1}$；例如 $h=1$ 时公式给出 $n+1=1+n$。

---
