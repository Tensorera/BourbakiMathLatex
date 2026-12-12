## 题面

**第 31 题**

设 G 和 $G'$ 是两个 (N) 型李群（练习 29），$\Gamma$ 是 G 的离散子群且 $G/\Gamma$ 紧。证明每个同态 $f: \Gamma \to G'$ 都能唯一延拓为从 G 到 $G'$ 的李群态射（首先将 f 延拓到 $\tilde{\Gamma}$ 的饱和 $\Gamma$，并导出从李 Q-代数 $\log(\tilde{\Gamma})$ 到 $G'$ 的李代数的一个同态；参见练习 29）。

## 解答

令 $\Delta=\{(\gamma,f(\gamma)):\gamma\in\Gamma\}\subset G\times G'$ 为图子群。由幂零群的饱和性质，它的饱和 $\Delta^{\mathrm{sat}}$ 是子群。第一投影将它双射到 $\Gamma^{\mathrm{sat}}$：若 $x^m=\gamma\in\Gamma$，则 $(x,y)^m=(\gamma,f(\gamma))$ 恰在 $y$ 是 $f(\gamma)$ 的唯一 $m$ 次根时成立，所以有提升；若第一坐标为 $1$，第二坐标的某次幂为 $f(1)=1$，故第二坐标也是 $1$。于是饱和仍是一个图，给出 $f$ 在 $\Gamma^{\mathrm{sat}}$ 上的唯一延拓。

按第 II 章 §6 练习 4，该群同态对两侧取对数后是 $\mathbb Q$-Lie 同态。由练习 29(c)，$\log\Gamma^{\mathrm{sat}}$ 是 $L(G)$ 的 $\mathbb Q$-型，故它唯一实线性延拓为 $L(G)\to L(G')$，且双线性保证它保持括号。在两侧用指数及 BCH 公式即得李群态射 $G\to G'$。反之，任何此类延拓在 $\Gamma^{\mathrm{sat}}$ 上由唯一根决定，其上的对数又实张成 $L(G)$，故只能是这个态射。

---
