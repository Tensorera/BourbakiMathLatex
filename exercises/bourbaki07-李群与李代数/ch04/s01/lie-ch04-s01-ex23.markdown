## 题面

**第 23 题**

沿用习题 16 的记号。令 $\operatorname{Aut}(A)$ 为公寓 $A$ 的自同构群。证明：若 $\varphi \in \operatorname{Aut}(A)$，则 $\varphi$ 置换 $A$ 的墙，并且 $\varphi t\varphi^{-1} \in T$ 对所有 $t \in T$ 成立（使用习题 18）。推出 $W$（视为 $\operatorname{Aut}(A)$ 的一个子群）是正规子群，且 $\operatorname{Aut}(A)$ 是自同构子群 $E$（保持室 $C$）与 $W$ 的半直积。证明 $\operatorname{Aut}(A)$ 在 $W$ 上的作用给出从 $E$ 到 Coxeter 系统 $(W, S)$ 的自同构群的同构，或者给出该 Coxeter 图 $(W, S)$ 的自同构群的同构（另参见习题 19）。

## 解答

公寓自同构搬运相邻室与面板，因此按习题 18(b) 搬运其唯一非平凡反射，并搬运该反射的固定墙。每个 $t\in T$ 是某面板反射，故 $\varphi T\varphi^{-1}=T$，所以生成子群 $W$ 正规。每个自同构可先左乘唯一的 $W$ 元使其保持 $C$；$W$ 与室稳定子 $E$ 交平凡，得到 $\operatorname{Aut}(A)=W\rtimes E$。

保持 $C$ 的自同构把 $C$ 的面板反射集合 $S$ 置换，故给出 Coxeter 系统自同构。若它在 $S$ 上恒等，则保持所有邻室，从而固定 $C$ 中各面板的缺顶点，逐点固定 $C$，故恒等。反过来由 Coxeter 系统自同构 $\alpha$ 定义 $wW^{(s)}\mapsto\alpha(w)W^{(\alpha(s))}$，它保持 $C$ 且实现所给自同构。最后，$S$ 的置换保持各对的阶当且仅当保持带标号 Coxeter 图，并由群表示延拓。因此两种目标自同构群均给出同构。

---
