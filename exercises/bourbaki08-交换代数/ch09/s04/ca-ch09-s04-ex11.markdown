## 题面

**第 11 题**

设 A 是一个诺特整环，K 是其分式域，E 是 K 的有限扩张，$\overline{A}$ 是 A 在 E 中的整闭包。

**a)** 对于 A 的每个素理想 p，$\overline{A}$ 在 p 之上的素理想 P 只有有限多个，且域 $\kappa(\mathfrak{P})$ 是 $\kappa(p)$ 的有限扩张。（将情形化归到 A 是以 p 为极大理想且 E = K 的情形，并使用习题 10。）

**b)** 设 P 是 $\overline{\mathbf{A}}$ 的高度为 1 的素理想集合。如果 $p \in P$，则 $\overline{\mathbf{A}}_p$ 是离散赋值环。

**c)** 有 $\overline{\mathbf{A}} = \bigcap_{\mathfrak{p} \in \mathbb{P}} \overline{\mathbf{A}}_{\mathfrak{p}}$（在 E 中）。

## 解答

令 $D\subset E$ 为一个有限于 $A$ 且分式域为 $E$ 的 $A$-子代数。$\overline A$ 同时是 $D$ 在其分式域中的整闭包。

**a)** 由习题 9 b) 直接将所求的素理想及其剩余域识别为一个有限维 $\kappa(\mathfrak p)$-代数的素理想及剩余域。也可先在有限纤维中列出 $D$ 在 $\mathfrak p$ 上的有限个素理想，再逐个用习题 10 e)。

**b)** 对高度 $1$ 的 $P\subset\overline A$，先在其对 $D$ 的收缩 $\mathfrak q$ 处局部化。$(D\setminus\mathfrak q)^{-1}\overline A$ 是 $D_{\mathfrak q}$ 的整闭包，依习题 10 c) 是 Krull 环。$P$ 的高度仍为 $1$，因为所有包含于 $P$ 的素理想都避开这组分母。故在 $P$ 处的局部化为离散赋值环。

**c)** 若 $x\in E$ 不属于 $\overline A$，取一极大理想 $M$，使 $x\notin\overline A_M$（可取包含 $(\overline A:x)$ 的极大理想）。令 $\mathfrak m=M\cap D$。则 $x$ 也不属于 $D_{\mathfrak m}$ 的整闭包，由习题 10 c) 这个整闭包为 Krull 环。故存在它的高度 $1$ 素理想，使 $x$ 不属于相应离散赋值环。该素理想收缩到 $\overline A$ 仍为高度 $1$，且局部化为同一离散赋值环。由此得到所写的交式。

---
