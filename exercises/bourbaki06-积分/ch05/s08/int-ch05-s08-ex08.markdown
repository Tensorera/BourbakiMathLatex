## 题面

设 $\mathrm{T}$ 为局部紧空间，$\mu$ 为一个 $\neq 0$ 的正测度，定义在 $\mathrm{T}$ 上，A 为离散空间，$\lambda$ 为 $\mathrm{A}$ 上以 $+1$ 为 $\mathrm{A}$ 中每点质量的测度。

**a)** 为使映射 $f$（由 $\mathrm{A} \times \mathrm{T}$ 到一个拓扑空间中）是 $(\lambda \otimes \mu)$ -可测的，必须且只需：对每个 $\alpha \in \mathrm{A}$，映射 $t \mapsto f(\alpha, t)$ 是 $\mu$ -可测的。

**b)** 为使函数 $\mathbf{f}$（定义在 $\mathrm{A} \times \mathrm{T}$ 上、取值于 $\overline{\mathbf{R}}$ 或某个 Banach 空间中）是 $(\lambda \otimes \mu)$ -可积的，必须且只需：$1^{\circ}$ 除去 $\alpha \in \mathrm{A}$ 的一个可数值集外，函数 $t \mapsto \mathbf{f}(\alpha, t)$ 恒等于零；$2^{\circ}$ 对每个 $\alpha \in \mathrm{A}$，函数 $t \mapsto \mathbf{f}(\alpha, t)$ 是 $\mu$ -可积的；$3^{\circ} \sum_{\alpha \in \mathrm{A}} \int |\mathbf{f}(\alpha, t)| d\mu(t) < +\infty$。为使 $\mathbf{f}$

是本质 $(\lambda \otimes \mu)$ -可积的，必须且只需：$1^{\circ}$ 对每个 $\alpha \in \mathbf{A}$，函数 $t \mapsto \mathbf{f}(\alpha, t)$ 是本质 $\mu$ -可积的；$2^{\circ} \sum_{\alpha \in \mathbf{A}} \int |\mathbf{f}(\alpha, t)| d\mu(t) < +\infty$；此时

有

$$
\iint \mathbf {f} d \lambda d \mu = \sum_ {\alpha \in A} \int \mathbf {f} (\alpha , t) d \mu (t).
$$

**c)** 设 X 为局部紧空间，$(\alpha,t)\mapsto\rho_{\alpha,t}$ 为 X 上的一个正测度族 $(\alpha\in\mathrm{A},t\in\mathrm{T})$。为使族 $(\alpha,t)\mapsto\rho_{\alpha,t}$ 是 $(\mu\otimes\nu)$ -适宜的，必须且只需：对每个 $\alpha\in\mathrm{A}$，族 $t\mapsto\rho_{\alpha,t}$ 是 $\mu$ -适宜的，且测度族 $\left(\int\rho_{\alpha,t}d\mu(t)\right)_{\alpha\in\mathrm{A}}$ 是可和的。

## 解答

**a)** $A\times T$ 是各开闭分量 $\{\alpha\}\times T$ 的拓扑不交并，其上的诱导测度是 $\mu$。任一紧集只遇到有限个分量，故紧集上可测性由各分量的可测性判定。反向直接限制到分量。

**b)** 原题关于严格可积的条件 $1^\circ$ 需要把“恒等于零”改为“在 $\operatorname{supp}\mu$ 上恒等于零”。例如 $\mu=\delta_0$ 在离散 $T=\{0,1\}$ 上，$A$ 不可数，$f(\alpha,t)=\mathbf1_{\{1\}}(t)$ 处处在该分量外为零，总体是零测度集上的可积函数，但每一 $\alpha$ 的截面均非零。若 $\operatorname{supp}\mu=T$，题面严格可积的条件原样成立。

为证修正的严格版本，记 $\eta=\lambda\otimes\mu$。若 $f$ 可积，取非负下半连续 $H\ge\|f\|$ 且 $\eta(H)<\infty$。分量积分之和等于 $\eta(H)$，故只有可数个分量上 $\int H(\alpha,t)d\mu>0$。凡 $f(\alpha,\cdot)$ 在支集某点非零，$H(\alpha,\cdot)$ 的某个正水平开集遇到支集，这一积分为正。各截面可积，范数积分之和亦有限。反之，分量整体的开集 $A\times(T\setminus\operatorname{supp}\mu)$ 为 $\eta$ 零，因为每个紧子集只遇到有限多个 $\mu$ 零分量截面。在剩下的可数个可能非零的分量上，逐个选范数的非负下半连续上界，使积分总和距截面范数积分之和任意小，误差例如各取 $\varepsilon 2^{-j}$。把分量上的上界拼合，其余分量在支集之外用 $+\infty$ 控制，则得到全体的下半连续可积上界。结合 **a)** 即得可积。

本质可积时，局部零集恰是每个截面局部零的集合，因任一紧集只遇到有限个分量。由严格可积代表立刻推出题给的本质条件。反向取各截面的本质可积代表，只有可数个截面范数积分非零，其余换成零，对原函数只作了局部零修改。此时严格可积条件成立。由正测度求和公式对标量正函数应用，再处理带符号部分或 Banach 值绝对收敛的和，得到
\[
\int f\,d\eta=\sum_{\alpha\in A}\int f(\alpha,t)\,d\mu(t).
\]

**c)** 题面 $(\mu\otimes\nu)$ 应为 $\lambda\otimes\mu$。对每个 $h\in\mathcal K(X)$，把适宜性的定义应用于标量函数 $(\alpha,t)\mapsto\rho_{\alpha,t}(h)$。本质可积由 **b)** 等价于每个截面本质可积，且其绝对值积分之和有限。用非负 $h$ 检查后一条件正是测度族 $\bigl(\int\rho_{\alpha,t}\,d\mu(t)\bigr)_\alpha$ 的可和性。一般 $h$ 的绝对值控制来自对 $|h|$ 的同一条件。

---
