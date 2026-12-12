## 题面

**第 4 题**

考虑交换群的交换图

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch1-ch7/images/part001_0674edfc.jpg)

其中设两行都是正合的。

**(a)** 证明：若 $a$ 是满射且 $b$ 与 $d$ 是单射，则 $c$ 是单射。

**(b)** 证明：若 $d$ 是单射且 $a$ 与 $c$ 是满射，则 $b$ 是满射。

## 解答

将两行横箭头记作 $u,v,w$ 和 $u',v',w'$。

**(a)** 对 $z\in\ker c$，有 $d(wz)=w'cz=0$，故 $wz=0$。取 $y\in B$ 使 $z=vy$，则 $v'by=cv y=0$，所以 $by=u'x'$。以 $a$ 的满射性取 $x$ 使 $ax=x'$；此时 $b(y-ux)=0$。$b$ 单射给出 $y=ux$，从而 $z=0$。

**(b)** 对 $y'\in B'$，取 $z\in C$ 使 $cz=v'y'$。由于 $d(wz)=w'v'y'=0$，$wz=0$，取 $y\in B$ 使 $vy=z$。于是 $v'(y'-by)=0$，可写 $y'-by=u'x'$。再选 $x$ 使 $ax=x'$，便有 $b(y+ux)=y'$。

---
