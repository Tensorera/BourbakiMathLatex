## 题面

**第 22 题**

设 E 是左 A-模。对 A 的每个右理想 a 与每个元素 $a \in A$ ，用 a: a 表示 $x \in A$ （满足 $ax \in a$ ）所成的集合，用 aE: a 表示 $y \in E$ （满足 $ay \in aE$ ）所成的集合。这时显然有 (a: a)E ⊂ aE: a。证明：为使 E 平坦，必须且只需对 A 的每个右理想 a 与每个元素 $a \in A$ ，(a: a)E = aE: a。（为看出条件是必要的，考虑右 A-模的正合序列 $0 \to (a: a)/a \stackrel{\psi}{\to} A_d/a \stackrel{\varphi}{\to} A_d/a$ ，其中 $\psi$ 是典范单射， $\phi$ 是由用 a 左乘再取商得到的映射。为看出条件是充分的，应用第 11 目命题 13 的推论 1 的判别准则：从一个关系 $\sum_{i=1}^{n} a_i x_i = 0$ 出发，其中 $a_i \in A$ ， $x_i \in E$ ，把假设应用于理想

$a_{2}=\sum_{i=2}^{n}a_{i}A$ 与元素 $a_{1}$ ，并对 n 用归纳法论证。）

## 解答

**必要性。** 对右模正合列
$$
0\longrightarrow(\mathfrak a:a)/\mathfrak a
\longrightarrow A/\mathfrak a\xrightarrow{\,a\cdot\,}A/\mathfrak a
$$
与 $E$ 张量，利用 $(A/\mathfrak a)\otimes_A E=E/\mathfrak a E$。中间箭头的核为 $(\mathfrak a E:a)/\mathfrak a E$，而左方的像是 $(\mathfrak a:a)E/\mathfrak a E$，故相等。

**充分性。** 用平坦性的有限方程判别法。对关系 $\sum_{i=1}^n a_ix_i=0$，令 $\mathfrak a=\sum_{i=2}^n a_i A$，由假设有 $x_1=\sum_j b_jy_j$，其中 $a_1b_j=\sum_{i=2}^n a_ic_{ij}$。于是列向量 $(b_j,-c_{2j},\ldots,-c_{nj})$ 是系数行 $(a_i)$ 的右关系，而且减去这些列向量作用于 $y_j$ 后，得到首坐标为零的关系
$$
\sum_{i=2}^n a_i\bigl(x_i+\textstyle\sum_j c_{ij}y_j\bigr)=0 .
$$
对 $n$ 归纳，后一列也由系数行的有限个右关系作用于 $E$ 的元素给出。$n=1$ 时上述证明取 $\mathfrak a=0$ 即完成。故平坦性方程判别法成立。

---
