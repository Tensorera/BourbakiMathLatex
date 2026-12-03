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

---
