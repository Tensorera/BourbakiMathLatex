## 题面

**第 7 题**

设 U、V、W 是三个交换群， $f: \mathrm{U} \to \mathrm{V}$ ， $g: \mathrm{V} \to \mathrm{W}$ 是同态。

**(a)** 考虑图

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch1-ch7/images/part001_5d67b0a0.jpg)

其中 $\alpha(u) = (u, f(u)), \beta(u, v) = v - f(u), \gamma(v) = (g(v), v), \delta(w, v) = w - g(v)$ ， $h(u, v) = (g(f(u)), v)$ 。证明这个图是交换的且它的各行是正合的。

**(b)** 由 (a) 与第 4 目的命题 2 导出一个正合序列

$$
\begin{array}{c} 0 \to \operatorname{Ker} (f) \to \operatorname{Ker} (g \circ f) \to \operatorname{Ker} (g) \to \operatorname{Coker} (f) \to \operatorname{Coker} (g \circ f) \to \\ \operatorname{Coker} (g) \to 0. \end{array}
$$

给出这个正合序列的一个直接定义。

## 解答

**(a)** $\alpha,\gamma$ 单射，$\beta,\delta$ 满射；$\ker\beta=\{(u,f(u))\}$，$\ker\delta=\{(g(v),v)\}$，所以两行正合。$h\alpha(u)=(gf(u),f(u))=\gamma f(u)$，且 $\delta h(u,v)=gf(u)-g(v)=-g\beta(u,v)$，即两个方块均交换。

**(b)** 对图应用蛇引理。因 $\ker h=\ker(gf)\times0$ 且 $\operatorname{coker}h$ 经第一分量同构于 $W/gf(U)$，即得到题列序列。在选择不影响正合性的符号后，五个非端点箭头依次为
$$
x\longmapsto x,\qquad x\longmapsto f(x),\qquad
y\longmapsto[y],\qquad [y]\longmapsto[g(y)],\qquad [z]\longmapsto[z].
$$
直接检查，$f$ 在 $\ker(gf)$ 内的核为 $\ker f$，其像为 $\ker g\cap f(U)$，恰是下一箭头的核。若 $g(y)=gf(x)$，则 $[y]=[y-f(x)]$ 而 $g(y-f(x))=0$，故第四箭头的核就是第三箭头的像。最后一个商映射满射，其核为 $g(V)/gf(U)$，即第四箭头的像。

---
