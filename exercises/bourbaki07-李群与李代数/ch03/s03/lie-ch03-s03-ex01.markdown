## 题面

**第 1 题**

设 $G$ 是一个李群，$G_1$ 和 $G_2$ 是 $G$ 的李子群。假设 $G_2$ 在 $G$ 中具有有限余维，且 $K$ 的特征为 0。则 $G_1 \cap G_2$ 是 $G$ 的李子群，其李代数为 $L(G_1) \cap L(G_2)$（仿照命题 29 及其推论 2 论证）。

## 解答

记 $\mathfrak g_i=L(G_i)$，$\mathfrak g=L(G)$。特征为零时，在单位邻域内可用指数作局部坐标，并且 $G_i$ 的指数由 $\exp_G$ 限制得到。由于 $G_i$ 是嵌入的李子群，缩小共同的指数坐标域后，$G_i$ 在其中恰对应 $\mathfrak g_i$。所以交集在单位附近对应 $\mathfrak g_1\cap\mathfrak g_2$。

因为 $\mathfrak g/\mathfrak g_2$ 有限维，限制投影 $\mathfrak g_1\to\mathfrak g/\mathfrak g_2$ 的像有限维。选取该像的基及其在 $\mathfrak g_1$ 中的提升，给出其核 $\mathfrak g_1\cap\mathfrak g_2$ 的一个连续线性补空间。$\mathfrak g_1$ 本身在 $\mathfrak g$ 中有拓扑补空间，合并得到交在 $\mathfrak g$ 中的补空间。故交集在单位附近是嵌入子流形，平移将此推广到所有点，证明它为李子群，且切李代数即所给交集。

---
