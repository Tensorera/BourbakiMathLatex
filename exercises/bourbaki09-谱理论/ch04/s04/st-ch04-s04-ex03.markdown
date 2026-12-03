## 题面

除非另有说明，以下巴拿赫空间与希尔伯特空间均假定为复空间。

设 K = R 或 C。设 E、F 为 K 上的拓扑向量空间，u 为从 E 到 F 的一个稠定算子。设 D' 为满足下列条件的连续线性形式 $\lambda \in F'$ 组成的集合：存在连续线性形式 $\mu \in E'$ 在 u 的定义域上与 $\lambda \circ u$ 重合。

**a)** 集合 D' 是 F' 的向量子空间，线性形式 $\mu$ 由 $\lambda$ 唯一确定，且从 D' 到 E' 的映射 $\lambda \mapsto \mu$ 是线性的。

我们把 u 的转置记作 $^{t}u$ ，它是从 F' 到 E' 、以 D' 为定义域、由 $\lambda\mapsto\mu$（$\lambda\in D'$ ）给出的部分算子。

**b)** 假设 E 与 F 是局部凸的。算子 u 可闭当且仅当对偶 $\mathrm{F} \times \mathrm{dom}(^{t}u) \to \mathrm{K}$ 是分离的。

**c)** 假设 E 与 F 是局部凸的且 F 是半自反的。算子 u 可闭当且仅当 $^{t}u$ 稠定。

## 解答

**(a)** 两个连续线性形式在稠密子空间 $\operatorname{dom}u$ 上相等就处处相等，所以延拓唯一。延拓对线性组合相容，故 $D'$ 是子空间且所给映射线性。

**(b)** 记 $\Gamma=\Gamma_u\subset E\times F$。其连续零化子由
$$
(-\,{}^tu(\lambda),\lambda),\qquad \lambda\in D'
$$
组成。这是直接将连续形式 $(\alpha,\lambda)$ 代入 $(x,ux)$ 得到的。由局部凸空间的 Hahn–Banach 分离定理，$\overline\Gamma$ 是这些形式共同的零空间。特别地，$(0,y)\in\overline\Gamma$ 当且仅当所有 $\lambda\in D'$ 都满足 $\lambda(y)=0$。$\overline\Gamma$ 为某个算子的图当且仅当这样的 $y$ 只有零，等价于所给对偶分离 $F$；另一侧自动分离，因为 $D'\subset F'$。

**(c)** 赋予 $F'$ 强对偶拓扑，半自反性给出 $(F'_b)'=F$，其中右侧以求值泛函作用。因而由 Hahn–Banach，$D'$ 强稠密当且仅当它在 $F$ 的零化子为零，恰为 (b) 的条件。若用弱星拓扑，连续对偶已经由 $F$ 给出，同样的稠密性甚至无需半自反假设。

---
