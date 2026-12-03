## 题面

设 $(\mathbf{K}_i)_{i\in I}$ 是一个域族。对每个子集 $J$ ⊂ $I$ ，设 $e_J$ 表示乘积 $\mathbf{K} = \prod_{i\in I}\mathbf{K}_i$ 中这样的元素：它的第 $i$ 个分量当 $i\in J$ 时等于 0，而当 $i\in I - J$ 时等于 1。

(a) 设 $x = (x_{i})$ 是 $\mathbf{K}$ 的一个元素，$J(x)$ 为元素 $i \in I$ 中使 $x_{i} = 0$ 者组成的集合。证明存在一个可逆元素 $u$ （在 $\mathbf{K}$ 中），使得 $x = ue_{J(x)} = e_{J(x)}u$ 。

(b) 设 $\mathfrak{a}$ 是 $\mathbf{K}$ 的一个异于 $\mathbf{K}$ 的左（相应地，右）理想。设 $\mathfrak{F}_{\mathfrak{a}}$ 为子集 $\mathbf{J}$ （属于 $\mathbf{I}$ 且满足 $e_{J} \in \mathfrak{a}$）组成的集合。证明 $\mathfrak{F}_{\mathfrak{a}}$ 具有下列性质：

$(b_{1})$ 若 $\mathbf{J} \in \mathfrak{F}_{\mathfrak{a}}$ 且 $\mathbf{J}' \supset \mathbf{J}$ ，则 $\mathbf{J}' \in \mathfrak{F}_{\mathfrak{a}}$ 。

$(b_{2})$ 若 $\mathrm{J}_1, \mathrm{J}_2 \in \mathfrak{F}_{\mathfrak{a}}$ ，则 $\mathrm{J}_1 \cap \mathrm{J}_2 \in \mathfrak{F}_{\mathfrak{a}}$ 。

$$
\left(b _ {3}\right) \varnothing \notin \mathfrak {F} _ {\mathfrak {a}}.
$$

证明 $x \in \mathfrak{a}$ 等价于 $J(x) \in \mathfrak{F}_{\mathfrak{a}}$ （利用 (a)）。由此推出 $\mathfrak{a}$ 是一个双边理想。

(c) I 的一个子集族称为滤子，如果它满足上述性质 $(b_{1})$ , $(b_{2})$ , $(b_{3})$ （参见《一般拓扑学》I，§6）。证明映射 $\mathfrak{a} \mapsto \mathfrak{F}_{\mathfrak{a}}$ 是 K 的异于 K 的理想之集到 I 的滤子之集上的一个严格递增双射。\*证明 a 是极大的当且仅当 $\mathfrak{F}_{\mathfrak{a}}$ 是一个超滤子。\*

(d) \*设 $\mathfrak{F}$ 是素数集合 $P$ 上的一个非平凡超滤子，$a$ 为环 $\mathbf{K} = \prod_{p \in P} \mathbf{Z}/p\mathbf{Z}$ 的相应理想，并设 $k = K/a$ 。证明 $k$ 是一个特征为 $0$ 的域。\*

## 解答

**(a)** 令 $u_i=x_i$ 当 $x_i\ne0$，令 $u_i=1$ 当 $x_i=0$。每个 $u_i$ 都可逆，故 $u=(u_i)$ 可逆，并且逐坐标有 $x=ue_{J(x)}=e_{J(x)}u$。

**(b)** 先设 $\mathfrak a$ 为左理想。若 $J'\supseteq J$，则 $e_{J'}e_J=e_{J'}$，故 $e_J\in\mathfrak a$ 蕴含 $e_{J'}\in\mathfrak a$。又逐坐标有

$$
e_{J_1\cap J_2}=e_{J_1}+e_{J_2}-e_{J_1}e_{J_2},
$$

故 $J_1,J_2\in\mathfrak F_{\mathfrak a}$ 蕴含 $J_1\cap J_2\in\mathfrak F_{\mathfrak a}$。因 $e_\varnothing=1$，$\varnothing$ 不属于 $\mathfrak F_{\mathfrak a}$。$I$ 属于该族，因为 $e_I=0$。由 (a) 和 $e_{J(x)}=u^{-1}x$，$x\in\mathfrak a$ 当且仅当 $J(x)\in\mathfrak F_{\mathfrak a}$。若 $x\in\mathfrak a$，对任意 $y\in K$ 有 $J(xy)\supseteq J(x)$，故 $xy\in\mathfrak a$。因此 $\mathfrak a$ 是双边理想。对于右理想，用 (a) 中的右乘表示以及各 $e_J$ 的中心性，论证相同。

**(c)** 滤子按通常定义为非空子集族，所以包含 $I$。若仅照字面取 $(b_1)$–$(b_3)$，空族真空满足它们，必须排除。对滤子 $\mathfrak F$，令 $\mathfrak a_{\mathfrak F}=\{x:J(x)\in\mathfrak F\}$。因 $J(x-y)\supseteq J(x)\cap J(y)$，它对差封闭。因 $J(xy),J(yx)\supseteq J(x)$，它对两侧乘法稳定。它含 $0$ 而不含 $1$，故为真双边理想。

由 $J(e_J)=J$ 及 (b)，两个构造互逆。两者都保持包含关系，因此给出严格递增双射。极大真理想对应极大滤子，也就是超滤子。

**(d)** 若 $x$ 的类非零，则 $J(x)\notin\mathfrak F$，故 $I\setminus J(x)\in\mathfrak F$。令 $y_i=x_i^{-1}$ 当 $x_i\ne0$，其余坐标取 $0$，则 $xy=yx=e_{J(x)}$，而 $1-e_{J(x)}$ 的零坐标集是 $I\setminus J(x)$，故属于 $\mathfrak a_{\mathfrak F}$。所以 $y$ 的类是 $x$ 的类的逆。题设各因子交换，故该商为交换域。

任一非零整数 $n$ 在 $\prod_{p\in P}\mathbb F_p$ 中的像，其零坐标集只有整除 $n$ 的有限多个素数。非主超滤子不含有限集合，所以 $n\cdot1$ 在商域中非零。于是其特征为 $0$。

---
