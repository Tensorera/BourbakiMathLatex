## 题面

设 $n \in \mathbf{N}$ ，U 是 $\mathbf{R}^n$ 的开子集。设 $k \in \mathbf{N}$ 且 $p \in [1, +\infty[$ 。我们用 $\mathrm{H}^{k,p}(\mathrm{U})$ 表示 $\mathcal{C}^{\infty}(\mathrm{U})$ 在 $\mathrm{W}^{k,p}(\mathrm{U})$ 中的闭包。

对 $x \in \mathrm{U}$ ，用 $\delta(x)$ 表示从 $x$ 到 $\mathrm{U}$ 在 $\mathbf{R}^n$ 中的边界的距离；令 $\mathrm{U}_{-1} = \mathrm{U}_0 = \varnothing$ 并且

$$
\mathrm{U} _ {k} = \{x \in \mathrm{U} | \| x \| <   k, \delta (x) > k ^ {- 1} \}
$$

对每个整数 $k \geqslant 1$ 。令 $\mathrm{V}_k = \mathrm{U}_{k+1} \cap (\mathbf{R}^n - \overline{\mathrm{U}}_{k-1})$ 对 $k \geqslant 1$。诸开集 $\mathrm{V}_k$ 覆盖 U；设 $(\psi_k)_{k \geqslant 1}$ 是从属于覆盖 $(\mathrm{V}_k)_{k \geqslant 1}$ 且由 $\mathcal{D}(\mathrm{U})$ 中的函数组成的单位分解。

**a)** 对 $k \geqslant 1$ ，函数

$$
\varphi_{k} = \sum_{\substack{j\geqslant 1\\ \operatorname{Supp}(\psi_{j})\subset \mathrm{V}_{k}}}\psi_{j}
$$

属于 $\mathcal{D}(\mathrm{U})$ 且支撑含于 $\mathrm{V}_k$ ；我们有

$$
\sum_ {k \geqslant 1} \varphi_ {k} = 1
$$

在 U 上成立。

**b)** 设 $f \in \mathrm{W}^{k,p}(\mathrm{U})$ 且 $\varepsilon > 0$。设 $\varphi$ 以及 $\varphi_{\varepsilon}$ （对 $\varepsilon > 0$ ）是如习题 10 中那样的函数。对每个 $k \geqslant 1$，存在 $\varepsilon_{k} > 0$ 使得

$$
\left\| \varphi_ {\varepsilon_ {k}} * (\psi_ {k} f) - \psi_ {k} f \right\| _ {k, p} <   \frac {\varepsilon}{2 ^ {k}}.
$$

**c)** 函数

$$
f _ {\varepsilon} = \sum_ {k \geqslant 1} \varphi_ {\varepsilon_ {k}} * (\psi_ {k} f)
$$

属于 $\mathcal{C}^{\infty}(\mathrm{U})$ 且 $\| f - f_{\varepsilon}\|_{k,p} < \varepsilon$ 。

$d)$. 空间 $\mathrm{H}^{k,p}(\mathrm{U})$ 等于 $\mathrm{W}^{k,p}(\mathrm{U})$ 。

**e)** 空间 $\mathrm{H}^{k,p}(\mathrm{U})$ 可等同于 $\mathcal{C}^{k}(\mathrm{U})$ 关于范数 $f \mapsto \|f\|_{k,p}$ 的完备化。

**f)** 设 V 是 $R^{n}$ 的开子集，$\varphi\colon U\to V$ 是 $C^{k}$ 类微分同胚。假设 $\leqslant k$ 阶偏导数——$\varphi$ 的（相应地 $\varphi^{-1}$ 的）——在 U 上（相应地在 V 上）有界且一致连续。映射 $f\mapsto f\circ\varphi$ 是从 $W^{k,p}(V)$ 到 $W^{k,p}(U)$ 的拓扑向量空间同构。（利用上一问题的结果。）

## 解答

