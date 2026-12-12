## 题面

设 f 与 g 是两个 (H) 函数，使 f/g 相对于 $l_{m}(x)$ 的阶为 0；证明：若 g 相对于 $l_{m}(x)$ 的阶不为 0，则 $f'/g' \sim f/g$ （比较 $\log |f|$ 与 $\log |g|$ ）。

## 解答

置 $L=\log l_m(x)$。条件为 $\log|f/g|=o(L)$，且 $\log|g|/L$ 的极限非零（允许无穷）。故 $\log|g|\to\pm\infty$，并且 $\log|f|/\log|g|\to1$。两个对数及其导数都属于共同的 (H) 域，导数比因此有扩充极限。对两个发散的原函数用 L’Hôpital 法则，该极限必为 $1$，即
$$
\frac{f'/f}{g'/g}\longrightarrow1.
$$
两分母最终非零，乘以 $f/g$ 得结论。

---
