## 题面

设 A 为星代数，N 为 A 的正规元所成的集合，$x \in N$，V 为 C 中 0 的邻域。存在 x 在 N 中的一个邻域 U，使得对每个 $y \in U$，有 $\mathrm{Sp}_{\mathrm{A}}(y) \subset \mathrm{Sp}_{\mathrm{A}}(x) + \mathrm{V}$ 与 $\mathrm{Sp}_{\mathrm{A}}(x) \subset \mathrm{Sp}_{\mathrm{A}}(y) + \mathrm{V}$。（利用 I，第 108 页命题 1 的推论、I，第 23 页的命题 3 以及 I，第 76 页的命题 10。）

## 解答

取 $\delta>0$ 使 $D(0,\delta)\subset V$。正规元的连续函数演算给出
$$
\|(\lambda-x)^{-1}\|=\frac1{\operatorname{dist}(\lambda,\operatorname{Sp}(x))}
$$
在预解集上成立，非幺时在 $C^*$ 加单位代数中计算。若正规元 $y$ 满足 $\|x-y\|<\delta$，且 $\operatorname{dist}(\lambda,\operatorname{Sp}(x))\ge\delta$，则 Neumann 级数使 $\lambda-y=(\lambda-x)(1-(\lambda-x)^{-1}(y-x))$ 可逆。于是 $\operatorname{Sp}(y)\subset\operatorname{Sp}(x)+D(0,\delta)$。交换 $x,y$ 重复同一论证，得反向包含。取 $U=\{y\in N:\|x-y\|<\delta\}$ 即可。

---
