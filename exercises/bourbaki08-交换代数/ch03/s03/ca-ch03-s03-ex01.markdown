## 题面

**第 1 题**

**(a)** 设 K 为特征 p > 0 的交换域，B 为如下形式幂级数环：其系数在 K 中，涉及两组无限不定元系 $(\mathbf{X}_{n})$、$(\mathbf{Y}_{n})$，且每个给定次数只有有限项（$\S 2$，第 12 节）；B 关于 m-进拓扑是 Hausdorff 局部环，m 为其极大理想。令 b 为 B 中由当 $Y_{i}X_{j}$、$i \geqslant 0$ 时的单项式 $0 \leqslant j \leqslant i$ 生成的闭理想；令 A 为局部环 B/b，它关于 n-进拓扑是 Hausdorff，其中 n = m/b 是其极大理想。令 c 为 A 中等于 $\sum_{n=1}^{\infty} X_{n}^{p^{n}}$ 模 b 的类的元素；证明当 $k \geqslant 3$ 时，$n^{k} \cap (Ac) \not\subset n^{2}c$（从而关系

$$
\mathfrak {n} ^ {2} (\mathfrak {n} ^ {2 k} \cap (\mathrm{A} c)) = \mathfrak {n} ^ {2 k + 2} \cap (\mathrm{A} c)
$$

不能成立）。

**(b)** 设 $C'$ 为底集为 $A \times A$ 的交换环，其乘法为 $(a, x)(a', x') = (aa', ax' + a'x)$；令 C 为 $A \times (Ac)$ 的子环 $C'$；C 和 $C'$ 都是局部环，其极大理想分别记为 r 和 $r'$，且 $C'$ 是有限生成的 C-模。证明 $r = r' \cap C$，但 C 上由 $r'$-进拓扑诱导的拓扑不是 r-进拓扑。

## 解答

**(a)** 对正整数 $i$，模 $\mathfrak b$ 有
$$
Y_i c=Y_i\sum_{n>i}X_n^{p^n}
=Y_i\left(\sum_{n>i}X_n^{p^{n-i}}\right)^{p^i}.
$$
前 $i$ 项被题定单项式关系消掉，后一等式是特征 $p$ 的 Frobenius 等式，可逐次比较有限次数的系数。因此 $Y_i c\in\mathfrak n^{p^i+1}\cap Ac$。它不在 $\mathfrak n^2c$ 中：若等于 $ac$ 且 $a\in\mathfrak n^2$，可取 $a$ 的代表常数及一次部分皆零。比较 $Y_iX_{i+1}^{p^{i+1}}$ 的系数，在 $Y_i c$ 中为 $1$，在 $ac$ 中则为 $0$，因为 $\sum_n X_n^{p^n}$ 中唯一可能贡献此单项式的是 $n=i+1$，所缺一次系数为 $Y_i$。该单项式不被任何生成 $\mathfrak b$ 的单项式整除，故系数比较在商中有效：取闭包不改变那些系数，它们关于 $\mathfrak m$-进拓扑连续。对任意 $k$ 取 $p^i+1\ge k$ 即得所求。题列等式的左边包含于 $\mathfrak n^2c$，右边却有上述不在其中的元素，故不成立。

**(b)** 方零扩张中 $(a,x)$ 可逆等价于 $a$ 可逆，故 $\mathfrak r'=\mathfrak n\times A$、$\mathfrak r=\mathfrak n\times Ac=\mathfrak r'\cap C$。$C'$ 由 $(1,0),(0,1)$ 生成作为 $C$ 模。对 $k\ge1$，
$$
(\mathfrak r')^k\cap C=\mathfrak n^k\times(\mathfrak n^{k-1}\cap Ac),
\qquad
\mathfrak r^k=\mathfrak n^k\times\mathfrak n^{k-1}c .
$$
两式来自乘积只能使用至多一个方零分量。内在拓扑较细，且 (a) 给出任意深的诱导邻域仍不包含于 $\mathfrak r^3$，故严格较细。

---
