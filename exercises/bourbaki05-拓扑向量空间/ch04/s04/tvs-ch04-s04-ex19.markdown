## 题面

设 E 是 Banach 空间 $\mathcal{C}(\left[-1,1\right];\mathbf{R})$ （由 $[-1,1]$ 到 R 中的全体连续映射组成）中由多项式组成的子空间。类似地，设 F 是 $\mathcal{C}(\left[0,1\right];\mathbf{R})$ 中由全体多项式组成的子空间。设 u 是使每个多项式 $f\in E$ 对应于 F 中的多项式 $t\mapsto\frac{1}{2}(f(\sqrt{t})+f(-\sqrt{t}))$ 的映射。又设 w 是从 E 到 F 中把每个多项式 $f\in E$ 对应于它在 $[0,1]$ 上的限制的映射。证明：u 是从 E 到 F 上的一个严格态射，但对每个 $\varepsilon>0$ ，$u+\varepsilon w$ 都不是从 E 到 F 中的严格态射。

## 解答

$u$ 由取偶部并将变量 $s^2$ 改写成 $t$ 得到，范数不超过一，且有等距右逆 $g\mapsto(s\mapsto g(s^2))$。因此 $u$ 是严格满射。限制 $w$ 亦连续。

令 $v=u+\varepsilon w$。对次数 $d\ge1$ 的多项式，$u$ 降到次数至多 $\lfloor d/2\rfloor$，而 $\varepsilon w$ 保留原最高项乘 $\varepsilon$。常数由 $v$ 乘 $1+\varepsilon$。因此 $v$ 在按次数截断的多项式空间上为三角且对角非零，故在多项式上是代数双射。若它严格，则有 $\|v f\|_{[0,1]}\ge c\|f\|_{[-1,1]}$ 对所有多项式，依 Weierstrass 稠密性，这一下界也适用于其延拓到连续函数空间的映射。

但取非零 $g\in C([0,1])$ 满足 $g(0)=0$，令 $f(s)=g(s)$（$s\ge0$）、$f(-s)=-g(s)-2\varepsilon g(s^2)$（$s\ge0$）。它连续非零，并且对每个 $t\in[0,1]$，$(f(\sqrt t)+f(-\sqrt t))/2+\varepsilon f(t)=0$。延拓有非零核，矛盾。

---
