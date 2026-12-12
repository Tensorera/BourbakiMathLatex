## 题面

a) 证明：在第 5 小节的记号下，空间 $\mathbf{L}_{n,p}$ 同胚于 $\mathbf{V}_{n,p}$ 与 $\mathbb{R}^{p(p+1)/2}$ 的乘积。注意每个矩阵 $X\in\mathbf{L}_{n,p}$ 都可以唯一地表示成 $U$ . $\Upsilon$ 的形式，其中 $\Upsilon\in\mathbf{V}_{n,p}$ ，而 $U=(u_{ij})$ 满足 $u_{ij}=0$ （对 $i<j$ ），且 $u_{ii}>0$ （对 $\mathbf{i}\leqslant i\leqslant p$ ）。令 $\Upsilon=f(X)$ 。

b) 在第 5 小节命题 8 的记号下，证明 $f$ 是 $\mathbf{B}_{\sigma}$ 到 $f(\mathbf{B}_{\sigma})$ 上的一个同胚[注意 $X \to f(X_{\sigma}^{-1}X)$ 是 $\mathbf{A}_{\sigma}$ 到 $f(\mathbf{B}_{\sigma})$ 上的连续映射，且 $f(X_{\sigma}^{-1}X)$ 与 $X \mod \Delta_{n,p}$ 属于同一类；然后应用引理 2]。由此推出， $\mathbf{D}_{\sigma}$ （即 $\mathbf{A}_{\sigma}$ 与 $\mathbf{V}_{n,p}$ 的交）同胚于 $\mathbf{V}_{p,p}$ 与 $\mathbb{R}^{p(n - p)}$ 的乘积[属于 $\mathbf{D}_{\sigma}$ 的每个矩阵都可以唯一地表示成 $\mathbf{V}_{p,p}$ 中一个矩阵与 $f(\mathbf{B}_{\sigma})$ 中一个矩阵的乘积]。

## 解答

**(a)** 对行向量按次序作 Gram–Schmidt 正交化，每一步将去掉先前分量后的非零向量除以其正范数。结果 $\Upsilon$ 连续依赖 $X$，且 $X=U\Upsilon$，其中 $U$ 为对角正的下三角矩阵。显式地 $u_{ij}=\langle x_i,\upsilon_j\rangle$，也是连续函数。此分解唯一，因为第 $i$ 个归一化余向量仅由 $x_i$ 与前 $i-1$ 行的张成空间决定。反向矩阵乘法连续，故给出乘积同胚。对数坐标把 $U$ 的正对角元变为任意实数，严格下三角元本来任意，故该因子同胚于 $\mathbf R^{p(p+1)/2}$。

**(b)** 令 $f(X)=\Upsilon$。对 $X\in B_\sigma$，逆映射从 $Y=f(X)$ 送回 $Y_\sigma^{-1}Y$，因为左乘可逆矩阵不改行空间，规范化得到该行空间在 $B_\sigma$ 中的唯一矩阵。该逆连续。因此 $f(B_\sigma)\simeq B_\sigma\simeq\mathbf R^{p(n-p)}$，后一个同胚来自非 $\sigma$ 各列的自由选择。

每个 $X\in D_\sigma$ 与唯一的 $Y=f(X_\sigma^{-1}X)\in f(B_\sigma)$ 有相同行空间，故 $X=QY$，其中 $Q=XY^{\mathsf T}\in\mathbf V_{p,p}$，因为 $X,Y$ 都是同一空间的正交单位标架。此分解唯一，公式连续；反向乘法也连续。于是 $D_\sigma\simeq\mathbf V_{p,p}\times\mathbf R^{p(n-p)}$。

---
