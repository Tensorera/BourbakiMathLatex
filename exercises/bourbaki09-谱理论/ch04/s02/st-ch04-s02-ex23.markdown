## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

设 $u$ 是 E 的自同态，并设 A 是 $\mathcal{L}(\mathrm{E})$ 的由 $u$ 生成的闭含单位元子代数。

若 v 是 E 的自同态且 $u \circ v - v \circ u$ 属于 A，则 $u \circ v - v \circ u$ 是拟幂零的。特别地，若 E 非零，我们有 $u \circ v - v \circ u \neq 1_{E}$ 。（利用 I, p. 167 的习题 10；注意该结果对任何巴拿赫空间 E 都成立。）

## 解答

记 $c=uv-vu\in A$，则 $c$ 与 $u$ 交换。以 $\delta(x)=ux-xu$ 定义有界导子，$\delta(v)=c$、$\delta^2(v)=0$。对 $v^n$ 施 $\delta^n$ 时，每个不为零的项恰在每个 $v$ 因子上施一次，故 $\delta^n(v^n)=n!c^n$。由此
$$
\|c^n\|\le(\|\delta\|\|v\|)^n/n!,
$$
谱半径为零。单位算子在 $E\ne0$ 时谱半径为一，故不能是这样的交换子。

---
