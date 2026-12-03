## 题面

设 A 是一个主理想整环，K 为其分式域；设 E 是 K 上的向量空间，设 M 是包含在 E 中的秩为 n 的有限生成 A-模，设 N 是包含在 KM 中的秩为 p 的有限生成 A-模，设 P 是包含在 KN 中的秩为 q 的有限生成 A-模。

a) 设 $\mathbf{A}\alpha_{i}$ ( $1 \leqslant i \leqslant p$ ) 是 $\mathbf{N}$ 关于 $\mathbf{M}$ 的不变因子，按递减顺序排列（习题 3）。证明，对 $1 \leqslant k \leqslant p$ ，元素 $\alpha_{k}$ 是那些元素 $\lambda \in \mathbf{K}$ 的一个最大公因子，这些元素使商模 $(\mathbf{N} + \lambda (\mathbf{KN} \cap \mathbf{M})) / \mathbf{N}$ 的秩 $\leqslant p - k$（参见习题 8，d））。

b) 设 $\mathbf{A}\beta_{j}$ ( $1 \leqslant j \leqslant q$ ) 是 $\mathbf{P}$ 关于 $\mathbf{M}$ 的不变因子，$\mathbf{A}\gamma_{j}$ ( $1 \leqslant j \leqslant q$ ) 是 $\mathbf{P}$ 关于 $\mathbf{N}$ 的不变因子，均按递减顺序排列。证明 $\alpha_{1}\gamma_{j}$ 整除 $\beta_{j}$ ，对 $1 \leqslant j \leqslant q$ （参见习题 8）。

c) 证明 $\gamma_{1}\alpha_{j}$ 整除 $\beta_{j}$ ，对 $1 \leqslant j \leqslant q$ 。（首先考虑 $n = p = q$ 的情形，并应用习题 8。一般地，证明我们总可以假设 $p = n$ ，并考虑 M 的一个子模 Q，使得 $\mathbf{P} + \rho \mathbf{Q}$ 的秩为 $p$ ，对所有 $\rho \in \mathbf{A}$ ；然后选取足够小的理想 $\mathbf{A}\rho$ ，并应用 VII 第 20 页命题 4。）

$d$ ) 对 N 的任意秩为 $k \leqslant p$ 的子模 H，设 $(\mu_{\mathrm{H}})$ 为由那些 $\mu \in \mathbf{K}$ 组成的分式理想，它们满足 $\mu (\mathbf{M} \cap \mathbf{KH}) \subset \mathbf{H}$ 。由 $c$ ) 推出，对每个 $1 \leqslant k \leqslant p$ ，元素 $\alpha_{k}$ 是诸 $\mu_{\mathrm{H}}$ 的一个最大公因子，这里 H 遍历 N 的所有秩为 $k$ 的子模。

## 解答

仍按理想包含递减排列，即生成元依次整除。

a) 选适配基使 $N=\bigoplus_{i\le p}A\alpha_ie_i$，则 $KN\cap M=\bigoplus_{i\le p}Ae_i$。所求商的第 $i$ 个因子是 $A\lambda/(A\lambda\cap A\alpha_i)$。当 $\lambda\ne0$，其零化子为 $(A\alpha_i:\lambda)$，随 $i$ 递减，且因子非零恰当 $\lambda\notin A\alpha_i$。因此秩至多 $p-k$ 当且仅当 $\lambda\in A\alpha_k$；$\lambda=0$ 也满足。故所求最大公因子为 $\alpha_k$。

b)、c) 对自由模间的整系数映射，模 $\pi^t$ 后其像的最少生成元数等于不变因子估值小于 $t$ 的项数。前后复合整系数映射都不会增加这个数，因为复合像是相应像的子模或商（习题 8）。等价地，复合的第 $j$ 个有限估值不小于任一因子的第 $j$ 个估值。涉及分式矩阵时，可同时清除适当分母后再扣除估值的平移。b) 将 $N\to M$ 除以 $\alpha_1$ 得整系数映射，复合 $P\to N$ 得 $(P\to M)/\alpha_1$，估值比较给出 $\alpha_1\gamma_j\mid\beta_j$。c) 将 $P\to N$ 除以 $\gamma_1$ 后与 $N\to M$ 复合，给出 $\gamma_1\alpha_j\mid\beta_j$。

d) 适配基显示 $\mu_H$ 是 $H$ 相对 $M$ 的最后一个不变因子。c) 应用于 $H\subseteq N$ 给出 $\alpha_k\mid\mu_H$，因为 $H$ 相对 $N$ 的不变因子都在 $A$ 中。取 $H$ 为 $N$ 的适配基中前 $k$ 个向量张成的子模，即得 $\mu_H$ 与 $\alpha_k$ 相伴。

---
