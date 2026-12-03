## 题面

**第 27 题** ¶

(a) 设 A 为带线性拓扑的交换环。对于 A 的每个乘性子集 S，令 $\mathrm{A}\{\mathrm{S}^{-1}\}$ 表示环 $\mathrm{S}^{-1}\mathrm{A}$ 的 Hausdorff 完备化，其拓扑的 0 的邻域基本系由理想 $\mathrm{S}^{-1}\mathrm{U}_{\lambda}$ 组成，其中 $(\mathrm{U}_{\lambda})$ 是 A 中由 A 的理想组成的 0 的邻域基本系。证明 $\mathrm{A}\{\mathrm{S}^{-1}\}$ 典范同构于环 $\mathrm{S}_{\lambda}^{-1}(\mathrm{A}/\mathrm{U}_{\lambda})$ 的逆极限，其中 $\mathrm{S}_{\lambda}$ 是 S 在 $\mathrm{A}/\mathrm{U}_{\lambda}$ 中的典范像。若 $\hat{\mathrm{A}}$ 是 A 的 Hausdorff 完备化，则 $\mathrm{A}\{\mathrm{S}^{-1}\}$ 典范同构于 $\hat{\mathrm{A}}\{\mathrm{S}'^{-1}\}$，其中 $\mathrm{S}'$ 是 S 在 $\hat{\mathrm{A}}$ 中的典范像。

**(b)** $A\{S^{-1}\}$ 约化为 0 的充要条件是：在 A 中，0 属于 S 的闭包。举出一个 A 是 Hausdorff 且完备、但 $S^{-1}A$ 关于 (a) 中定义的拓扑并非如此的例子。

**(c)** 对于每个连续同态 $u$，它从 $A$ 到完备 Hausdorff 的带线性拓扑环 $B$，若 $u(S)$ 由 $B$ 的可逆元组成，证明 $u = u' \circ j$，其中 $j: A \to A\{S^{-1}\}$ 是典范映射且 $u'$ 连续；此外 $u'$ 唯一确定。

**(d)** 设 $S_{1}$、$S_{2}$ 是 A 的两个乘性子集，$S_{2}^{\prime}$ 是 $S_{2}$ 在 $A\{S^{-1}\}$ 中的典范像；定义 $A\{(S_{1}S_{2})^{-1}\}$ 到 $A\{S_{1}^{-1}\}\{S_{2}'^{-1}\}$ 的典范同构。

**(e)** 设 $\mathfrak{a}$ 为 A 的开理想，$\mathfrak{a}\{\mathrm{S}^{-1}\}$ 为 $\mathrm{S}^{-1}\mathfrak{a}$ 关于 $\mathrm{S}^{-1}\mathrm{A}$ 上诱导拓扑的 Hausdorff 完备化；证明 $\mathfrak{a}\{\mathrm{S}^{-1}\}$ 被典范地识别为 $\mathrm{A}\{\mathrm{S}^{-1}\}$ 的一个开理想，且离散环 $\mathrm{A}\{\mathrm{S}^{-1}\} / \mathfrak{a}\{\mathrm{S}^{-1}\}$ 同构于 $\mathrm{S}^{-1}(\mathrm{A} / \mathfrak{a})$。反之，若 $\mathfrak{a}'$ 是 $\mathrm{A}\{\mathrm{S}^{-1}\}$ 的开理想，则其在 A 中的逆像 $\mathfrak{a}$ 是一个开理想，且 $\mathfrak{a}' = \mathfrak{a}\{\mathrm{S}^{-1}\}$。特别地，映射 $\mathfrak{p} \mapsto \mathfrak{p}\{\mathrm{S}^{-1}\}$ 将 A 中不与 S 相交的开素理想集递增双射到 $\mathrm{A}\{\mathrm{S}^{-1}\}$ 的开素理想集。

**(f)** 设 $p$ 为 $A$ 的开素理想，令 $S = A - p$。证明 $A\{S^{-1}\}$ 是局部环，其剩余域同构于 $A / p$ 的分式域。

**(g)** 对于每个元素 $f \in \mathbf{A}$，令 $\mathbf{A}_{(f)}$ 表示环 $\mathbf{A}\{\mathbf{S}_f^{-1}\}$，其中 $\mathbf{S}_f$ 是由 $f^n$（$n \geqslant 0$）组成的乘性集。若 $f$ 遍历乘性子集 $\mathbf{S}$（属于 $\mathbf{A}$），则 $\mathbf{A}_{(f)}$ 构成一个环的直接系统，其直接极限记为 $\mathbf{A}_{(\mathbf{S})}$（不带任何拓扑）；定义一个典范同态

$$
\mathrm{A} _ {\{\mathrm{S} \}} \rightarrow \mathrm{A} \{\mathrm{S} ^ {- 1} \}.
$$

若 $S = A - p$，其中 $p$ 是 $A$ 的开素理想，证明 $A_{(S)}$ 是局部环，典范同态 $A_{(S)} \to A\{S^{-1}\}$ 是局部同态，且 $A_{(S)}$ 与 $A\{S^{-1}\}$ 的剩余域典范同构（参见第二章，第 3 节，习题 16）。~

**(h)** 假设 A 上的拓扑是某个 A 的理想 m 的 m-进拓扑，A 是 Hausdorff 且完备的，且 $m/m^{2}$ 是有限生成的 (A/m)-模。证明若 $m' = m\{S^{-1}\}$，则 $A' = A\{S^{-1}\}$ 上的拓扑是 $m'$-进拓扑，$m' = mA'$，且 $m'/m'^{2}$ 是有限生成的 $A'/m'$-模（使用第 10 节命题 14）。若 A 是 Noether 环，则 $A'$ 也是 Noether 环。

## 解答

---
