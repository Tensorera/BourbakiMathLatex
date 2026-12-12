## 题面

**第 15 题** ¶

(a) 设 a 为一个李代数，b 为 a 的子代数，c 为 b 的理想，z 为 c 在 a 中的中心化子。则 [b, b] ⊂ z。推出 b + z 是 a 的子代数，且 z 是其中的理想。

**(b)** 设 g 为一个李代数，a 为 g 的次不变子代数，b 为 a 的理想。若 b 在 a 中的中心化子以及 a 在 g 中的中心化子均为零，则 $\mathfrak{z}$（$\mathfrak{b}$ 在 $\mathfrak{g}$ 中的中心化子）为零。（令 $\mathfrak{b} = \mathfrak{a} + \mathfrak{z}$，由 $(a)$ 可知它是子代数；$\mathfrak{a}$ 在 $\mathfrak{b}$ 中次不变；若 $\mathfrak{z} \neq \{0\}$，则 $\mathfrak{a} \neq \mathfrak{h}$，因而 $\mathfrak{a}$ 是 $\mathfrak{a}'$ 的理想，其中 $\mathfrak{a} \neq \mathfrak{a}' \subset \mathfrak{b}$；取 $a' \in \mathfrak{a}'$、$a' \notin \mathfrak{a}$，并令 $a' = a + z$，其中 $a \in \mathfrak{a}$、$z \in \mathfrak{z}$、$z \neq 0$；证明 $[z, \mathfrak{a}]$ 包含于 $\mathfrak{a}$ 且与 $\mathfrak{b}$ 交换，于是 $[z, \mathfrak{a}] = \{0\}$，矛盾。)

**(c)** 设 $\mathfrak{g}$ 为中心为零的李代数，$\mathfrak{D}_1$ 为 $\mathfrak{g}$ 的导子李代数，$\mathfrak{D}_2$ 是 $\mathfrak{D}_1, \ldots, \mathfrak{g}$ 的导子李代数，后者被识别为 $\mathfrak{D}_1$ 的理想，$\mathfrak{D}_1$ 被识别为 $\mathfrak{D}_2, \ldots$ 的理想，……（参见练习 12 (b)）。利用 (b) 和练习 12 (b)，证明 $\mathfrak{g}$ 在 $\mathfrak{D}_i$ 中的中心化子对所有 $i$ 均为零。（关于本练习的后续内容，参见 § 4，练习 15。）

## 解答

**(a)** 原文的包含式是 $[\mathfrak z,\mathfrak b]\subseteq\mathfrak z$。事实上对 $z\in\mathfrak z,\ b\in\mathfrak b,\ c\in\mathfrak c$，有
$$
[[z,b],c]=[z,[b,c]]-[b,[z,c]]=0
$$
因为 $[b,c]\in\mathfrak c$。中心化子自身是子代数，故 $\mathfrak b+\mathfrak z$ 是子代数且 $\mathfrak z$ 是其理想。题面照字面读的 $[\mathfrak b,\mathfrak b]\subseteq\mathfrak z$ 在 $\mathfrak a=\mathfrak b=\mathfrak c=\mathfrak{sl}_2(\mathbb Q)$ 时不成立。

**(b)** 置 $\mathfrak h=\mathfrak a+\mathfrak z$。由（a）它是子代数。把从 $\mathfrak g$ 到 $\mathfrak a$ 的次不变链逐项与 $\mathfrak h$ 相交，得到从 $\mathfrak h$ 到 $\mathfrak a$ 的链。若 $\mathfrak z\ne0$，由 $\mathfrak a\cap\mathfrak z=0$ 知链末端有一项 $\mathfrak a'$ 真包含 $\mathfrak a$ 且以 $\mathfrak a$ 为理想。取 $a'\in\mathfrak a'\setminus\mathfrak a$，写成 $a+z$。则 $0\ne z\in\mathfrak a'\cap\mathfrak z$，所以 $[z,\mathfrak a]\subseteq\mathfrak a$。又对 $x\in\mathfrak a,\ b\in\mathfrak b$，$[[z,x],b]=[z,[x,b]]-[x,[z,b]]=0$。因此 $[z,\mathfrak a]\subseteq\mathfrak a\cap\mathfrak z=0$，与 $\mathfrak a$ 在 $\mathfrak g$ 中的中心化子为零矛盾。

**(c)** 记 $\mathfrak D_0=\mathfrak g$。第 12 题（b）递归给出相邻包含 $\mathfrak D_j\triangleleft\mathfrak D_{j+1}$，且 $\mathfrak D_j$ 在 $\mathfrak D_{j+1}$ 中的中心化子为零。固定 $i$，从 $\mathfrak D_{i-1}$ 向下归纳：若 $\mathfrak D_j$ 在 $\mathfrak D_i$ 中的中心化子为零，对 $(\mathfrak D_i,\mathfrak D_j,\mathfrak D_{j-1})$ 应用（b），即可下降一层，直到 $\mathfrak D_0$。

---
