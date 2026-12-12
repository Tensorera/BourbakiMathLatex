## 题面

设 X、Y 为两个局部紧空间，$\pi: X \to Y$ 为连续映射，M 为 Y 的子集，使 $\overline{\pi}^{-1}(M)$ 含于紧集的可数并中。则对每个集中在 M 上的 Y 上正测度 $\nu$，存在 X 上的正测度 $\mu$ 使 $\pi(\mu) = \nu$（利用习题 10）。

## 解答

原命题还必须要求 $\nu$ 集中于 $M\cap\pi(X)$，或要求 $M\subset\pi(X)$。若不作这一要求，取 $X$ 为一点且 $\pi(X)=\{0\}\subset Y=\{0,1\}$，$M=\{1\}$ 及 $\nu=\delta_1$，则 $\pi^{-1}(M)=\varnothing$，结论明显不成立。

在所需条件下，取递增紧集 $K_n$ 覆盖 $\pi^{-1}(M)$，设 $H_n=\pi(K_n)$ 并置 $H_0=\varnothing$。$H_n$ 为紧集，且 $\bigcup_nH_n$ 包含 $M\cap\pi(X)$。设 $\nu_n=\mathbf1_{H_n\setminus H_{n-1}}\nu$，则 $\sum_n\nu_n=\nu$。对适当映射 $\pi|_{K_n}:K_n\to Y$ 应用习题 10，将 $\nu_n$ 提升到 $K_n$，再沿闭嵌入送到 $X$，记所得为 $\mu_n$。对任意紧集 $K\subset X$，
\[
\sum_n\mu_n(K)\le\sum_n\nu_n(\pi(K))=\nu(\pi(K))<\infty.
\]
故 $\mu=\sum_n\mu_n$ 为正测度，按像测度定义和单调求和即可得 $\pi_*\mu=\nu$。

---
