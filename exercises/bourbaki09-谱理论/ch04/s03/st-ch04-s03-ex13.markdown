## 题面

设 U 是 $\mathbf{R}^n$ 的开子集，$j\colon \mathrm{U}\to \mathbf{R}^n$ 是典范单射。对每个函数 $f\colon \mathrm{U}\to \mathbf{C}$ ，我们用 $j_{!}f$ 表示 $f$ 到 $\mathbf{R}^n$ 的零延拓，即从 $\mathbf{R}^n$ 到 $\mathbf{C}$ 的、在 U 上与 $f$ 一致且在 U 外为零的函数。

设 $k \geqslant 0$ 是整数，$p \geqslant 1$ 是实数。

**a)** 设 $f \in \mathrm{W}^{k,p}(\mathrm{U})$ 。对每个 $\alpha \in \mathbf{N}^n$ （满足 $|\alpha| \leqslant k$ ），我们有 $\partial^\alpha(j_{!}f) = j_{!}(\partial^\alpha(f))$ 在 $\mathcal{D}'(\mathbf{R}^n)$ 中。

**b)** 由向子空间的过渡诱导的映射 $f \mapsto j_{!}f$ 是从 $\mathrm{W}_{0}^{k,p}(\mathrm{U})$ 到 $\mathrm{W}^{k,p}(\mathbf{R}^{n})$ 中的等距线性映射。

## 解答

**(a)** 字面断言对一般 $W^{k,p}(U)$ 不成立。例如 $U=(0,1)$，$f=1\in W^{k,p}(U)$，而 $\partial(j_!f)=\delta_0-\delta_1$，$j_!(\partial f)=0$。$k=0$ 时当然有零阶等式。对 $k\ge1$，这里应取 $f\in W_0^{k,p}(U)$。

**(b)** 对任一 $\phi\in\mathcal D(U)$，其支撑与边界有正距离，故零延拓仍为紧支撑光滑函数，并且 $\partial^\alpha j_!\phi=j_!\partial^\alpha\phi$。各导数的 $L^p$ 范数因此保持。对 $f\in W_0^{k,p}(U)$，取 $\phi_j\to f$ 于 $W^{k,p}(U)$，零延拓便在 $W^{k,p}(\mathbb R^n)$ 中为 Cauchy 列。其 $L^p$ 极限是 $j_!f$，并且每个导数的极限是 $j_!(\partial^\alpha f)$。这证明了 (a) 在修正假设下的等式，且零延拓是所需等距线性映射。

---
