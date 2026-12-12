## 题面

**第 3 题**

设 A 是 Noether 环，M 是有限生成 A-模。设 Q 是 M 中的 p-准素子模。诸整数 $n \geqslant 1$ 中使 $p^{n}M \subset Q$ 者的下确界称为 Q 在 M 中的指数，记作 $e(M/Q)$ 。

设 $(Q_{\lambda})_{\lambda \in L}$ 是 M 中的一族 $p$ -准素子模。要使 $Q = \bigcap_{\lambda \in L} Q_{\lambda}$ 在 M 中是 p-准素的，必须且只需族 $(e(\mathbf{M}/\mathbf{Q}_{\lambda}))_{\lambda\in\mathbf{L}}$ 有上界；此时 $e(\mathbf{M}/\mathbf{Q})\geqslant e(\mathbf{M}/\mathbf{Q}_{\lambda})$ 对所有 $\lambda\in L$ 成立。

## 解答

设指标族非空。$M/Q$ 自然嵌入 $\prod_\lambda M/Q_\lambda$，所以任意 $s\notin\mathfrak p$ 在 $M/Q$ 上乘法单射。若指数统一至多 $n$，则 $\mathfrak p^nM\subseteq Q_\lambda$ 对所有 $\lambda$ 成立，故 $\mathfrak p^nM\subseteq Q$。由此 $M/Q$ 非零，且恰有一个伴随素理想 $\mathfrak p$，所以 $Q$ 为 $\mathfrak p$-准素。反向若 $Q$ 准素，有限生成 Noether 模的准素性给某个幂 $\mathfrak p^nM\subseteq Q$，于是每个指数不超过它。更确切地，$e(M/Q)$ 等于这些指数的上确界，因为幂包含于交恰当它包含于每个因子。若允许空族，空交为 $M$，结论须排除这一平凡情形。

---
