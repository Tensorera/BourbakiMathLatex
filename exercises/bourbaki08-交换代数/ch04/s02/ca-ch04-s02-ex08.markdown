## 题面

**第 8 题** ¶

设 A 是 Noether 环，E 是有限生成 A-模，F 是 E 的子模，m 是 A 的理想。设 $\mathbf{F} = \bigcap_{\mathfrak{p} \in \operatorname{Ass}(\mathbf{E}/\mathbf{F})} \mathbf{Q}(\mathfrak{p})$ 是 F 在 E 中的一个既约准素分解。证明 F 在 E 中对于 E 上的 m-进拓扑的闭包等于 $\bigcap_{\mathfrak{p} \in \Phi} \mathbf{Q}(\mathfrak{p})$ ，其中 $\Phi$ 是由 $\mathfrak{p} \in \operatorname{Ass}(\mathbf{E}/\mathbf{F})$ 中使 $\mathfrak{p} + \mathfrak{m} \neq \mathbf{A}$ 者组成的集。（先考虑 F 在 E 中是 p-准素的情形，并证明若 $\mathfrak{p} + \mathfrak{m} = \mathbf{A}$ ，则 F 在 E 中稠密；再借助 § 1 习题 15 及第 III 章 § 3 第 4 节定理 3 的推论 1 处理一般情形。）

## 解答

写 $S=1+\mathfrak m$。对 $E/F$ 用 Krull 交定理表明
$$
\overline F/F=\bigcap_{n\ge1}\mathfrak m^n(E/F)=\ker(E/F\to S^{-1}(E/F)).
$$
故闭包就是 $F$ 的 $S$-饱和。有限交的饱和等于各饱和之交（有限个见证分母可相乘）。若 $\mathfrak p+\mathfrak m\ne A$，则 $S\cap\mathfrak p=\varnothing$，各 $s\in S$ 在 $E/Q(\mathfrak p)$ 上单射，故该分量已饱和。若 $\mathfrak p+\mathfrak m=A$，选 $s\in S\cap\mathfrak p$，其某个幂消去有限生成的准素商，所以该分量的饱和为 $E$，即它稠密。保留下来的交恰为题给公式。

---