用 $m$ 表示固定的 Sobolev 阶数，用 $j,k$ 表示覆盖下标。由定义 $\overline U_j$ 紧含在 $U_{j+1}$，且各 $U_j$ 穷尽 $U$。若 $x$ 首次在 $U_j$ 出现而 $j\ge2$，则 $x\in V_{j-1}$；若 $j=1$ 则 $x\in V_1$。$V_k$ 相对紧，这族覆盖在 $U$ 上局部有限，因为足够大的 $k$ 的 $V_k$ 远离任何给定的 $\overline U_j$。

**(a)** 每个 $V_k$ 只与给定局部有限单位分解的有限个非零支撑相交，因此题给的每个和式都是测试函数且支撑含在 $V_k$。然而同一 $\psi_j$ 的支撑若同时包含在多个 $V_k$ 中，字面公式会重复计数。例如取 $U=(-3/4,3/4)$，则 $U_1$ 为空而 $V_1=U_2$ 非空并包含在 $V_2=U_3$。可先对删去 $V_1$ 的覆盖取单位分解，$\psi_2$ 在 $0$ 附近为 $1$，再把其中一小块非零且支撑在 $V_1$ 的非负测试函数分给 $\psi_1$。这块函数仍会在公式中被计入至少两次。正确做法是给每个 $\psi_j$ 指定一个包含其支撑的 $V_{k(j)}$，然后只在这个下标计入。取 $\varphi_k=\sum_{k(j)=k}\psi_j$，所得支撑性质不变，而 $\sum_k\varphi_k=\sum_j\psi_j=1$。若按题中原有同下标从属关系，直接令 $k(j)=j$ 即可。

**(b)** $\psi_j f$ 有紧支撑，且乘法的弱 Leibniz 规则给其各阶导数属于 $L^p$。因为支撑紧含于 $U$，它及其弱导数的零延拓仍满足全空间的导数等式：测试函数可先乘以在该支撑邻域恒为一的截断函数再在 $U$ 中测试。全空间的磨光收敛遂给出 $\varepsilon_j>0$，使误差在 $W^{m,p}$ 中小于 $\varepsilon 2^{-j}$。同时可令 $\varepsilon_j$ 小到使磨光支撑仍留在 $V_j$；若分解采用 (a) 的重组，就对重组的从属项作同样选择。

**(c)** 磨光项的支撑属于局部有限的 $V_j$，故和式在 $U$ 上光滑。误差的级数在 Banach 空间 $W^{m,p}(U)$ 中绝对收敛，范数小于 $\varepsilon$。又由局部有限性和 $\sum_j\psi_j=1$，它在分布中正等于 $f_\varepsilon-f$。因此 $f_\varepsilon$ 也属于 $W^{m,p}(U)$，且估计成立。

**(d)、(e)** (c) 证明 $C^\infty(U)\cap W^{m,p}(U)$ 稠密，故 $H^{m,p}(U)=W^{m,p}(U)$。同理，带指定范数的 $C^m(U)\cap W^{m,p}(U)$ 的完备化就是该空间。这里必须取范数有限的 $C^m$ 函数；任意 $C^m$ 函数的各阶导数积分未必有限。

**(f)** 对 $m\ge1$，在 $C^\infty(V)\cap W^{m,p}(V)$ 上使用经典链式规则。每个 $\partial^\alpha(f\circ\varphi)$ 是有限个 $(\partial^\beta f)\circ\varphi$ 乘以 $\varphi$ 的各阶偏导数组成的有界系数的和。且换元给
$$
\int_U|g(\varphi(x))|^p\,dx
=\int_V|g(y)|^p|\det D\varphi^{-1}(y)|\,dy
\le C\|g\|_p^p.
$$
由此得到 Sobolev 范数的统一估计，结合 (d) 延拓到整个 $W^{m,p}(V)$；零阶的换元估计说明该延拓就是几乎处处的复合。对 $\varphi^{-1}$ 同理并用复合恒等，得到拓扑同构。若 $m=0$ 却没有 Jacobian 有界假设，题结论一般不成立：在 $(0,1)$ 上取 $\varphi(x)=x^2$，它与逆都一致连续且有界，但 $g(y)=y^{-3/(4p)}$ 属于 $L^p$ 而 $g\circ\varphi$ 不属于 $L^p$。

---
