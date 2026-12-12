## 题面

设 G 是 $R^{n}$ 的一个闭子群，H 是 G 的一个闭子群。则 G 是 H 与另一个闭子群 K 的直和，当且仅当 H 是 G 与某个向量子空间之交。（必要性用习题 5；为证充分性，对 G 与 H 适当地应用第 2 号的定理 2，并利用习题 3）。

## 解答

若 $G=H\oplus K$ 且 $H,K$ 闭，第 6 题给 $r(G)=r(H)+r(K)$。而 $\operatorname{span}G=\operatorname{span}H+\operatorname{span}K$，故两跨度交为零。于是 $H=G\cap\operatorname{span}H$。

反过来，设 $H=G\cap U$，其中 $U$ 是向量子空间。取第 5 题的共同分解 $G=V\oplus D$、$H=(H\cap V)\oplus(H\cap D)$。$H\cap V=U\cap V$ 是向量子空间，取向量补 $V_1$。由第 3 题，$H\cap D=U\cap D$ 在 $D$ 中有直和补 $D_1$，所以 $G=H\oplus(V_1\oplus D_1)$。后一项闭，因为 $G$ 的拓扑直和坐标中它是闭向量子空间与离散子群的乘积。

---
