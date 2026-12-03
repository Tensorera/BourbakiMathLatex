## 题面

设 G 是一个群，H 是 G 的一个正规子群。证明：若 a 是群代数 $\mathbf{A}^{(\mathbf{G})}$ 的由元素 ts - s（其中 t 遍历 H，s 遍历 G）生成的双边理想，则群代数 $\mathbf{A}^{(\mathbf{G}/\mathbf{H})}$ 同构于商代数 $\mathbf{A}^{(\mathbf{G})}/\mathbf{a}$ 。

## 解答

商群映射诱导满同态 $\pi:A^{(G)}\to A^{(G/H)}$，定义为 $s\mapsto sH$ 并作 $A$-线性延拓。每个 $ts-s$ 都被消去，故 $\mathfrak a\subseteq\ker\pi$。

若 $x=\sum_s a_s s\in\ker\pi$，则每个陪集中的系数和为零。对每个与 $x$ 的有限支集相交的陪集 $C$，取一个代表元 $s_C$。因为 $H$ 正规，同一陪集中的元素都可写为 $t s_C$，其中 $t\in H$。该陪集对 $x$ 的贡献因此为

$$
\sum_{s\in C}a_s s=\sum_{s\in C}a_s(s-s_C)\in\mathfrak a,
$$

其中用到了系数和为零。对有限多个陪集求和得到 $x\in\mathfrak a$。因此 $\ker\pi=\mathfrak a$，由同态基本定理得结论。

---
