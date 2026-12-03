## 题面

设 D 与 E 是中心包含 K 的体，V（相应地，W）是 D（相应地，E）上的一个向量空间。证明 $(\mathrm{D} \otimes_{\mathrm{K}} \mathrm{E})$ -模 $V \otimes_{K} W$ 是自由的。

## 解答

取 $D$ 空间 $V$ 和 $E$ 空间 $W$ 的基 $(v_i)_{i\in I}$、$(w_j)_{j\in J}$。将相应的自由模直和分解在 $K$ 上取张量积，由张量积与直和交换得到
$$
V\otimes_K W
\simeq\bigoplus_{(i,j)\in I\times J}(D\otimes_K E).
$$
这个同构是 $D\otimes_K E$ 线性的，因为每个分量的映射为 $(d\otimes e)\mapsto d v_i\otimes e w_j$（右模约定时从右乘）。故 $(v_i\otimes w_j)_{i,j}$ 为所求自由基。

---
