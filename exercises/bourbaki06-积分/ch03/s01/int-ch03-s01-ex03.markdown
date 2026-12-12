## 题面

在习题 2 的例子中，取 Y 为离散空间 N。对每个 $n \in N$ ，设 $e_n$ 是 $\mathcal{K}(X; \mathbf{R})$ 中满足 $e_n(n) = 1$ 且 $e_n(x) = 0$ （对 X 中 $x \neq n$ ）的函数。试证由函数 0 和 $e_n/(n + 1)$ 组成的集 A 在 $\mathcal{K}(X; \mathbf{R})$ 中是紧的，但不是严格紧的。若 U 是由 $\omega$ 在 $\beta Y = \beta N$ 中的邻域滤子所诱导的 N 上的超滤子，试证：关于 U，正测度族 ( $n\varepsilon_n$ ) 在 $\mathcal{K}(X; \mathbf{R})$ 的每个严格紧子集上一致趋于 0，但在 A 中不一致趋于 0。

## 解答

依习题 2，$\|e_n/(n+1)\|_\infty\to0$ 就是在 $\mathcal K(X)$ 中收敛，序列连同极限构成紧集。其全部支集包含所有自然数，若共享一个紧支集，该紧集在 $\beta\mathbb N$ 中闭，就因 $\mathbb N$ 稠密而包含 $\omega$，矛盾，故不严格紧。

对任一严格紧集 $B$，取其共同紧支集 $K\subset X$。$\beta\mathbb N\setminus K$ 是 $\omega$ 的邻域，故 $\{n:n\notin K\}\in U$；在这些 $n$ 上 $n\varepsilon_n$ 对 $B$ 上的每个函数都为零。另一方面
$\sup_{f\in A}|n\varepsilon_n(f)|\ge n/(n+1)$，且 $U$ 为非主超滤子，所以该量不趋零。

---
