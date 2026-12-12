## 题面

设 $\mathbf{K}$ 是非离散赋值域，$S$ 是任意一个无穷集合。

**a)** 设 $\mathbf{D} = (a_n)$ 是 $\mathbf{S}$ 的元素的一个可数无穷族。对每个 $\lambda \in \mathbf{K}$（满足 $|\lambda| \leqslant 1$），设 $u_{\lambda}$ 是赋范空间 $\mathcal{B}_{\mathbf{K}}(\mathbf{S})$（I, 第 4 页, 例；该空间由 $\mathbf{S}$ 到 $\mathbf{K}$ 中的有界映射组成）的元素，满足 $u_{\lambda}(a_n) = \lambda^n$（对每个 $n \in \mathbf{N}$），且 $u_{\lambda}(b) = 0$（对每个 $b \notin \mathbf{D}$）。证明族 $(u_{\lambda})$ 是代数无关的。

**b)** 推出向量空间 $\mathcal{B}_{\mathbf{K}}(\mathbf{S})$ 的每个基与 $\mathrm{K}^{\mathrm{s}}$ 有相同的基数（利用 $a$），证明 $\mathcal{B}_{\mathbf{K}}(\mathbf{S})$ 的每个基的基数至少等于 Card (K)；另一方面注意 $\operatorname{Card}(\mathcal{B}_{\mathbf{K}}(\mathbf{S})) = \operatorname{Card}(\mathbf{K}^{\mathrm{s}})$ 并利用 A, II, § 2, 习题 22）。

**c)** 以同样的方式证明向量空间 $\ell_{\mathbf{K}}^{1}(\mathbf{S})$ 的每个基具有 $(\mathbf{K}\times \mathbf{S})^{\mathbf{N}}$ 的基数。

## 解答

**a)** 这里的独立性是向量空间意义的线性无关。对不同的 $\lambda_1,\ldots,\lambda_m$，若 $\sum_j c_j u_{\lambda_j}=0$，在 $a_0,\ldots,a_{m-1}$ 求值便得到 Vandermonde 矩阵，其行列式为 $\prod_{i<j}(\lambda_j-\lambda_i)\ne0$。故所有系数为零。若按代数无关的术语理解则命题不成立，例如在有界函数代数中 $u_\lambda u_\mu=u_{\lambda\mu}$。

**b)** 取 $a\in K$ 满足 $0<|a|<1$，则 $K$ 是闭单位球的可数多个伸缩副本之并，闭单位球本身无限，因而其基数为 $|K|$。所有取值于此球的映射都在 $\mathcal B_K(S)$ 中，故该空间基数等于 $|K|^{|S|}$。而 a) 给出维数至少 $|K|$。一个无限维向量空间的基数是维数与标量域基数的最大值，因每个向量只涉及有限多个基向量。这给出所求等式。

**c)** 在 a) 的构造中将第 $n$ 个坐标乘以 $a^n$，仍得同样多的线性无关元素，且都绝对可和。每个绝对可和族至多可数支撑，故空间基数至多 $(|K||S|)^{\aleph_0}$。反向，在固定可数坐标上，让第 $n$ 个值独立地取遍球 $a^nB_K$，给出 $|K|^{\aleph_0}$ 个元素。再把 $S$ 上的非空有限字串注入 $S$；每条无限字串的长度 $n$ 前缀所对应坐标取 $a^n$，其他坐标取零。不同字串给不同元素，得到 $|S|^{\aleph_0}$ 的下界。两项的最大值就是所需空间基数，最后和 b) 同样转为维数。

---
