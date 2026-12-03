## 题面

设 $\mathrm{A}$ 是环。

a) 设 M、N 是单生成的 A-模。证明下列性质等价：

(i) A-模 M 与 N 同构。

(ii) 对每个生成元 $m$（$\mathrm{M}$ 的），存在一个生成元 $n$（$\mathrm{N}$ 的），它与 $m$ 有相同的零化子。

(iii) 存在 M 的一个生成元与 N 的一个生成元，它们有相同的零化子。

b) 设 $\mathfrak{a},\mathfrak{b}$ 是 A 的（左）理想。A-模 A/ $\mathfrak{a}$ 与 A/ $\mathfrak{b}$ 同构当且仅当存在 A 的一个元素 $a$，使 $Aa + \mathfrak{b} = A$，且 $\mathfrak{a}$ 是 A 的元素 $x$（满足 $xa\in \mathfrak{b}$）组成的集合（利用 $a$）。

c) 设 $\mathfrak{m}$ 与 $\mathfrak{n}$ 是 A 的极大左理想。单 A-模 A/ $\mathfrak{m}$ 与 A/ $\mathfrak{n}$ 同构当且仅当存在一个元素 $a$（属于 A- $\mathfrak{n}$），使 $\mathfrak{ma} \subset \mathfrak{n}$ 。d) 由 b) 推出：A-模 $\mathrm{A}_s$ 的同构于一个给定模的商 A-模组成的集合，其基数小于 $\operatorname{Card}(\mathrm{A})$ 。

## 解答

**a)** 同构将任意生成元送到具有相同零化子的生成元，故 (i) 蕴含 (ii)，而 (ii) 蕴含 (iii)。若一对生成元具有同一左零化子 $I$，则两个模都以 $A/I$ 为模型，故同构。

**b)** $a+\mathfrak b$ 是 $A/\mathfrak b$ 的生成元恰当且仅当 $Aa+\mathfrak b=A$，其零化子为 $\{x:xa\in\mathfrak b\}$。与 $1+\mathfrak a$ 的零化子比较并用 a)，即得结论。

**c)** 在简单模 $A/\mathfrak n$ 中，$a+\mathfrak n$ 生成恰当且仅当 $a\notin\mathfrak n$。此时其零化子为真左理想，若包含极大左理想 $\mathfrak m$，便等于它。用 b) 即得。

**d)** 若指定的商模以 $A/\mathfrak b$ 为代表，b) 表明与它同构的商的各个核都由某个 $a\in A$ 的像决定，所以其基数至多为 $\operatorname{Card}(A)$。原题的严格不等号对无限环一般不成立。例如 $A=M_2(\mathbb Q)$ 可数，按习题 3，每条 $\mathbb Q^2$ 中的直线给出一个不同的极大左理想，其商都同构于 $\mathbb Q^2$。这些理想已有可数无穷多个，达到 $\operatorname{Card}(A)$。

---
