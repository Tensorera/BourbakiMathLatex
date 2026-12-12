## 题面

设 G 为局部紧群。证明：若 $\mathcal{K}(\mathrm{G})$ 对卷积是交换的，则 G 是交换群。（用正则化证明 $\mathcal{C}'(\mathrm{G})$ 是交换的，并把这一点应用到测度 $\varepsilon_{s}$ 上，其中 $s \in G$ 。）

## 解答

取非负连续近似单位 $(u_i)$，每项紧支承且 Haar 积分为一，支集收缩到 $e$。对任意 $\mu,\nu\in\mathcal C'(G)$，测度 $\mu*(u_i\beta)$、$\nu*(u_i\beta)$ 有连续紧支承密度，故由假设可交换。这些测度分别淡趋于 $\mu,\nu$，且所有支集处在一个共同紧集内（去掉指标开头部分），变差有统一上界。分离变量函数近似连续卷积核，给出卷积乘积的淡收敛，故 $\mu*\nu=\nu*\mu$。取 $\mu=\varepsilon_s,\nu=\varepsilon_t$，得 $\varepsilon_{st}=\varepsilon_{ts}$，即 $st=ts$。

---
