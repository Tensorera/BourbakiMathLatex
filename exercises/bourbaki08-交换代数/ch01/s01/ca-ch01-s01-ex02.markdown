## 题面

**第 2 题**

考虑交换群的交换图

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch1-ch7/images/part001_696e1539.jpg)

假设：(1) $(u, v)$ 与 $(b, b')$ 是正合序列；(2) $v' \circ u' = 0$ 且 $a' \circ a = 0$ ；(3) $c$ 与 $u'$ 是单射且 $a'$ 是满射。证明在这些条件下 $u''$ 是单射。

## 解答

取 $x''\in\ker u''$，由 $a'$ 满射，取 $x'\in A'$ 使 $a'x'=x''$。由于 $b'u'x'=u''a'x'=0$，中列正合给出 $y\in B$ 使 $b y=u'x'$。于是 $cv y=v'by=v'u'x'=0$，由 $c$ 单射得 $vy=0$。上行正合给出 $x\in A$ 使 $y=ux$。从而 $u'x'=bux=u'ax$，由 $u'$ 单射得 $x'=ax$，所以 $x''=a'ax=0$。

---
