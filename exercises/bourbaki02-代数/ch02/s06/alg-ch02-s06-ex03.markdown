## 题面

设 $(\mathbf{F}_n, f_{mn})$ 为 $\mathbf{Z}$ -模的正向系统，使得 $\mathbf{F}_n$ 等于 $\mathbf{U}_p$ （ $\S 1$ ，习题 12(d)）对所有 $n \geqslant 0$ ，并且 $f_{mn}$ 是自同态 $x \mapsto p^{m-n}x$ （ $\mathbf{U}_p$ 的）（对于 $n \leqslant m$ ）。证明 $\lim_{\longrightarrow} \mathbf{F}_n = \{0\}$ ，尽管诸 $f_{mn}$ 是满射。

## 解答

可将 $\mathbf U_p$ 识别为 $\mathbf Z[1/p]/\mathbf Z$ 的加法群。每个元素都被某个 $p$ 的幂消去，且乘以 $p^k$ 是满射，因为 $a/p^r$ 的类可以由 $a/p^{r+k}$ 的类提升。因此各过渡映射 $f_{mn}$ 满射。

反过来，对任一第 $n$ 级元素 $x$，存在 $k$ 使 $p^k x=0$，故它在第 $n+k$ 级变成零。由习题 2 的判据，其极限像为零。所有极限元素都由某一级元素表示，因此极限为零。

---
