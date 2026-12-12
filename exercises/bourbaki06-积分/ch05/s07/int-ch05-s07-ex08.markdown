## 题面

设 X、Y 为两个局部紧空间，$\pi: X \to Y$ 为连续映射，$\nu$ 为 Y 上集中在 $\pi(X)$ 上的正测度。假设对每个 $y \in \pi(X)$，存在 y 在 Y 中的一个邻域 V 及一个正测度 $\lambda_{\mathrm{V}}$（在 $\overline{\pi}^{-1}(V)$ 上），使 $\lambda_{V}$ 在映射 $\pi_{\mathrm{V}}: \overline{\pi}^{-1}(V) \to V$（它与 $\pi$ 重合）下的像等于诱导测度 $\nu_{V}$。证明：在这些条件下，存在 X 上的一个正测度 $\mu$ 使 $\pi(\mu) = \nu$。（考察偶 $(G, \lambda)$ 所成之集 G，其中 G 在 Y 中开，而 $\lambda$ 是 X 上使 $\pi(\lambda) = \nu_{\mathrm{G}}$ 的正测度。用关系 $\langle G_{1} \subset G_{2} \text{ 且 } \lambda_{1} \leqslant \lambda_{2} \rangle$（定义在 $(G_{1}, \lambda_{1})$ 与 $(G_{2}, \lambda_{2})$ 之间）给 G 排序。先证明有序集 G 是归纳的，然后借助 Zorn 引理与习题 7 完成论证。）

## 解答

在这里把 $\nu_G$ 视为 $Y$ 上的 $\mathbf1_G\nu$。题中的有向上界可按如下构造。若 $(G_i,\lambda_i)$ 组成一条链，置 $G=\bigcup_iG_i$。每个非负 $f\in\mathcal K(X)$ 可用 $\psi\circ\pi$ 控制，其中 $\psi\in\mathcal K(Y)$ 非负，并在 $\pi(\operatorname{supp}f)$ 上至少和 $\sup f$ 一样大。于是
\[
\sup_i\lambda_i(f)\le \sup_i\nu_{G_i}(\psi)\le\nu(\psi).
\]
故这些正测度的有向上确界 $\lambda$ 存在。§5 的单调积分公式给出 $\pi_*\lambda=\sup_i\nu_{G_i}=\nu_G$。末一等号可对非负紧支集测试函数使用开集内正则性，因为 $G$ 中每个紧集由链的某个 $G_i$ 包含。因此 $(G,\lambda)$ 是链的上界。

取 Zorn 极大元 $(G,\lambda)$. 若有 $y\in\pi(X)\setminus G$，在假设给出的 $V$ 内选含 $y$ 的开邻域 $U$。将 $\lambda_V$ 限制到 $\pi^{-1}(U\setminus G)$，通过诱导测度与像测度换元得到移到 $Y$ 上的测度 $\mathbf1_{U\setminus G}\nu$，并由习题 7 得到其在 $X$ 上的正提升 $\theta$。其中 $U\setminus G$ 在 $U$ 中闭，故局部紧。于是 $\pi_*(\lambda+\theta)=\mathbf1_{G\cup U}\nu$，且 $G\subsetneq G\cup U$，违反极大性。所以 $G$ 包含 $\pi(X)$。$\nu$ 集中于 $\pi(X)$ 蕴含 $\mathbf1_G\nu=\nu$，取 $\mu=\lambda$。

---
