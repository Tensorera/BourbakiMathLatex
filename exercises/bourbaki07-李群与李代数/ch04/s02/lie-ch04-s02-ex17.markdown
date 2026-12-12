## 题面

**第 17 题**

沿用习题 15 和 16 的假设及记号。取 $\varphi \in \mathfrak{I}$，将典范室 $C$（属于 $A_0$，见 $\S 1$，习题 16）映到典范室 $C_e$（属于 $I$），并如习题 15 $d$）中那样，以 $N$ 表示公寓 $\varphi(A_0) \in \mathfrak{U}$ 在群 $G$ 中的稳定子群。对任意子集 $D$（属于 $A_0$），以 $B_D$ 表示 $G$ 中固定 $\varphi(D)$ 的所有点的子群：有 $B = B_C$ 且 $B \cap N = B_{A_0}$。

**a)** 设 $\alpha$ 是包含 C 的 $A_0$ 的一个半部。证明 $B_{\alpha}$ 在 I 中与 $\varphi(\alpha)$ 不同且其墙为 $\varphi(\alpha)$ 的墙 L 的半公寓集合上传递地作用（令 X 为这样的半公寓，F 为包含于 L 中的面板，$C'$ 为包含 F 的 $\varphi(\alpha)$ 的一个室；使用习题 16 c) 和习题 13 a) 证明存在 $g \in G$，使得 $g(X \cup \varphi(\alpha)) = \varphi(A_0)$ 且 $g(C') = C'$；证明 $g(F) = F$，并由 §1 习题 22 c) 推出 $g \in B_{\alpha}$。推出 $B_L$ 在墙为 L 的半公寓上二重传递地作用，且 $(B_L, B_{\alpha}, B_L \cap N)$ 是 Weyl 群阶为 2 的 Tits 系统（参见习题 7）。

**b)** 设 $D_{1}$ 和 $D_{2}$ 是 $A_{0}$ 的两个凸子集，满足 $C \subset D_{1} \subset D_{2}$，并且存在唯一的半部 $\alpha$（属于 $A_{0}$），使得 $D_{1} \subset \alpha$ 而 $D_{2} \not\subset \alpha$：于是 $D_{1} = D_{2} \cap \alpha$（§1，习题 21 c)）。证明 $B_{D_{1}} = B_{\alpha}B_{D_{2}}$，且 $B_{\alpha} \cap B_{D_{2}} = B \cap N$（考虑一个最短廊，其一个端点等于 C，另一个端点包含点 $a \in D_{2} - D_{1}$，证明存在两个相邻室 $C_{1}'$ 和 $C_{2}'$（属于 $A_{0}$），满足 $C_{1}' \subset D_{1}$、$C_{2}' \subset D_{2}$、$C_{2}' \not\subset D_{1}$，且 $C_{1}' \cap C_{2}'$ 包含于墙 $L'$（属于 $\alpha$）中。置 $C_{i} = \varphi(C_{i}')$、$F = \varphi(C_{1}' \cap C_{2}')$ 和 $L = \varphi(L')$。证明 $D_{1} \cup C_{2}'$ 的凸包等于 $D_{2}$。令 $b \in B_{D_{1}}$：则 $b(C_{1}) = C_{1}$，因而 $b(F) = F$ 且 $b(C_{2}) \neq C_{1}$。推出 $b(C_{2}) \cup L$ 的凸包是异于 $\varphi(\alpha)$ 且墙为 L 的半公寓 X，并且存在 $b' \in B_{\alpha}$，使得

$$
b ^ {\prime} (\varphi (A _ {0})) = X \cup \varphi (\alpha).
$$

证明 $b'b(a) = a$ 对所有 $a \in \varphi(\mathrm{D}_1 \cup \mathrm{C}_2')$ 成立，且 $b'b \in \mathrm{B}_{\mathrm{D}_2}$ 。

**c)** 令 $(\alpha_{i})_{1\leqslant i\leqslant q}$ 为包含 C 的 $A_0$ 的半部，并对其编号，使得映射

$$
j \mapsto \bigcap_ {1 \leqslant i \leqslant j} \alpha_ {i}
$$

$\mathbf{B} = \mathbf{B}_{\alpha_1} \ldots \mathbf{B}_{\alpha_q}$。证明若 $b_i, b_i' \in \mathbf{B}_{\alpha_i}$ 且 $b_1 \ldots b_q = b_1' \ldots b_q'$，则 $b_i' \in b_i(\mathbf{B} \cap \mathbf{N})$ 对 $1 \leqslant i \leqslant q$ 成立。

## 解答

记 $A=\varphi(A_0)$，$T=B\cap N$ 是 $A$ 的逐点稳定子（习题 15(d)）。

