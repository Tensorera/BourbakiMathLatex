## 题面

**第 15 题**

设 A 是一个诺特环，B 是一个整 A-代数，只有有限多个极小素理想 $p_{1}, \ldots, p_{n}$。对于 $1 \leqslant i \leqslant n$，将 $q_{i}$ 定义为 $p_{i}$ 在 A 中的逆像，并假设 $\kappa(p_{i})$ 是 $\kappa(q_{i})$ 的有限扩张。则对于 B 的每个元素 x，Spec(B) 的拓扑子空间 V(x) 只有有限多个不可约分支。（将情形化归到 B 是整闭且包含 A 的情形，并使用习题 14。）

## 解答

$V(x)$ 是有限多个 $V(x)\cap V(\mathfrak p_i)$ 的并，故可分别将 $A,B$ 换成 $A/\mathfrak q_i,B/\mathfrak p_i$。这样 $A\subset B$ 都为整环，且 $\operatorname{Frac}B/\operatorname{Frac}A$ 有限。用 $D$ 表示在该扩张中的整闭包，则 $D$ 包含 $B$ 且在 $B$ 上整，故 $\operatorname{Spec}D\to\operatorname{Spec}B$ 是闭满射，并把 $V_D(x)$ 映满 $V_B(x)$。

环 $D$ 为 Krull 环（习题 14）。若 $x\ne0$，$xD$ 等于所有 $v_P(x)>0$ 的高度 $1$ 素理想的相应符号幂的交，且只有有限项；这直接由逐个比对赋值可见。故 $V_D(x)$ 是有限个不可约闭集 $V_D(P)$ 的并。若 $x=0$，$V_D(x)$ 本身不可约。不可约集的像仍不可约，结论随之下降到 $B$。

---
