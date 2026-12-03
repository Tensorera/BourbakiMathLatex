## 题面

设 A 是主理想整环，且具有唯一的极大理想 $\mathbf{A}\pi$ （参见 VII，第 48 页，习题 4）。设 E 是无挠 A-模，M 是 E 的自由子模，使得 E/M 是无挠、可除且秩为 1 的。设 $(e_{\alpha})$ 是 M 的一组基，设 $\dot{u}$ 是 E/M 的一个非零元素，且 $u$ 是陪集 $\dot{u}$ 的一个元素；对每个整数 $n > 0$ ，设 $u_{n}$ 是 E 的一个元素，使得 $u \equiv \pi^{n} u_{n} (\bmod M)$ 。令 $u = \pi^{n} u_{n} + \sum_{\alpha} \lambda_{n\alpha} e_{\alpha}$ 。

a) 证明 M 由 M 和诸 $u_{n}$ 生成，并且 $\lambda_{n\alpha} - \lambda_{n + 1,\alpha} \in \mathbf{A}\pi^n$ 对所有 $\alpha$ 并且对每个整数 $n > 0$ 成立（参见习题 4，a)）。

b) 进一步假设 A 关于拓扑 T 是完备的，T 由取理想 $A\pi^{n}$ 作为 A 中 0 的开邻域基而定义（一般拓扑，III，第 5 页）；令 $\lambda_{\alpha} = \lim_{n \to \infty} \lambda_{n\alpha}$ 。证明：如果 $\mu$ 和 $\mu_{\alpha}$ 使得 $\mu u - \sum_{\alpha} \mu_{\alpha} e_{\alpha}$ 属于所有

子模 $\pi^n\mathrm{E}$ ，则必然有 $\mu_{\alpha} = \lambda_{\alpha}\mu$ 对所有 $\alpha$ 。

## 解答

a) 此处应是 **$E$** 由 $M$ 和诸 $u_n$ 生成。无挠可除的秩一商 $E/M$ 是分式域 $K$ 的一个向量直线，而 $K=\bigcup_n\pi^{-n}A$；故 $\dot u_n=\pi^{-n}\dot u$ 生成该商。相减两式，得
$$
\sum_\alpha(\lambda_{n\alpha}-\lambda_{n+1,\alpha})e_\alpha
=\pi^n(\pi u_{n+1}-u_n)\in M\cap\pi^nE=\pi^nM.
$$
最后一步用商无挠所给出的纯性。按基比较系数即可。

b) a) 说明每个 $\lambda_{n\alpha}$ 的序列是 Cauchy 序列，且其极限模 $\pi^n$ 等于 $\lambda_{n\alpha}$。由假设，
$$
\sum_\alpha(\mu\lambda_{n\alpha}-\mu_\alpha)e_\alpha
\in M\cap\pi^nE=\pi^nM.
$$
各系数均在 $\pi^nA$；令 $n$ 趋于无穷并用 Hausdorff 性，得所需等式。

---
