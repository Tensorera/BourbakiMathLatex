## 题面

**第 1 题**

设 $p$ 是素数，$G$ 是以 $X$、$Y$ 两个生成元生成的自由群，$F_p[G]$ 是 $G$ 在 $F_p$ 上的群代数。置 $Z = XY - YX$，并用 $\mathfrak{a}$ 表示 $F_p[G]$ 的由元素 $ZX - XZ$、$ZY - YZ$ 与 $Z^2$ 生成的双边理想。置 $A = F_p[G]/\mathfrak{a}$，并用 $\mathfrak{z}$ 表示 $A$ 的由 $Z$ 在 $A$ 中的像生成的双边理想（我们把 $X$、$Y$、$Z$ 在 $A$ 中的像仍记作 $X$、$Y$、$Z$）。a) 设 $a$ 是 $A$ 的一个元素。证明存在两个由 $F_p$ 的元素组成的有限支撑族，即 $(p_{\alpha,\beta})_{(\alpha,\beta)\in\mathbf{Z}^2}$ 与 $(q_{\alpha,\beta})_{(\alpha,\beta)\in\mathbf{Z}^2}$，它们由条件

$$
a = \sum_ {(\alpha , \beta) \in \mathbf {Z} ^ {2}} (p _ {\alpha , \beta} + q _ {\alpha , \beta} \mathbf {Z}) \mathrm{X} ^ {\alpha} \mathrm{Y} ^ {\beta}.
$$

唯一确定。由此推出商代数 $A/\mathfrak{z}$ 是交换的且是整的，并且理想 $\mathfrak{z}$ 包含在 A 的中心中。

**b)** 对 A 的元素的每个偶 $(a, b)$，存在 A 的元素 c，使得

$$
a ^ {k} b - b a ^ {k} = k a ^ {k - 1} c Z \quad \text { for every integer } k \geqslant 0.
$$

由此推出，A 的元素的 p 次幂所成的集合 $A^{p}$ 包含在 A 的中心中。

**c)** 乘性部分 $S = A - \mathfrak{z}$（$A$ 的）允许在右边与在左边做分式（II, § 2, 习题 22）。用 B 表示这样构造的 $A$ 的分式环。

（例如，为验证对 A 中的每个 $a$ 与 S 中的每个 $s$，存在 $b \in A$ 与 $t \in S$ 使得 $at = sb$，可取 $b = s^{p-1}a$，$t = s^p$，并利用 b)。）

**d)** 证明从 A 到 B 的典范映射是单射。（注意这个映射的核包含在 $\mathfrak{z}$ 中，并按 a) 的方式推理。）

**e)** B 的中心包含 Z。若 m 是 B 的由 Z 生成的双边理想，则 $m^{2} = 0$。

**f)** 理想 m 是 B 的不可逆元素的集合，且域 B/m 同构于域 $\mathbf{F}_{p}(\mathbf{X}, \mathbf{Y})$。

**g)** 证明 B 中不存在其在 B/m 中的像为整个 B/m 的子域。

## 解答

**a)** 关系表明 $Z$ 中心且 $Z^2=0$，并允许把 $Y$ 越过 $X$，每次只多出一个 $Z$ 项。由 $[Y,X^{-1}]=-X^{-1}[Y,X]X^{-1}$ 及相应的 $Y^{-1}$ 公式，对逆元也能作同样交换。附有因子 $Z$ 的词可自由重排，因为交换所增的项含 $Z^2$。故题中的表达式张成。

为见其唯一性，设 $R=\mathbb F_p[x^{\pm1},y^{\pm1}]$，在 $R\oplus\epsilon R$ 中定义
$$
(f+\epsilon g)(h+\epsilon j)=fh+\epsilon(fj+gh-\partial_y f\,\partial_x h).
$$
这是结合代数：展开三个因子的两个乘积时，交叉项的相等正是 $\partial_y(fh)=f\partial_y h+h\partial_y f$ 与 $\partial_x(h\ell)=h\partial_x\ell+\ell\partial_xh$。其中 $x,y$ 可逆，$xy-yx$（取上述乘法）等于 $\epsilon$，且 $\epsilon$ 中心、平方为零。因此 $A$ 映到此代数，并把所有 $X^\alpha Y^\beta$ 及 $ZX^\alpha Y^\beta$ 送到其显然线性无关的 Laurent 基。于是 $A/\mathfrak z=R$，且 $\mathfrak z=\epsilon R$ 中心。

**b)** 写 $[a,b]=cZ$，由 a) 这是中心元。由每个交换子展开一项可得 $[a^k,b]=k a^{k-1}[a,b]$（$k=0$ 时右侧解释为零），故 $a^p$ 中心。

**c)–d)** 每个 $s\in S$ 的 $p$ 次幂属于 $S$ 且中心。若 $sa=0$ 或 $as=0$，在 $R$ 中约化先得 $a\in\mathfrak z$；在 $\mathfrak z=\epsilon R$ 上，乘以 $s$ 只是乘以 $\bar s\ne0$，所以 $a=0$。因此可在左右两边作 Ore 分式（如 $as^p=s(s^{p-1}a)$），也可直接对中心乘性集 $\{s^p:s\in S\}$ 局部化，因在此环中每个 $s$ 已可逆。分母均为非零因子，故 $A\hookrightarrow B$。

**e)–f)** 中心局部化后 $Z$ 及 $BZ$ 仍中心，且 $(BZ)^2=0$。模 $BZ$ 所做的局部化正是以 Laurent 整环所有非零元为分母，得 $\mathbb F_p(x,y)$。一个分式若约化非零，其分子在 $S$ 中，故可逆。$BZ$ 中的元素平方为零，故 $BZ$ 正是不可逆元的集合。

**g)** 一个如题的子域必含有 $x,y$ 剩余类的两个提升。任意此二提升只分别比 $X,Y$ 多 $BZ$ 中的中心元，故交换子仍为 $Z\ne0$，而在域中它们必须交换，矛盾。

---
