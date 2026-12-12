## 题面

设 A 为含于 $L^{r} \cap L^{s}$ 的一个集，它在 $L^{r}$ 与 $L^{s}$ 中都有界（$1 < r < s < +\infty$）。证明：对每个使 $r \leqslant p \leqslant s$ 的 p，A 在 $L^{p}$ 中有界，且诸 $L^{p}$ 的弱化拓扑在 A 上诱导的拓扑相同（注意 $\widetilde{\mathcal{K}}(\mathrm{T})$ 在每个空间 $L^{q}$（$1 \leqslant q < +\infty$）中都稠密）。证明：若 r = 1，该性质不再成立（参见习题 17 a)）。

## 解答

取 \(\theta\in[0,1]\) 满足 \(1/p=\theta/r+(1-\theta)/s\)。由 Hölder 不等式，
\[
 \|f\|_p\le\|f\|_r^\theta\|f\|_s^{1-\theta},
\]
故所给集合 \(A\) 在每个中间 \(L^p\) 中有界。记界为 \(M_p\)。又 \(r>1, s<\infty\)，故每个对偶指数 \(p'\) 有限，连续紧支撑函数在 \(L^{p'}\) 稠密。任给弱配对 \(f\mapsto\int fg\)（\(g\in L^{p'}\)），若 \(\varphi\in\mathcal K(T)\)，则
\[
 \sup_{f\in A}\left|\int f(g-\varphi)\right|\le M_p\|g-\varphi\|_{p'}.
\]
因此此配对在 \(A\) 上为紧支撑测试配对的一致极限。各弱拓扑在 \(A\) 上都恰由同一族 \(\mathcal K(T)\) 配对生成，故相同。

若 \(r=1\)，在 \([0,\infty)\) 取 \(A=\{0\}\cup\{1_{[n,n+1]}:n\ge1\}\)。它在所有有限阶范数下有界，但该列在 \(L^s\) 中弱趋零（\(s>1\)），在 \(L^1\) 中不弱趋零，由第 17(a) 题。故等价失败。

---
