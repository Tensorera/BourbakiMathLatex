## 题面

**第 10 题**

设 $k$ 为域，A 为 $k$ 上的维数 $d$ 的正则局部代数，且扩张 $k \to \kappa_{\mathrm{A}}$ 是平凡的。A-模 $\mathrm{H}_{\mathrm{A}}^{d}(\mathrm{A})$ 与 $\mathrm{A}' = \mathrm{Hom}_k^{cont}(\mathrm{A}, k)$ 都是 Matlis 模，从而同构；我们要在这两个模之间把一个同构明显地写出来。

**a)** 设 $\mathbf{x} = (x_{1}, \ldots, x_{d})$ 为 A 的一个坐标系。对每个整数 $p \geqslant 0$，用 $A_{p}$ 表示 k-代数 $\mathrm{A}/(x_{1}^{p}, \ldots, x_{d}^{p})$。单项式 $x_{1}^{a_{1}} \ldots x_{d}^{a_{d}}$（其中 $0 \leqslant a_{i} < p$）的类构成 $A_{p}$ 在 k 上的一组基；用 $\rho_{p}$ 表示 $A_{p}$ 上的线性形式，它在 $x_{1}^{p-1} \ldots x_{d}^{p-1}$ 的类上取值 1，在基的其余元素上取值 0。证明 k-线性映射 $\tilde{\rho}_{p}: A_{p} \to \operatorname{Hom}_{k}(A_{p}, k)$（它由双线性形式 $(a, b) \mapsto \rho_{p}(ab)$ 导出）是同构（可直接论证，或利用 § 5 习题 10）。

**b)** 对 $q \geqslant p$，设 $u_{qp}: A_p \to A_q$ 为由比率为 $(x_1 \ldots x_d)^{q-p}$ 的乘法映射诱导的 A-线性同态，并设 $\pi_{pq}: A_q \to A_p$ 为商映射；证明有 $\tilde{\rho}_q \circ u_{qp} = {}^t \pi_{pq} \circ \tilde{\rho}_p$。取归纳极限并利用习题 8, c)，由此得到一个 A-线性同构 $\tilde{\rho}: H_A^d(A) \to A'$。

**c)** 假设 $d=1$，于是 A 是离散赋值环，且 $x_{1}=x$ 是 A 的一个单值化元。证明单值化元 $x$ 的选取使 $\mathrm{H}_{\mathrm{A}}^{1}(\mathrm{A})$ 得以与 K/A 等同；同构 $\rho:\mathrm{K}/\mathrm{A}\to\mathrm{A}'$ 于是由 $\rho(\varphi)(a)=\mathrm{Res}(a\varphi)$ 定义，其中 $\mathrm{Res}:\mathrm{K}/\mathrm{A}\to k$ 是到因子 $k x^{-1}$（在典范分解 $\mathrm{K}/\Lambda=\bigoplus_{n\geqslant 1}k x^{-n}$ 中）上的投射。

## 解答

---
