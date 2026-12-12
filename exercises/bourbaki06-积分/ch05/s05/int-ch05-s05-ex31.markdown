## 题面

设 $\theta$ 为 $T$ 上的复测度，$F$ 为一个 Banach 空间。

**a)** 证明空间 $\mathrm{L}_{\mathrm{loc}}^{1}(\mathrm{T},\theta ;\mathrm{F})$ 是完备的。（把 $|\theta |$ 写成形式 $\sum_{\alpha}\mu_{\alpha}$，其中 $(\mu_{\alpha})$ 是 T 上的测度 $\geqslant 0$ 的可和族，其支集构成两两不相交紧集的一个局部可数族。这定义了 $\mathrm{L}_{\mathrm{loc}}^{1}(\mathrm{T},\theta ;\mathrm{F})$ 到 $\prod_{\alpha}\mathrm{L}_{\mathrm{F}}^{1}(\mathrm{T},\mu_{\alpha})$ 中的一个连续映射。设 $\mathfrak{F}$ 为 $\mathrm{L}_{\mathrm{loc}}^{1}(\mathrm{T},\theta ;\mathrm{F})$ 上的一个 Cauchy 滤子。它的像

在 $\prod_{\alpha} \mathrm{L}_{\mathrm{F}}^{1}(\mathrm{T}, \mu_{\alpha})$ 中收敛于一个元素 $(\mathbf{f}_{\alpha})$。证明诸 $\mathbf{f}_{\alpha}$ 定义一个 $\theta$ -可测的

函数 $\mathbf{f}$（在 $\mathrm{T}$ 上），然后证明 $\mathbf{f}$ 是局部 $\theta$ -可积的，且 $\dot{\mathbf{f}}$ 是 $\mathfrak{F}$ 在 $\mathrm{L}_{\mathrm{loc}}^{1}(\mathrm{T},\theta ;\mathrm{F}).$ 中的极限。

**b)** 设 p 为实数 > 1。用 $\mathcal{L}_{\mathrm{loc}}^{p}(\mathrm{T},\theta;\mathrm{F})$ 表示 T 上取值于 F 的 $\theta$ -可测函数 f 所成的向量空间，其中 $|f|^{p}$ 是局部 $\theta$ -可积的。给它赋以半范数 $\mathbf{f} \mapsto (\int |\mathbf{f}\varphi_{\mathrm{K}}|^{p}d|\theta|)^{1/p}$，这里 K 跑遍 T 的紧集所成之集。设 $\mathrm{L}_{\mathrm{loc}}^{p}(\mathrm{T},\theta;\mathrm{F})$ 为相联的 Hausdorff 空间。证明这个空间是完备的。（方法同 a)。）

## 解答

令 \(\mu=|\theta|\)。对所有 \(1\le p<\infty\) 用同一个论证。设 \((\mathbf f_i)\) 为所给局部 \(L^p\) 空间中的柯西网。对每个紧 \(K\subset T\)，其限制在完整的 \(L^p(K,\mu|_K;F)\) 中柯西，故有极限类 \(\mathbf g_K\)。若 \(L\subset K\) 紧，限制映射为压缩，由唯一性得 \(\mathbf g_K|_L=\mathbf g_L\)。

由 §2 命题 4，取局部可数、两两不交的紧集族 \((K_\alpha)\)，其并补集局部 \(\mu\)-可忽略。在每个 \(K_\alpha\) 选 \(\mathbf g_{K_\alpha}\) 的可测代表，把这些代表拼合为 \(\mathbf g\)，补集上置零。对任一紧 \(K\)，只有可数多个 \(K_\alpha\) 与它相交；在 \(K\cap K_\alpha\) 上，由限制相容性，\(\mathbf g\) 局部类等于 \(\mathbf g_K\) 的限制。各交集可数，且余集 \(\mu|_K\)-零测，故 \(\mathbf g|_K=\mathbf g_K\) 几乎处处。于是 \(\mathbf g\) 在每个紧集上可测，从局部 Lusin 判据在 \(T\) 可测，且在每个紧集上其 \(p\) 次范数可积。

又因 \(\mathbf f_i|_K\to\mathbf g_K=\mathbf g|_K\) 于 \(L^p(K)\)，每个定义半范数中 \(\mathbf f_i\to\mathbf g\)。所以柯西网收敛；\(p=1\) 即 (a)，\(p>1\) 即 (b)。

---
