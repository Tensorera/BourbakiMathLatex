## 题面

设 $G$ 是一个加法群，$(P_{\alpha})$ 是 $G$ 的非空子集族，使得 $P_{\alpha} + P_{\alpha} \subset P_{\alpha}$ 且 $P_{\alpha} \cap (-P_{\alpha}) = \{0\}$ ；设 $G_{\alpha}$ 表示在 $G$ 上取 $P_{\alpha}$ 为正元素之集所得到的序群。证明 $P + P \subset P$ 且 $P \cap (-P) = \{0\}$ ，其中 $P = \bigcap_{\alpha} P_{\alpha}$ ；如果 $H$ 是在 $G$ 上取 $P$ 为

正元素之集所得到的序群，证明 H 同构于诸 $G_{\alpha}$ 的乘积的对角子群。

## 解答

若 $x,y\in P$，则对每个 $\alpha$ 有 $x+y\in P_\alpha$，故 $x+y\in P$。若 $x,-x\in P$，则 $x$ 在每个 $P_\alpha\cap(-P_\alpha)$ 中，因而 $x=0$。每个锥都含 $0$，于是 $P\cap(-P)=\{0\}$。对角同态 $x\mapsto(x)_\alpha$ 是群同构到对角子群，而 $(x)_\alpha\le(y)_\alpha$ 当且仅当 $y-x$ 属于全部 $P_\alpha$，也就是 $x\le_H y$。这里按题意指标族非空。

---
