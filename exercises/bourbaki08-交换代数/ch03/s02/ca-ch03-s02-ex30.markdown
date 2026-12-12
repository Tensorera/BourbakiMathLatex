## 题面

**第 30 题**

设 K 为无限交换域，A 为二元不定元的形式幂级数环 $K[[X,Y]]$，它是完备的 Hausdorff Noether 局部环。定义 A 的一个乘性子集 S，使得 $S^{-1}A$ 不是半局部环（若 $(\lambda_{n})$ 是 K 中互异元素的无限序列，考察 A 的素理想 $p_{n}=A(X+\lambda_{n}Y)$）。

## 解答

取互异的 $\lambda_n\in K$，令 $\mathfrak p_n=(X+\lambda_nY)$，并设 $S=A\setminus\bigcup_n\mathfrak p_n$。因各 $\mathfrak p_n$ 素，$S$ 为乘性集。将 $X=-\lambda_nY$ 代入得 $A/\mathfrak p_n\simeq K[[Y]]$，故含 $\mathfrak p_n$ 的更大素理想只有 $\mathfrak m=(X,Y)$。但 $Y$ 不在任何 $\mathfrak p_n$ 内，所以 $\mathfrak m$ 与 $S$ 相交。因而每个 $\mathfrak p_n$ 的扩张都是 $S^{-1}A$ 的极大理想，且按局部化的素理想对应彼此不同。极大理想有无穷多个，故不半局部。

---
