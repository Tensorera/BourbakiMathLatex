## 题面

**第 12 题**

设 A 为诺特环，a、b、c 为 A 的三个理想，且 c 包含于 A 的根基中。

**a)** 证明若有包含关系 $\overline{b + c.a} \subset \overline{a}$，则有 $\overline{b} \subset \overline{a}$。

**b)** 因此，若 A 是局部环，且有 $b \subset a$ 和 $\overline{b} = \overline{a}$，则至少存在一个理想 $b_{1} \subset b$，使得

$$
\overline {{{\mathbf {b} _ {1}}}} = \overline {{{\mathbf {a}}}},
$$

$\beta)$ $\mathbf{b}_{1}$ 对此性质是极小的，即若 $\mathbf{b}_{1}^{\prime}\subset \mathbf{b}_{1}$ 且 $\overline{\mathbf{b}_1'} = \overline{\mathbf{b}_1}$，则 $\mathbf{b}_1' = \mathbf{b}_1$。

## 解答

**a)** 按题面，$b\subset b+ca$，故整闭包的单调性立即给 $\overline b\subset\overline{b+ca}\subset\overline a$。法文原页 AC VIII.105 同样印的是这个包含方向。但 b) 要用的是另一方向的消去命题：若 $a\subseteq\overline{b+ca}$ 且 $c$ 在 Jacobson 根内，则 $a\subseteq\overline b$。证明如下。令 $h=a+b$，由题外这个假设，$h$ 整于 $b+ca\subset h$。习题 9 给某 $n$ 使
$$
h^{n+1}=(b+ca)h^n\subset b h^n+c h^{n+1}.
$$
对有限模 $h^{n+1}/b h^n$ 用 Nakayama，得 $h^{n+1}=bh^n$，故 $h$ 整于 $b$，确得所称另一方向。

**b)** 在所有 $C\subseteq b$ 且 $\overline C=\overline b$ 的理想中，选一个使 $C$ 在 $b/\mathfrak m b$ 中的像维数最小。取该像的一组基，选择于 $C$ 内的提升所生成的理想 $b_1$。有 $C\subseteq b_1+\mathfrak m b$，故 $b\subseteq\overline{b_1+\mathfrak m b}$。应用上段消去命题（其中 $a=b$），得 $b$ 整于 $b_1$，所以 $\overline{b_1}=\overline b=\overline a$。

若 $b_1'\subseteq b_1$ 且闭包相同，由最小性两者在 $b/\mathfrak m b$ 中像相等。因 $b_1$ 的所选生成元在该空间线性无关，有 $b_1\cap\mathfrak m b=\mathfrak m b_1$（对任一表达式，落入 $\mathfrak m b$ 就迫使系数全在 $\mathfrak m$）。于是 $b_1=b_1'+\mathfrak m b_1$，Nakayama 给 $b_1'=b_1$，证得最小性。

---
