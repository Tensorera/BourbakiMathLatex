## 题面

**第 4 题**

设 K 为域，F 是 K 的赋值环的集合，按包含关系全序。证明 F 中各环的交是 K 的赋值环。

## 解答

令 $V=\bigcap_{U\in\mathcal F}U$。取 $x\in K^\times$。若 $x\in V$，满足判准；否则取 $U_0\in\mathcal F$ 不含 $x$，则 $x^{-1}\in U_0$。若 $U\supseteq U_0$，它含 $x^{-1}$；若 $U\subseteq U_0$，它不含 $x$，由赋值环判准也含 $x^{-1}$。故 $x^{-1}\in V$。交为子环，已满足赋值环判准，故结论成立。

---
