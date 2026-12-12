## 题面

**第 10 题**

令 $\mathbf{R}_d$ 为带离散流形结构的群 $\mathbf{R}$。令 $\mathrm{H}$ 为实李群 $\mathbf{R} \times \mathbf{R}_d$。令 $\mathrm{U}$ 为 $\mathrm{H}$ 中形如 $(x, x)$ 或形如 $(x, -x)$ 的元素集合，其中 $x \in \mathbf{R}$。于是 $\mathrm{U}$ 是 $\mathrm{H}$ 的李子群芽，$\mathrm{U}$ 是离散的，$\mathrm{G}$ 是 $\mathrm{H}$ 的由 $\mathrm{U}$ 生成的子群，且等于 $\mathrm{H}$；命题 22 的推论在 $\mathrm{G}$ 上定义的李群结构是离散群结构。

## 解答

在 $\mathbb R\times\mathbb R_d$ 中每个固定第二坐标的纤维是开集，且 $U$ 在该纤维至多有两点；因此 $U$ 离散，并在单位附近只有单位。其局部芽便是平凡李子群的芽（每个点附近也为零维嵌入子流形）。

对任意 $(a,b)\in H$，写
$$
(a,b)=(u,u)+(v,-v),\qquad u=(a+b)/2,\quad v=(a-b)/2.
$$
于是 $U$ 生成整个抽象群 $H$。命题 22 推论给出的群结构以 $U$ 中单位的邻域为单位邻域；其中单点 $\{(0,0)\}$ 已开。平移后每个单点都开，故所得结构为离散李群结构。

---
