## 题面

**第 11 题**

设 A 为诺特环，a、b 为 A 的两个理想，且 Supp(a) = Supp(b) = Spec(A)。证明下列条件等价：

**(i)** 存在有限生成的 A-模 M，使得 $\operatorname{Supp}(\mathbf{M}) = \operatorname{Spec}(\mathbf{A})$，且 $bM \subset aM$。\\

**(ii)** 有 $a, b \subset \overline{a}$。

## 解答

(ii) 中 $a\subseteq\overline a$ 自动，须检验的是 $b\subseteq\overline a$。

若 (i)，对任一 $x\in b$，以 $M$ 的有限组生成元表达乘 $x$，所得矩阵可取系数在 $a$。行列式消去给一个首一方程 $F(x)$ 杀掉 $M$，且第 $i$ 系数在 $a^i$。满支撑意味着 $\operatorname{Ann}M$ 由幂零元组成，所以某个 $F(x)^j=0$。正幂保持对系数的理想幂条件，得 $x$ 整于 $a$。

反过来，令 $c=a+b$。由整性及有限生成，习题 9 给 $c^{k+1}=a c^k$。于是 $b c^k\subset a c^k$。为确保满支撑，取
$$
M=c^k\oplus\bigoplus_{\substack{\mathfrak p\text{ 极小素}\\c\subseteq\mathfrak p}}A/\mathfrak p.
$$
各添入的直和项被 $b$ 零化；在未包含 $c$ 的极小素处，$c^k$ 的局部化等于 $A_{\mathfrak p}$。因此 $M$ 在所有极小素处非零且有限生成，其闭支撑是全谱。各直和项都满足 $bM\subset aM$，即得 (i)。

---
