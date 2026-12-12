## 题面

设 X、Y 为两个局部紧空间，$\pi: X \to Y$ 为连续映射，T 为 Y 的局部紧子空间，$S = \overline{\pi}^{-1}(T)$，$\pi_{T}: S \to T$ 为在 S 上与 $\pi$ 重合的映射，$\nu$ 为 Y 上的正测度。证明下列三个条件等价：

**a)** 若 $\nu_{\mathrm{T}}$ 是 $\nu$ 在 $\mathbf{T}$ 上诱导的测度，则存在一个正测度 $\mu_{\mathrm{T}}$（在 $\mathbf{S}$ 上），使 $\pi_{\mathrm{T}}(\mu_{\mathrm{T}}) = \nu_{\mathrm{T}}$。

**b)** 存在一个正测度 $\lambda$（在 $X$ 上）使 $\pi (\lambda) = \nu_{\mathrm{T}}$。

**c)** 存在 S 上的正测度 $\lambda_{\mathrm{S}}$ 使 $(\pi|\mathrm{S})(\lambda_{\mathrm{S}})=\nu_{\mathrm{T}}$。

## 解答

令 $i:S\hookrightarrow X$、$j:T\hookrightarrow Y$ 为嵌入，$\rho=j_*\nu_T=\mathbf1_T\nu$ 是 $Y$ 上的正测度。题面 **b)** 的 $Y$ 上目标应严格记为 $\rho$；**c)** 若把 $\pi|_S$ 的值域取作 $Y$，目标也是 $\rho$，若取作 $T$，则 **c)** 与 **a)** 相同。以下按 $Y$ 值域证明。

**a) 推出 c)**。$j$ 对 $\nu_T$ 适当。对 $Y$ 中任一紧集 $K$，由像测度的可测函数换元，
\[
\mu_T\bigl(\pi_T^{-1}(K\cap T)\bigr)=\nu_T(K\cap T)<\infty .
\]
因此 $j\circ\pi_T:S\to Y$ 对 $\mu_T$ 适当，其像为 $\rho$。

**c) 推出 b)**。对任意紧集 $L\subset X$，$\pi(L)$ 紧，且 $L\cap S\subset(\pi|_S)^{-1}(\pi(L))$，故 $\lambda_S(L\cap S)\le\rho(\pi(L))<\infty$。所以 $\lambda=i_*\lambda_S$ 存在。换元给出 $\pi_*\lambda=\rho$。

**b) 推出 a)**。$\rho$ 集中于 $T$，故像测度换元给出 $\lambda$ 集中于 $S=\pi^{-1}(T)$。本节命题 3 于是给出 $i_*\lambda_S=\lambda$，从而 $(\pi|_S)_*\lambda_S=\rho$。对 $T$ 中紧集 $K$，它在 $Y$ 中也紧，故 $\pi_T$ 对 $\lambda_S$ 适当；两个 $T$ 上的测度 $\pi_{T*}\lambda_S$ 与 $\nu_T$ 经 $j$ 推出后均为 $\rho$，在 $T$ 上诱导回来即相等。取 $\mu_T=\lambda_S$。

---
