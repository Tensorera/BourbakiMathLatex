## 题面

a) 设 E 是域 K 的有限次可分扩张，N 是由 E 生成的 K 的伽罗瓦扩张。若 $\alpha$ 是 N 的一个元素，其共轭元构成 N 在 K 上的正规基，且 $\beta = \operatorname{Tr}_{\mathbb{N}/\mathbb{E}}(\alpha)$ ，证明 $\operatorname{E} = \operatorname{K}(\beta)$ .

b) 设 N 是 K 的有限次伽罗瓦扩张，且令 $\alpha$ 为 N 的一个元素，其共轭元在 K 上构成一个正规基。若 L 是 N 的一个在 K 上伽罗瓦的子扩张，且 $\beta = \mathrm{Tr}_{\mathbb{N}/\mathbb{L}}(\alpha)$ ，证明 $\beta$ 的共轭元构成 L 在 K 上的一个正规基。

c) 设 L、M 是 K 的两个有限次伽罗瓦扩张，使得 $L \cap M = K$ ；设 $\alpha$ （相应地 $\beta$ ）是 L（相应地，M）中的一个元素，其在 K 上的共轭元构成 L（相应地，M）在 K 上的一个正规基；证明 $\alpha\beta$ 的在 K 上的共轭元构成 $\mathrm{K}(\mathrm{L} \cup \mathrm{M})$ 的一个正规基.

## 解答

令 $G=\operatorname{Gal}(N/K)$、$H=\operatorname{Gal}(N/E)$。$\beta=\sum_{h\in H}h(\alpha)$，所以对 $g\in G$，$g\beta$ 是正规基中由左陪集 $gH$ 标记的元素之和。不同陪集的支撑不交，因此这些和两两不同且线性无关。

**(a)** $\beta$ 的稳定子恰为 $H$，由 Galois 对应得 $K(\beta)=E$。

**(b)** 对 $L$ 做相同计算，$H=\operatorname{Gal}(N/L)$ 此时正规。陪集和都在 $L$ 中且共 $[L:K]$ 个，故由独立性组成 $L$ 的正规基。

**(c)** $L,M$ 是 Galois 且相交为 $K$，故线性不交，其复合域的 Galois 群限制为两群的直积。$\alpha\beta$ 的共轭就是两正规基间的各乘积。由张量积识别，这正是两个基的张量积基，因此为正规基。

---