**a)** 由习题 16(c)，任何不同于 $D=\varphi(\alpha)$ 的同墙半公寓 $X$，与 $D$ 拼成公寓。该公寓与 $A$ 有公共室，故习题 13(a) 给一个固定两公寓交的 $G$ 元，将前者送到 $A$。它逐点固定 $D$，并把 $X$ 送到 $D$ 的公寓对侧。于是 $B_\alpha$ 对其他同墙半公寓传递。$N$ 有一元实现该墙反射；它逐点固定墙并交换 $A$ 中的两侧。结合前述传递性，$B_L$ 对全部同墙半公寓二重传递。厚性及习题 16(c) 给至少三个半公寓（过墙的第三室与同墙的对面板张成另一个）。$B_L\cap N$ 到模型 $W$ 的像为墙的逐点稳定子 $\{1,t\}$，核为 $T$。$B_\alpha$ 正是 $B_L$ 作用下稳定 $D$ 的群：若保持 $D$ 且固定墙，先固定一间含墙面板的室，再沿 $D$ 内的廊传播。习题 7 的秩一论证适用，$B_L\cap N$ 取代其中任一交换元生成的子群，因其交与商同样正规且 Weyl 阶为二。

**b)** 两凸集含基室，可用半部交描述。它们的约束半部恰只差 $\alpha$，于是 $D_1=D_2\cap\alpha$。取 $a\in D_2\setminus D_1$，从基室到含 $a$ 的室的最短廊全在 $D_2$，首次越过 $\alpha$ 就得到题给的相邻室 $C_1',C_2'$。加入 $C_2'$ 到 $D_1$ 后只去掉约束 $\alpha$，所以凸包为 $D_2$。

现取 $b\in B_{D_1}$。它固定 $F$ 及 $C_1$，且 $bC_2\ne C_1$。取 $F$ 在墙 $L$ 中的对面板 $F'$. $C_1$ 与 $F'$ 的唯一最近室在 $D$，因此也可从 $bC_2$ 和 $F'$ 张成另一侧半公寓。更具体地，取 $C_2$ 在 $A$ 的对室 $D_0$，它包含 $F'$ 并属于 $D$。从 $D_0$ 看，$F$ 的最近室为 $C_1$，故 $bC_2$ 仍与 $D_0$ 对置。其公寓含 $D_0,F$，因此含这二者凸包 $D$，而含 $bC_2$ 的对侧 $X$ 就是 $\operatorname{conv}(L\cup bC_2)$。由 a) 选 $h\in B_\alpha$，使 $h$ 把原对侧送到 $X$。这时 $hC_2=bC_2$，二者保编号并固定共同面板，故在 $C_2$ 逐点相同。又都固定 $\varphi(D_1)$，遂 $h^{-1}b$ 固定 $D_2$ 的像，因它固定生成凸包的点。故 $B_{D_1}=B_\alpha B_{D_2}$。最后 $\alpha\cup C_2'$ 的凸包是全公寓：有限公寓每个半部有一半的室，能包含 $\alpha$ 的半部只有它自身，而 $C_2'$ 排除它。故两个点态稳定子之交正是 $T$。

**c)** 令 $D_j=\bigcap_{i\le j}\alpha_i$，$D_0=A_0$。在任一步至少增加约束 $\alpha_j$，各步严格，总共只有 $q$ 个候选半部，故每步恰增加一个。由 b)，$B_{D_j}=B_{\alpha_j}B_{D_{j-1}}$，取逆也等于 $B_{D_{j-1}}B_{\alpha_j}$，两因子交为 $T$。又 $D_q=C$，由 §1 习题 21(c) 或基室本身凸，故所求积为 $B$。

逐项右陪集的唯一性原式一般不成立。正确结论是存在 $t_0=t_q=1$、$t_1,\ldots,t_{q-1}\in T$ 使 $b_i'=t_{i-1}^{-1}b_i t_i$。从最后一项比较两种分解，差落在 $B_{D_{q-1}}\cap B_{\alpha_q}=T$，移到前一因子再归纳，即得此结论。反例取 $\operatorname{GL}_3(\mathbf Q)$ 的坐标公寓，$T$ 为可逆对角矩阵。任一包含基室的半部以“指标 $i$ 在 $j$ 前”为条件，矩阵 $u=1+E_{ij}$ 逐点固定其中所有坐标子空间，却不正规化 $T$。任选相邻两因子，让后一因子中的 $b_{i+1}=u$，前一因子 $b_i=1$，取 $t\in T$ 使 $u^{-1}tu\notin T$。以 $b_i'=t,b_{i+1}'=t^{-1}u$ 替换，乘积相同，但 $b_{i+1}'\notin b_{i+1}T$。

---
