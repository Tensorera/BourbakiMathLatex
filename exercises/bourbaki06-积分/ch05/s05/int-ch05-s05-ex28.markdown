## 题面

设 $\mathbf{X}$ 为局部紧空间，$\Lambda : t \mapsto \lambda_t$ 为一个 $\mu$ -适宜映射，把 $\mathbf{T}$ 映入 $\mathcal{M}_+(\mathbf{X})$ 中。设 $\mu' = g \cdot \mu$ 为以 $\mu$ 为基的正测度，且使 $\Lambda$ 是标量本质 $\mu'$ -可积的。

**a)** 证明 $\Lambda$ 是 $\mu'$ -可积的（利用习题 27 b)，或利用关系式 $\mu' = \sup_n \left( \inf(\mu', n\mu) \right)$ 与 §3 的习题 9）。

**b)** 证明 $\nu' = \int \lambda_t d\mu'(t)$ 是以 $\nu = \int \lambda_t d\mu(t)$ 为基的测度。

**c)** 证明映射 $t \mapsto g(t)\lambda_t$ 是 $\mu$ -适宜的，且其积分为 $\nu'$。

## 解答

**(a)** 由题给的标量本质可积性，核积分对 \(\mu'\) 已定义。还可得到题中所需的 \(\mu'\)-适宜性：令 \(\mu'_n=\min(g,n)\cdot\mu\)，则 \(\mu'_n\le n\mu\)，且 \(\mu'_n\uparrow\mu'\)。适宜性在正倍数及其子测度下保持，所以核对各 \(\mu'_n\) 适宜。由 §3 第 8(b) 题及所给标量本质可积性，核对 \(\mu'\) 适宜。

英文原版把目标称为 “integrable”。若解释成每个标量测试函数都通常可积，这个更强结论一般不成立。取第 IV 章 §1 第 5 题的 \(T,\mu,D\)，取单点目标 \(X\) 并令 \(\lambda_t=1_D(t)\varepsilon_x\)，\(\mu'=\mu\)。\(D\) 局部可忽略使核对任意子测度均预适宜，且标量本质积分为零。但测试 \(1\) 对应 \(1_D\)，其普通上积分无穷。故此处可推出的实质结论是适宜以及本质积分已存在。

**(b)** 任取 \(\nu\)-零测紧集 \(K\subset X\)。§3 命题 3 推论使 \(\lambda_t(K)=0\) 局部 \(\mu\)-几乎处处，又因 \(\mu'\) 以 \(\mu\) 为基，也局部 \(\mu'\)-几乎处处。按 (a) 的适宜性对 \(1_K\) 用 §3 命题 5(a)，得 \(\nu'(K)=0\)。由 Lebesgue–Nikodym 的零测紧集判据，\(\nu'\) 以 \(\nu\) 为基。

**(c)** 令 \(\Gamma(t)=g(t)\lambda_t\)，可将密度在局部零测集上改取有限非负值。对任意 \(\eta\le\mu\)，\(\Lambda\) 对 \(\eta\) 适宜，而 \(g\eta\le g\mu=\mu'\) 下仍标量本质可积。应用 (a) 于基 \(\eta\)，知 \(\Lambda\) 对 \(g\eta\) 适宜。对紧支撑连续测试函数，\(\Gamma\) 的 \(\eta\)-积分就是 \(\Lambda\) 的 \(g\eta\)-积分，由密度积分公式得出，因此标量本质可积。对下半连续 \(f\ge0\)，
\(t\mapsto g(t)\lambda_t^\bullet(f)\) 对 \(\eta\) 可测，因为两个因子都可测。再用 \(g\eta\)-预适宜等式和密度积分公式，得到
\[
 \left(\int \Gamma(t)\,d\eta(t)\right)^\bullet(f)
 =\int^\bullet\lambda_t^\bullet(f)\,d(g\eta)(t)
 =\int^\bullet\Gamma(t)^\bullet(f)\,d\eta(t).
\]
因此 \(\Gamma\) 对 \(\mu\) 适宜。取 \(\eta=\mu\) 得积分为 \(\nu'\)。

---
