## 题面

**第 3 题**

设 G 是连通实或复李群. G 的中心 Z 是 G 的李拟子群, 且 L(Z) 是 L(G) 的中心.

## 解答

连通群由任一指数单位邻域生成。因此 $\operatorname{Ad}(g)=1$ 当且仅当 $g$ 与该邻域逐点交换，亦即 $g$ 中央。所以 $Z=\ker(\operatorname{Ad}:G\to\mathrm{GL}(L(G)))$。单位附近，经指数坐标，$\operatorname{Ad}(\exp X)=\exp(\operatorname{ad}X)$，而算子指数在零点附近可逆；故核对应于闭线性子空间 $\ker\operatorname{ad}$。这正是李拟子群在单位处的局部判准，且其李代数为 $\ker\operatorname{ad}$，即 $\mathfrak g$ 的中心。

---
