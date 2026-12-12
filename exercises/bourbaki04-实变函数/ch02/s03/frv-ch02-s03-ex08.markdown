## 题面

¶ 设 $I$ 与 $J$ 是 $\mathbf{R}$ 中两个任意区间，$\mathbf{f}$ 是定义在 $I \times J$ 上且连续、取值于完备赋范空间 $E$ （$\mathbf{R}$ 上的）中的函数。假设：

$1^{\circ}$ 积分 $\int_{\mathrm{I}}\mathbf{f}(x,y)dx$ 当 $y$ 跑遍含于 J 的任一紧区间时一致收敛；

$2^{\circ}$ 积分 $\int_{\mathrm{J}}\mathbf{f}(x,y)dy$ 当 $x$ 跑遍含于 I 的任一紧区间时一致收敛；

$3^{\circ}$ 若对含于 I 的每个紧区间 $\mathrm{H}$ 令 $\mathbf{u}_{\mathrm{H}}(y) = \int_{\mathrm{H}} \mathbf{f}(x, y) dx$ ，则积分 $\int_{\mathrm{J}} \mathbf{u}_{\mathrm{H}}(y) dy$ 对 $\mathrm{H} \in \mathfrak{K}(\mathrm{I})$ 一致收敛（此处取的是含于 I 的紧区间所成的右向有序集）。

在这些条件下，试证积分 $\int_{\mathrm{I}} dx \int_{\mathrm{J}} \mathbf{f}(x, y) dy$ 与 $\int_{\mathrm{J}} dy \int_{\mathrm{I}} \mathbf{f}(x, y) dx$ 都存在且相等。

## 解答

对紧区间 \(H\subset I,K\subset J\)，记 \(A(H,K)=\int_K\int_H f\)。紧矩形上可交换积分。设 \(u(y)=\int_I f(x,y)dx\)。假设 1 保证 \(u_H\to u\) 在每个 \(K\) 上一致，从而
\[
\lim_H A(H,K)=\int_K u .
\]
假设 3 说网 \(A(H,K)\) 对 \(K\) 的极限关于 \(H\) 一致。令 \(B(H)=\lim_K A(H,K)\)。给定 \(\varepsilon>0\)，从一致性取 \(K_0\)，使 \(K\supset K_0\) 时 \(\|B(H)-A(H,K)\|\le\varepsilon\) 对所有 \(H\) 成立。先固定 \(K=K_0\)，利用上式可知 \(B(H)\) 为柯西网，故收敛至某个 \(B\)。再让 \(H\) 趋向 \(I\) 得 \(\|B-\int_K u\|\le\varepsilon\)，所以 \(\int_J u=B\)。

另一方面，假设 2 保证 \(v(x)=\int_J f(x,y)dy\) 在紧 \(x\) 区间上由一致极限得到，故 \(B(H)=\int_H v\)。让 \(H\) 趋向 \(I\)，得到 \(\int_I v=B\)，并得所求等式。

---
