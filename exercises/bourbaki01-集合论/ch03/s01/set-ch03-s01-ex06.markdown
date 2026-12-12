## 题面

设 E 和 F 是两个有序集，并设 $\mathcal{A}(\mathbf{E},\mathbf{F})$ 为乘积有序集 $F^{E}$ 的由E到F的递增映射组成的子集。

(a) 证明：若E、F、G是有序集，则有序集 $\mathcal{A}(\mathbf{E}, \mathbf{F} \times \mathbf{G})$ 与乘积有序集 $\mathcal{A}(\mathbf{E}, \mathbf{F}) \times \mathcal{A}(\mathbf{E}, \mathbf{G})$ 同构。

(b) 证明：若E、F、G是三个有序集，则有序集 $\mathcal{A}(\mathbf{E} \times \mathbf{F}, \mathbf{G})$ 与有序集 $\mathcal{A}(\mathbf{E}, \mathcal{A}(\mathbf{F}, \mathbf{G}))$ 同构。

(c) 如果 $\mathbf{E} \neq \emptyset$ ，那么 $\mathcal{A}(\mathbf{E}, \mathbf{F})$ 是格当且仅当 $\mathbf{F}$ 是格。

(d) 假设E和F均非空。则 $\mathcal{A}(\mathbf{E}, \mathbf{F})$ 是全序的，当且仅当下列条件之一成立：

(α) F 由单个元素组成；

(β) E 由单个元素组成且 F 是全序的；

(γ) E 和 F 都是全序的且 F 有两个元素。

## 解答

映射空间一律逐点有序。

**(a)** 给 $f:E\to F\times G$ 取两个坐标，得到一对递增映射；将两个坐标配对是逆映射。乘积序的定义说明它们都保序。

**(b)** 把 $h:E\times F\to G$ 送到 $x\mapsto [y\mapsto h(x,y)]$。对每个固定 $x$ 内层递增，对 $x$ 的变化外层逐点递增。反过来，若两个方向分别递增，则 $x\le x'$、$y\le y'$ 给出 $h(x,y)\le h(x',y)\le h(x',y')$，故乘积上递增。这两个互逆操作保持逐点比较。

**(c)** 若 $F$ 为格，逐点取并和交仍递增，并且给出映射格的上下确界。反向，取 $e_0\in E$。对 $F$ 中的 $a,b$，其两个常值映射在 $\mathcal A(E,F)$ 中有上确界 $u$。$u(e_0)$ 是 $a,b$ 的上界，而且任何共同上界 $c$ 的常值映射都在 $u$ 之上，所以 $u(e_0)\le c$，即为上确界。下确界同理。

**(d)** 常值映射迫使 $F$ 全序。如果 $F$ 有两个元素 $0<1$，而 $E$ 有不可比的 $x,y$，主上集 $\uparrow x,\uparrow y$ 的示性函数取值 $0,1$，是互不可比的递增映射，所以当 $F$ 不止一元时 $E$ 也必须全序。若此时 $E$ 至少两元、$F$ 至少三元，取 $x<y$ 以及 $a<b<c$。以 $\uparrow y$ 为分界，定义低处取 $a$、高处取 $c$ 的递增映射，它和常值 $b$ 互不可比。故必要条件只剩题给三种。充分性中，$F$ 单点或 $E$ 单点直接；当 $E$ 全序而 $F$ 二元时，递增映射对应 $E$ 的上集，而一条全序上的上集两两按包含可比。

---
