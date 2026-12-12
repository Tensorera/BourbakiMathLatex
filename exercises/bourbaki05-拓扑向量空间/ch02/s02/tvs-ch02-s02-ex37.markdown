## 题面

设 E 是一个向量空间；为使 $E \times R$ 的凸集 F 由点对 $(x, \zeta)$（满足 $f(x) \leqslant \zeta$（相应地 $f(x) < \zeta$））组成，其中 f 是定义在 E 的凸子集 X 上的凸函数，其充要条件是：F 在 E 上的投影等同于 X，且对所有 $x \in X$，F 中投影到 x 上的点所成之集 $F(x)$ 是一个向右无界（即不上有界）的闭（相应地开）区间。

## 解答

这里各不空的截面须为真区间，即 $[a,\infty)$ 或 $(a,\infty)$，下端 $a$ 为有限实数。必要性由定义立即得到。反过来，由截面定义 $f(x)=\inf F(x)$。对 $x,y\in X$，取 $s\in F(x)$、$t\in F(y)$，由 $F$ 凸，$(1-\lambda)s+\lambda t$ 在 $(1-\lambda)x+\lambda y$ 的截面中。使 $s\downarrow f(x)$、$t\downarrow f(y)$ 得 $f$ 的凸性。各截面的开闭性给出相应的严格或非严格上图。若容许“向右无界区间”为整条 $\mathbf R$，题面条件还须排除该情形；例如 $F=X\times\mathbf R$ 无法由有限实值 $f$ 表示。

---
