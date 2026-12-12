## 题面

设 $f$ 与 $g$ 是两个实值有限函数，在 $[a, b]$ 上连续，都在 $]a, b[$ 上有有限导数；证明存在 $c$，使得 $a < c < b$，并且

$$
\left| \begin{array}{c c} f (b) - f (a) & g (b) - g (a) \\ f ^ {\prime} (c) & g ^ {\prime} (c) \end{array} \right| = 0.
$$

## 解答

令 $H(x)=(f(b)-f(a))g(x)-(g(b)-g(a))f(x)$。该函数在 $[a,b]$ 连续、内部可导，且 $H(a)=H(b)$。由 Rolle 定理存在 $c\in(a,b)$ 使 $H'(c)=0$，这恰为所列行列式为零。

---
