## 题面

**第 22 题**

设 $G$ 是有限维连通实李群，且 $L(G)$ 是约化的。则 $G = (V \times S)/N$，其中 $V$ 是有限维实向量空间，其中 $S$ 是单连通半单实李群，且 $N$ 是 $V \times S$ 的中心离散子群。于是 $G/\overline{D^1}G$ 同构于 $V/\mathrm{pr}_1\overline{N}$。因此 $G/\overline{D^1}N$ 紧，当且仅当 $\mathrm{pr}_1\mathrm{N}$ 生成向量空间 $V$。

## 解答

写 $L(G)=\mathfrak z\oplus\mathfrak s$，其中 $\mathfrak z$ 中央，$\mathfrak s$ 半单。积分到单连通覆盖得到 $V\times S$，其中 $V$ 为 $\mathfrak z$ 的加法群，$S$ 单连通半单。覆盖核 $N$ 离散且中央，所以 $G=(V\times S)/N$。由于 $S=(S,S)$，$D^1G$ 的原像是 $\operatorname{pr}_1(N)\times S$。覆盖商映射开，故 $\overline{D^1G}$ 的原像是 $\overline{\operatorname{pr}_1(N)}\times S$。因此
$$
G/\overline{D^1G}\simeq V/\overline{\operatorname{pr}_1(N)} .
$$
这里闭包须取在投影之后，题面末句的商也应写作 $G/\overline{D^1G}$。有限维实向量空间的闭加法子群由一个向量子空间与其补方向的一个离散格直和组成，所以商紧当且仅当该子群张成 $V$。有限维线性子空间闭，故这等价于 $\operatorname{pr}_1(N)$ 张成 $V$。

---
