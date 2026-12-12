## 题面

设 $\mu$ 是 X 上的一个测度 $\geqslant 0$。设 $(\mathbf{f}_n)$ 是 X 上的一列可积函数，在 X 上逐点收敛于函数 $\mathbf{f}$。

**a)** 证明若 $\mathbf{f}$ 可积且

$$
\int \mathbf {f} d \mu = \lim _ {n \rightarrow \infty} \int \mathbf {f} _ {n} d \mu ,
$$

则对每个 $\varepsilon > 0$，存在一个可积集 $A$、一个可积函数 $g \geqslant 0$ 和一个整数 $n_0$，使得对每个 $n \geqslant n_0$,

$$
\left| \int \mathbf {f} _ {n} \varphi_ {\mathbb {C} A} d \mu \right| \leqslant \varepsilon
$$

而且 $|\mathbf{f}_n(x)| \leqslant g(x)$ 对一切 $x \in A$ 成立（考察一个可积集 $B$，使得

$$
\int | \mathbf {f} | \varphi_ {\mathbb {C} _ {\mathrm{B}}} d \mu \leqslant \varepsilon / 2
$$

并使 $\mathbf{f}$ 在 B 上有界，然后应用 Egoroff 定理）。

**b)** 假设对每个 $\varepsilon > 0$，存在一个可测集 $A$、一个可积函数 $g \geqslant 0$ 与一个整数 $n_0$，使得对每个 $n \geqslant n_0$，有 $\int |\mathbf{f}_n| \varphi_{\mathbb{C}A} d\mu \leqslant \varepsilon$，而且 $|\mathbf{f}_n(x)| \leqslant g(x)$ 对一切 $x \in A$ 成立。证明在这些条件下，$\mathbf{f}$ 可积且 $\widetilde{\mathbf{f}}_n$ 趋于 $\widetilde{\mathbf{f}}$（在空间 $L^1$ 中）。反之亦然。

**c)** 设 $\mathbf{F} = \mathbf{R}$；试举例说明，$a$ ) 的条件并不充分，而 $b$ ) 的条件并非必要（就 $\mathbf{f}$ 可积且 $\int \mathbf{f} d\mu = \lim_{n \to \infty} \int \mathbf{f}_n d\mu$ 成立而言）。

## 解答

**a)** 取一个可积集 $B$ 使 $\int_{X\setminus B}\|f\|\,d\mu$ 任意小且 $f$ 在 $B$ 上有界，可用 $f$ 的可积性截去大值及远端支集。对 $B$ 用 Egoroff 定理，去掉任意小测度的集，得到可积 $A\subset B$，使 $f_n\to f$ 在 $A$ 一致。因 $f$ 在 $B$ 有界，这样同时可使 $\int_{X\setminus A}\|f\|<\varepsilon/3$。于是对充分大的 $n$，$f_n$ 在 $A$ 上统一有界，可由常数乘 $\mathbf 1_A$ 这一可积函数控制；若要同时控制此前有限项，可将其范数和加入。又
\[
\left\|\int_{X\setminus A}f_n\,d\mu\right\|
\le\left\|\int_X f_n\,d\mu-\int_X f\,d\mu\right\|
+\int_A\|f_n-f\|\,d\mu+\int_{X\setminus A}\|f\|\,d\mu.
\]
前两项分别由假设和一致收敛趋零，故最终不超过 $\varepsilon$。

**b)** 对任意 $\varepsilon>0$ 取题给 $A,g,n_0$。在 $A$ 上用支配收敛，得到 $f\mathbf 1_A$ 可积，且 $\int_A\|f_n-f\|\to0$。对余集用 Fatou 不等式，得 $\mu^*(\|f\|\mathbf 1_{X\setminus A})\le\varepsilon$。$f$ 作为可测映射的逐点极限仍可测，因此整体范数上积分有限，由第 6 目定理 5 可积。并且
\[
N_1(f_n-f)\le\int_A\|f_n-f\|+\int_{X\setminus A}\|f_n\|+\int_{X\setminus A}\|f\|
\le \int_A\|f_n-f\|+2\varepsilon
\]
最终成立。任令 $\varepsilon\downarrow0$ 得 $L^1$ 收敛。

反过来，若在 $L^1$ 中收敛，按 a) 中的方法取一个使有限集上统一控制成立的可积 $A$，且让 $\int_{X\setminus A}\|f\|<\varepsilon/2$。对充分大的 $n$，$\int_{X\setminus A}\|f_n\|\le\int_{X\setminus A}\|f\|+N_1(f_n-f)\le\varepsilon$。所以题给条件必要。

**c)** 用实直线勒贝格测度。取 $f=\mathbf 1_{[0,1]}$、$f_n=f-\mathbf 1_{[n,n+1]}$（$n\ge2$）。逐点趋于 $f$，且 $\int f_n=0$ 恒成立，故 a) 结论中的条件取 $A=\varnothing$ 即成立，但 $\int f=1$，所求积分收敛失败。另一方面，令 $f_n=\mathbf 1_{[n,n+1]}-\mathbf 1_{[-n-1,-n]}$。它逐点趋零，积分恒为零，但 $N_1(f_n)=2$，故由 b) 的等价不满足 b) 条件。由此说明该条件对于仅要求积分收敛并非必要。

---
