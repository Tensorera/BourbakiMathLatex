## 题面

**第 9 题**

**a)** 设 A 和 a 如上，b 为 A 的一个包含 a 的理想。证明下列条件等价：

**(i)** b 的每个元素都关于 a 整。

**(ii)** $\mathcal{A}(\mathfrak{a})$-分次代数 $\mathcal{A}(\mathfrak{b})$ 是整的。

**(iii)** 分次 $P(\mathfrak{a})$-代数 $P(\mathfrak{b})$ 是整的。

**(iv)** 存在整数 $k \geqslant 0$，使得 $\mathfrak{a}\mathfrak{b}^{k} = \mathfrak{b}^{k+1}$，从而有 $\mathfrak{a}^{n}\mathfrak{b}^{k} = \mathfrak{b}^{k+n}$ 对所有正整数 $n$ 成立。称 $\mathfrak{b}$ 关于 $\mathfrak{a}$ 整。

**b)** 证明在关于 a 整的理想中存在最大的理想。记其为 $\overline{a}$，称为 a 在 A 中的整闭包。验证若 $a \subset b$，则 $\overline{a} \subset \overline{b}$，且 $\overline{\overline{a}} = \overline{a}$。证明若整闭包 $\overline{P(a)}$ 是有限生成的 $P(a)$-模，则当 k 充分大时，$\mathfrak{a}\,\overline{\mathfrak{a}^{k}} = \overline{\mathfrak{a}^{k+1}}$。

**c)** 证明若 $a \in A$ 满足整依赖关系

$$
a ^ {k} + b _ {1} a ^ {k - 1} + \dots + b _ {k} = 0 \quad \text { with } \quad k \geqslant 1 \quad \text { and } \quad b _ {i} \in \mathfrak {a} ^ {i},
$$

则 $\mathfrak{a}(\mathfrak{a} + \mathbf{A}a)^{k-1} = (\mathfrak{a} + \mathbf{A}a)^k$。由此推出，$\mathfrak{a}$ 的整闭包在 A 中恰好是 $\mathbf{A}$ 中关于 $\mathfrak{a}$ 整的元素集合。

## 解答

**a)** 两种 Rees 扩张分别由各个 $bv$（$b\in\mathfrak b$）及已有的基环生成。由习题 8，这些生成元各自整于基环，当且仅当 $b$ 整于 $\mathfrak a$。整元对环运算封闭，故 (i)、(ii)、(iii) 等价。

若 $\mathfrak b$ 在 $\mathfrak a$ 之外由有限个元素生成，则整的 Rees 扩张是有限模。取有限组齐次模生成元，其次数有上界 $k$；标准分次的基环于是给 $\mathfrak b^{n+1}=\mathfrak a\mathfrak b^n$ 对 $n\ge k$。反过来若 (iv) 成立，$P(\mathfrak b)$ 作为 $P(\mathfrak a)$-模由次数 $\le k$ 的分量生成。若还假设 $\mathfrak b$ 有限生成（例如 $A$ Noether），可把这些生成元取成有限个：次数 $\le k$ 的 $\mathfrak b^j$ 有限生成，故为有限模，推出整性。由 (iv) 逐次乘 $\mathfrak b$ 或 $\mathfrak a$，也得到题给所有幂式。

任意环中 (iv) 的等价性在两个方向均可失败。取 $A=k[X_i:i\ge1]/(X_i^2)$、$\mathfrak a=0$、$\mathfrak b=(X_i:i\ge1)$，每个 $\mathfrak b$ 中的元素幂零，却有 $\mathfrak b^n\ne0$ 对每个 $n$，否定 (i) 到 (iv)。反方向取 $A=k+y k[y,z]$，$\mathfrak a=yA$、$\mathfrak b=y k[y,z]$；则 $\mathfrak a\mathfrak b=\mathfrak b^2=y^2k[y,z]$。但 $yz$ 整于 $(y)$ 会使 $z$ 整于 $A$（在分式域中把方程除以相应 $y$ 次幂），将方程在 $k[y,z]$ 中模 $y$ 后，便会使超越元 $z$ 代数于 $k$，矛盾。

**b)** 关于 $\mathfrak a$ 整的元素构成理想，因为其乘 $v$ 的像是 $P(\mathfrak a)$ 上整元环的次数一次部分；闭于加法与乘 $A$。由 (i) 即是最大所需理想。包含单调性可直接从整方程看出，幂等性由 $P(\mathfrak a)\subseteq P(\overline{\mathfrak a})$ 的整性和整性传递。若 Rees 环在 $A[v]$ 内的整闭包有限生成，则用分次整闭包定理把它写成各齐次分量；结合习题 8，其第 $k$ 分量正是 $\overline{\mathfrak a^k}v^k$。自由选有限个齐次模生成元，高于它们度数后，下一度都是由基环一次分量从这一度乘得，故 $\mathfrak a\,\overline{\mathfrak a^k}=\overline{\mathfrak a^{k+1}}$。

**c)** $(\mathfrak a+Aa)^k$ 中除 $a^k$ 外的单项积都落在 $\mathfrak a(\mathfrak a+Aa)^{k-1}$。题给关系把 $a^k$ 写成落在同一个理想中各项的和，故得等号；反包含直接。结合 b) 的理想性及最大性即得逐元描述。

---
