## 题面

**第 17 题**

设 A 是一个诺特整环，且 $a \neq 0$ 是 A 的根基中的元素。我们作如下假设：

**(i)** $\operatorname{Ass}_{\mathbf{A}}(\mathbf{A} / a\mathbf{A})$ 包含唯一一个极小元素 $p$；

**(ii)** $a\mathbf{A}_{\mathfrak{p}} = \mathfrak{p}\mathbf{A}_{\mathfrak{p}}$

**(iii)** A/p 是整闭的；

**(iv)** A 的整闭包 $\overline{\mathbf{A}}$ 是有限 A-代数；

**(v)** 若 $\mathfrak{q}$ 是 $\overline{\mathbf{A}}$ 中高度为 1 的素理想，则 $\mathfrak{q} \cap A$ 是 A 中高度为 1 的素理想。

证明 $\overline{\mathbf{A}} = \mathbf{A}$（A 是整闭的）以及 $a\mathbf{A} = \mathfrak{p}$（因而 A/aA 是整闭的）。为此依次建立以下断言：

**a)** $A_{p}$ 与 $\overline{A}_{p}$ 同构，且 $\overline{p} = p\overline{A}$ 是 $\overline{A}$ 位于 p 之上的唯一素理想。

**b)** 此外，$\overline{p}$ 是 $\operatorname{Ass}_{\mathbf{A}}(\overline{\mathbf{A}}/a\overline{\mathbf{A}})$ 的唯一极小元素。

**c)** 事实上，$\overline{p}$ 是 $\operatorname{Ass}_{\mathbf{A}}(\overline{\mathbf{A}}/a\overline{\mathbf{A}})$ 的唯一元素。

**d)** $\overline{\mathbf{A}} / a\overline{\mathbf{A}}$ 是整环，且 $a\overline{\mathbf{A}} = \overline{\mathfrak{p}}$。

**e)** A/p 与 $\overline{A}/\overline{p}$ 同构，且从 A/aA 到 $\overline{A}/a\overline{A}$ 的典范同态是满射的。

## 解答

记 $D=\overline A$。题 b), c) 中的相关素理想取作 $D$-模的相关素理想，这些素理想属于 $\operatorname{Spec}D$。

**a)** $\mathfrak p$ 为 $aA$ 的极小素理想，主理想定理给出其高度 $1$。由 (ii)，$A_{\mathfrak p}$ 的极大理想由 $a$ 生成，故它是离散赋值环，且 $(A\setminus\mathfrak p)^{-1}D=A_{\mathfrak p}$。因此只有一个 $D$ 的素理想 $P$ 位于 $\mathfrak p$ 上。在 d) 之后即得 $P=\mathfrak pD$。

**b)–c)** $D$ 是 Noether 整闭整环。$aD$ 的极小素理想都具有高度 $1$，按 (v)，其收缩也有高度 $1$，且包含 $a$，故等于 $\mathfrak p$。因此 $P$ 是唯一极小素理想。又习题 3 c) 排除 $D/aD$ 的嵌入相关素理想，所以也只有这一个相关素理想。

**d)** 由关联素理想的局部化检测，$aD=aD_P\cap D$。依 a) 和 (ii)，$aD_P=PD_P$，所以 $aD=P$。由于 $aD\subset\mathfrak pD\subset P$，也得 $\mathfrak pD=P$，且 $D/aD$ 为整环。

**e)** $D/P$ 是 $A/\mathfrak p$ 的有限整扩张，由 a) 它们有相同分式域（分别取 $P$ 和 $\mathfrak p$ 的剩余域）。故由 (iii)，$A/\mathfrak p=D/P$。于是 $A/aA\to D/aD$ 满射，即 $D=A+aD$。有限模 $D/A$ 满足 $a(D/A)=D/A$，且 $a$ 属于 Jacobson 根基，由 Nakayama 引理 $D=A$。此时 d) 即给出 $aA=\mathfrak p$。

---
