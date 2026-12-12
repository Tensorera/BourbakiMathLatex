## 题面

**第 22 题** ¶

(a) 设 A 是一个 Noether 整环，其每个素理想  都是极大理想，因此每个理想 a  都能唯一写$\prod_{i} q_{i}$$p_{i}$er 整环，其每个素理想  都是极大理想，因此每个理想 a  都能唯一写成相对于包含 a 的不同素理想 p＿i 的准素理想之积 。

$\mathfrak{a}$ 设  是  中的$\mathbf{A}$$\mathfrak{b}$  $\neq 0$$\mathbf{A}$ 设  是  中的可逆理$\mathfrak{c}$$\mathfrak{b} + \mathfrak{c} = \mathbf{A}$$\mathfrak{ac}$设  是  中的可逆$(\mathfrak{p}_i)_{1 \leqslant i \leqslant n}$理想， 是 $\mathbf{A}$$\mathfrak{r}_i = \prod_{j \neq i} \mathfrak{p}_j$$\mathfrak{a} = \sum_i \mathfrak{ar}_i$$\bigcap_i \mathfrak{ar}_i = \mathfrak{ap}_1\mathfrak{p}_2 \ldots \mathfrak{p}_n$设  是  中的可逆理想， 是  中任意的  理想；证明$x \in \mathfrak{a}$$x^{-1}\mathfrak{a} + \mathfrak{b} = \mathbf{A}$ 是$\mathfrak{a}$  中的可逆理想， 是  中任意的  理想；证明存在理想 ，使得 ，且  是主理想（注意：若  是  的有限个互异极大理想组成的族，且记 ，则 ，且 ；使用第二章，§ 1，第 2 节，命题 6，推出存在元素 ，使得 。）推出  由两个元素生成（参见习题 1）。

**(b)** 设 K 是一个域，A 是形式幂级数环 $K[[T]]$ 的子环，由形如 $a_{0} + T^{n}P(T)$ 的级数组成，其中 $a_{0} \in K$、$P(T) \in K[[T]]$，对给定整数 n 而言。证明 A 是一个 Noether 局部整环，只有一个素理想 $m \neq 0$，但 m 的生成系的最小基数是 n。

## 解答

**(a)** 这里的条件是每个**非零**素理想极大。对非零真理想，Noether 准素分解中的各根均为极大理想，故没有浸入分量；各分量是在相应极大理想处局部化再收缩所得，因而唯一。不同极大理想的准素分量互素，所以其交也是其积。

设 $\mathfrak p_1,\ldots,\mathfrak p_r$ 是含 $\mathfrak b$ 的极大理想，只有有限个。$\mathfrak a$ 可逆，故 $\mathfrak a_{\mathfrak p_i}$ 主且自由秩一，纤维 $\mathfrak a/\mathfrak p_i\mathfrak a$ 是一维的。用互素极大理想的模版中国剩余定理，取 $x\in\mathfrak a$，使其在每个纤维的像都是非零的（若列表为空，任取 $0\ne x\in\mathfrak a$）。于是 $x$ 在每个 $\mathfrak p_i$ 处生成 $\mathfrak a_{\mathfrak p_i}$。令 $\mathfrak c=x\mathfrak a^{-1}$；它是整理想，因为 $x\in\mathfrak a$，并且 $\mathfrak a\mathfrak c=Ax$。在每个 $\mathfrak p_i$ 处，$\mathfrak c$ 局部化为单位理想，故它不包含于任何含 $\mathfrak b$ 的极大理想，即 $\mathfrak c+\mathfrak b=A$。

最后任选 $0\ne x_0\in\mathfrak a$，在含 $x_0$ 的有限个极大理想处按上一段同时选出生成元 $y\in\mathfrak a$。在其余极大理想处 $x_0$ 已是单位，从而生成 $\mathfrak a$ 的局部化。因此 $(x_0,y)$ 与 $\mathfrak a$ 在所有极大理想处相同，故二者相等。

**(b)** 对 $n\ge1$，令 $V=K[[T]]$，则 $A=K+T^nV$ 是 $K[[T^n]]$ 上的有限模，例如用 $1,T^{n+1},\ldots,T^{2n-1}$ 生成，故 Noether。常数项非零的元在 $A$ 内可逆，故其极大理想为 $\mathfrak m=T^nV$。$V$ 整于 $A$（是由 $1,T,\ldots,T^{n-1}$ 生成的有限 $A$-模），而 $V$ 只含零理想和一个非零素理想，故由上升定理 $A$ 也只有这两个素理想。最后 $\mathfrak m^2=T^{2n}V$，所以 $\mathfrak m/\mathfrak m^2$ 由 $T^n,\ldots,T^{2n-1}$ 的像组成 $n$ 维的 $K$-空间。由 Nakayama 或直接按次数分离，$\mathfrak m$ 的最小生成元数为 $n$。若 $n=0$，题列环成为 $V$，最小生成元数为 $1$，因此结论按正整数 $n$ 理解。

---
