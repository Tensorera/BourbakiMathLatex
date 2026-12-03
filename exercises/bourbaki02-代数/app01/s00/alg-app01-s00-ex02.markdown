## 题面

设 $\mathbf{A}$ 是一个 $k$-代数，$\mathfrak{a}$ 与 $\mathfrak{b}$ 是 $\mathbf{A}$ 的正则（左）理想。

a) 理想 $a \cap b$ 是正则的，当且仅当存在模 a 的右单位元 u 与模 b 的右单位元 v，使得 $u - v \in a + b$。

b) 由此推出：若 a 是双边理想且是右正则的，或者若 a 是极大的，则 $a \cap b$ 是正则的。c) 设 K 是一个交换域，L 是两个变元 X 与 Y 上的自由结合 K-代数（III, §2, No. 7, 第 448 页），而 A 是 L 中由次数 $\geqslant 1$ 的元素组成的 K-子代数。证明 A 的理想 $A(1 - X)$ 与 $A(1 - Y)$ 都是正则的，但它们的交约化为 0。

## 解答

a) 若有共同右单位元，取 $u=v$。反过来，写 $u-v=a+b$，其中 $a\in\mathfrak a,b\in\mathfrak b$。则 $w=u-a=v+b$ 分别和相应的右单位元同余，故对任意 $x$，$xw-x$ 同时在两左理想里。

b) 若 $\mathfrak a$ 双边且右正则，它在商中有双侧单位元（习题 1），选提升 $u$，以及模 $\mathfrak b$ 的右单位元 $v$。则 $w=u+v-uv$ 模 $\mathfrak a$ 等于 $u$，而 $xw-x=(xv-x)-(xu v-xu)$ 属于 $\mathfrak b$。若 $\mathfrak a$ 极大，若 $\mathfrak b\subseteq\mathfrak a$ 则交为 $\mathfrak b$；否则和为 $A$，a) 的差条件自动成立。

c) $X$、$Y$ 分别为相应模理想的右单位元。若非零 $a(1-X)=b(1-Y)$，比较最高总次数的齐次部分，左边最高部分每项末字母为 $X$，右边为 $Y$。最高次数相同但这些字基不交，矛盾。

---
