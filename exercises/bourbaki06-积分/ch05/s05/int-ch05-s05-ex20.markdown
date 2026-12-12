## 题面

**a)** 设 $(f_n)$ 为 $\mathcal{L}^1$ 中函数的一个序列，满足：$1^\circ$ 序列 $(f_n)$ 依测度收敛于 $0; 2^\circ$ 对每个 $\varepsilon > 0$，存在 $\eta > 0$，使关系 $\mu^*(A) \leqslant \eta$ 蕴含 $\limsup_{n \to \infty} \int_A^* |f_n| d\mu \leqslant \varepsilon; 3^\circ$ 对每个 $\varepsilon > 0$，存在一个可积集 $B$，使 $\int_{T - B} |f_n| d\mu \leqslant \varepsilon$ 对一切 $n$ 成立。证明序列 $(f_n)$ 平均收敛于 $0$。

**b)** 设 $\mu$ 为 $T = [0,1]$ 上的 Lebesgue 测度。对 $1 < p < +\infty$，用 $f_n$ 表示等于 $n^{2/p}$（在区间 $\left[\frac{1}{n+1}, \frac{1}{n}\right]$ 内）而在其外等于 0 的函数。证明序列 $(f_n)$ 满足 $a)$ 的三个条件，且序列 $(\widetilde{f}_n)$ 对 $L to the p$ 的弱化拓扑收敛于 0，但对 $p$ 阶平均收敛拓扑不然。

## 解答

**(a)** 若 \(\|f_n\|_1\) 不趋于零，可选子列的范数均大于某个 \(4\epsilon>0\)。由条件 3 取可积集 \(B\)，使 \(B\) 外的各绝对积分至多 \(\epsilon\)。取 \(\delta>0\) 使 \(\delta\mu(B)\le\epsilon\)，再由条件 2 取相应 \(\eta>0\)。依条件 1，可从该子列再取 \(f_{n_j}\)，使
\(\mu(E_j)\le2^{-j}\eta\)，其中 \(E_j=B\cap\{|f_{n_j}|>\delta\}\)。令 \(A=\bigcup_jE_j\)，则 \(\mu^*(A)\le\eta\)。对这个固定的 \(A\)，条件 2 给出 \(\limsup_j\int_A|f_{n_j}|\le\epsilon\)。对每个 \(j\) 而言，\(B\setminus A\) 上 \(|f_{n_j}|\le\delta\)，故其绝对积分至多 \(\epsilon\)。再加 \(B\) 外的 \(\epsilon\)，得范数上极限至多 \(3\epsilon\)，矛盾。此取固定并集的步骤处理了条件 2 不能直接用于随 \(n\) 变化的集合的问题。

**(b)** 支撑区间长 \(1/(n(n+1))\)，故 \(f_n\) 依测度趋零，且
\[
 \|f_n\|_1=\frac{n^{2/p}}{n(n+1)}\longrightarrow0 .
\]
因此条件 2 对每个集合的上极限都是零，条件 3 可取 \(B=T\)。另一方面
\(\|f_n\|_p^p=n/(n+1)\to1\)，故它在 \(L^p\) 有界而不按 \(p\) 次均值趋零。由第 19(a) 题，它在 \(L^p\) 中弱趋零。

---
