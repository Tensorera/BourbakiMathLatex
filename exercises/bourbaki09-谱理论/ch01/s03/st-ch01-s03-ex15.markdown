## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 A 与 B 为交换幺 Banach 代数，$\varphi$ 为 A 到 B 的保单位元态射，$(x_{\lambda})_{\lambda \in \Lambda}$ 为 A 中一族元素，使得由诸 $x_{\lambda}$ 生成的 A 的闭全子代数等于 A。为使 $\mathsf{X}(\varphi)$ 是满射的，充要条件是 $\mathrm{Sp}_{\mathrm{A}}^{\Lambda}((x_{\lambda})) = \mathrm{Sp}_{\mathrm{B}}^{\Lambda}((\varphi (x_{\lambda})))$。（利用 I，第 41 页第 6 节的图 (1)，其中右端的箭头由 I，第 43 页的命题 12 知是双射。）

## 解答

把 $X(A)$ 映到 $\mathbb C^\Lambda$，记录所有 $x_\lambda$ 的字符值。它的像就是联合谱；且该映射单射，因为两个字符若在生成族相同，则在由加法、乘法和可逆元素的逆生成的含幺全子代数上相同，再由连续性延到其闭包。对 $B$ 同样记录 $\varphi(x_\lambda)$ 的值，像为 $B$ 中的联合谱，而该映射经 $X(\varphi)$ 与前一个映射复合。因前一映射单射，两个像相等当且仅当 $X(\varphi)$ 满射。

---
