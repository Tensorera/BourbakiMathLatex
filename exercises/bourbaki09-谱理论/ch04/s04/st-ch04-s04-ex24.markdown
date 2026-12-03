## 题面

除非另有说明，以下巴拿赫空间与希尔伯特空间均假定为复空间。

设 E 为复希尔伯特空间，u 为 E 上的一个对称部分算子。设 $F = E \oplus E$ ，v 为 F 上以 $\text{dom}(u^{*}) \oplus \text{dom}(\overline{u})$ 为定义域、满足 $v(x, y) = (\overline{u}(y), u^{*}(x))$ 的部分算子。

**a)** 部分算子 v 是自伴的。

**b)** 设 $\widetilde{\mathrm{E}}$ 为线性映射 $\delta\colon x\mapsto(x,x)$ 的像。$v$ 到 $\widetilde{\mathrm{E}}$ 的约化是以 $\delta(\mathrm{dom}(u))$ 为定义域、由 $(x,x)\mapsto(u(x),u(x))$ 给出的部分算子。

## 解答

记 $A=\bar u$。因 $u$ 对称且稠定，$A$ 闭且稠定，并有 $A\subset A^*=u^*$。

**(a)** $v$ 的定义域为 $\operatorname{dom}A^*\oplus\operatorname{dom}A$，稠密，且 $v(x,y)=(Ay,A^*x)$。若 $(p,q)\in\operatorname{dom}v^*$ 且伴随值为 $(r,s)$，分别在伴随等式取 $x=0$、$y=0$，得到
$$
\langle p,Ay\rangle=\langle s,y\rangle,\qquad
\langle q,A^*x\rangle=\langle r,x\rangle .
$$
它们等价于 $p\in\operatorname{dom}A^*$、$s=A^*p$ 及 $q\in\operatorname{dom}A^{**}=\operatorname{dom}A$、$r=Aq$，且合起来也足以满足整个伴随等式。故 $v^*=v$。

**(b)** 对角向量 $(x,x)$ 属于 $\operatorname{dom}v$ 当且仅当 $x$ 同时属于 $\operatorname{dom}A$ 与 $\operatorname{dom}A^*$，而前者已蕴含后者。此时 $v(x,x)=(Ax,Ax)$。所以约化的定义域是 $\delta(\operatorname{dom}\bar u)$，算子值为 $(\bar u x,\bar u x)$，与法文原版的上横线相符。题面的 $\operatorname{dom}u$ 只在 $u$ 已闭时等于这个定义域；例如取第 11 题的初始对称导数算子则两者不同。

---
