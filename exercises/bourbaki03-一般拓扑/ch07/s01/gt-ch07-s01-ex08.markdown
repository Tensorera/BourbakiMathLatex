## 题面

a) 设 H、K 是 $R^{n}$ 的两个闭子群。证明：若 $r(\mathrm{H}) + r(\mathrm{K})$ 等于 $r(\mathrm{H} \cap \mathrm{K}) + r(\mathrm{H} + \mathrm{K})$ ，则 $H + K$ 在 $R^{n}$ 中是闭的。[利用习题 7 与所给假设，化归为 H、K 与 $H \cap K$ 都生成同一向量子空间的情形；若 V（相应地 W）表示包含在 H（相应地 K）中的最大子空间，则借助习题 5 证明 V 由 $V \cap K$ 生成，W 由 $W \cap H$ 生成；最后利用习题 7，把 $H \cap K$ 分解为 $H \cap K \cap (V + W)$ 与一个离散群的直和。]

b) 由 a) 与习题 6 推出：若 H 与 K 是 $R^{n}$ 的两个闭子群，使得 $H + K$ 是闭子群，则 $H^{*} + K^{*}$ 也是闭子群。

c) 由 b) 推出：若 H 与 K 是 $R^{n}$ 的两个闭子群，使得 $d(\mathrm{H}) + d(\mathrm{K}) = d(\mathrm{H} \cap \mathrm{K}) + d(\overline{\mathrm{H} + \mathrm{K}})$ ，则子群 $H + K$ 是闭的。

## 解答

**(a)** 记 $A=\operatorname{span}_{\mathbf R}H$、$B=\operatorname{span}_{\mathbf R}K$、$L=H\cap K$。按秩为实跨度的维数，题设等价于 $A\cap B=\operatorname{span} L$。记 $V,W$ 分别为 $H,K$ 的向量部分，令 $\pi$ 为模 $V+W$ 的向量商。

先证 $\pi H$ 离散。第 5 题应用于 $K\supset L$，取同时适配的向量补，给出
\[
W\cap\operatorname{span}L=\operatorname{span}(W\cap L).
\]
因为 $W\subset B$，遂有 $A\cap W=\operatorname{span}(H\cap W)$。所以
\[
A\cap(V+W)=V+(A\cap W)=V+\operatorname{span}(H\cap W).
\]
模掉 $V$ 后，$H/V$ 是在 $A/V$ 中满秩的格，上式说明 $\pi$ 的剩余核由格向量张成。格模去由格向量张成的向量子空间，其像仍是离散格：用第 3 题分裂格与核的交，再用第 2 题知其补格的实跨度与核直和。故 $\pi H$ 离散，$\pi K$ 对称地也离散。

由于 $V\subset H$、$W\subset K$，由 $\pi h=\pi k$ 可写 $h-v=k+w\in L$，所以 $\pi H\cap\pi K=\pi L$。同一论证对 $A,B$ 给出 $\pi A\cap\pi B=\pi(A\cap B)=\operatorname{span}\pi L$。因此 $\pi H+\pi K$ 的有理秩和实跨度维数相等：前者用两离散格的有理跨度及第 4 题中的交公式，后者用实跨度公式。该群又有限生成，取一组实基格向量，等秩意味着每个生成元在它下的坐标有理；清除有限个分母即知此群离散。其在 $\pi$ 下的原像就是 $H+K$，因为 $V+W\subset H+K$。故 $H+K$ 闭。

**(b)** 对闭群 $D$，伴随群满足 $r(D^*)=n-d(D)$，且 $D^{**}=D$。还有 $H^*\cap K^*=(H+K)^*$ 与 $\overline{H^*+K^*}=(H\cap K)^*$。取闭包不改变实跨度。由第 6 题的 $d$ 等式，得到
\[
r(H^*)+r(K^*)=r(H^*\cap K^*)+r(H^*+K^*).
\]
因此由 (a)，$H^*+K^*$ 闭。

**(c)** 在上述秩计算中，即使 $H+K$ 尚不知闭，也有 $(H+K)^*=(\overline{H+K})^*$。所以题给的 $d$ 等式同样推出 $H^*+K^*$ 闭。再把 (b) 应用于 $H^*,K^*$，其双伴随为 $H,K$，给出 $H+K$ 闭。

---
