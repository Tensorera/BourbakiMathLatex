## 题面

\* 设 I 是 $\mathbf{R}^n$ 中一个棱长为 $2\pi$ 的闭立方体。把 I 的每个点 $x = (x_i)$ 映为点 $y = (y_j)$ （属于 $\mathbf{R}^{n+1}$ ），使得

$$
\begin{array}{l} y _ {1} = \sin x _ {1} \\ y _ {2} = (2 + \cos x _ {1}) \sin x _ {2} \end{array}
$$

$$
y _ {p} = \left(2 ^ {p - 1} + \sum_ {k = 1} ^ {p - 1} 2 ^ {p - k - 1} \cos x _ {p - k} \cos x _ {p - k + 1} \dots \cos x _ {p - 1}\right) \sin x _ {p} \quad (2 \leqslant p \leqslant n)
$$

$$
y _ {n + 1} = \sum_ {k = 1} ^ {n - 1} 2 ^ {p - k - 1} \cos x _ {n - k} \cos x _ {n - k + 1} \dots \cos x _ {n}.
$$

证明 I 在此映射下的像同胚于 $T^{n}$ （对 n 用归纳法证明：注意 $y_{p}$ 与 $\sin x_{p}$ 当 $2 \leqslant p \leqslant n$ 时同号）。若 n=2，这样定义的 $R^{3}$ 的子集称为旋转环面。*

## 解答

---
