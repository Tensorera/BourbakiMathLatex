## 题面

**第 1 题**

设 G 是有限维连通实或复李群。设 H 和 L 是 G 的李子群，满足 HL = G。证明典范映射 $G \rightarrow G/H$ 和 $G \rightarrow G/L$ 定义出解析流形的一个同构

$$
\mathrm{G} / (\mathrm{H} \cap \mathrm{L}) \rightarrow (\mathrm{G} / \mathrm{H}) \times (\mathrm{G} / \mathrm{L}).
$$

## 解答

对 $G/H\times G/L$ 取 $G$ 的对角左作用。它传递：给定 $(aH,bL)$，将 $a^{-1}b$ 写成 $hl$（$h\in H,l\in L$），则 $ah=bl^{-1}$ 同时属于这两个陪集。$(H,L)$ 的稳定子恰为 $H\cap L$。因而题给映射是双射，且由典范投影的解析截面知它解析。

其轨道映射 $G\to G/H\times G/L$ 的秩为常数，因为平移与作用都由解析自同构给出。这个轨道映射满射，故必为满秩：有限维连通李群被可数多个坐标域覆盖，若秩处处不足，则由常秩定理（或 Sard 定理），其像在任何目标坐标域中具有零测度，不能覆盖该域。这一论证对复李群用底层实流形即可。该满射次浸入在单位元处的核为 $\mathfrak h\cap\mathfrak l=\operatorname{Lie}(H\cap L)$，后者也可直接由该轨道映射的单位纤维读出。故题给双射在单位陪集处的切映射为同构，在任一点则用等变性得到同样结论。解析逆函数定理给出各局部解析逆，遂拼成全局解析逆。

---
