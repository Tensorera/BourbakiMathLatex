## 题面

**第 2 题**

设 $\mathrm{P} = \{z\in \mathbf{C}|\mathcal{I}(z) > 0\}$。设 $\mathbf{G}$ 是由双射 $z\mapsto az + b$ 在 $\mathrm{P}(a > 0,b\in \mathbf{R})$ 上组成的群。于是 $\mathbf{G}$ 在 $\mathrm{P}$ 上单纯传递地作用，这使我们能够将 $\mathbf{P}$ 的复解析流形结构传递给 $\mathbf{G}$。证明所得结构在 $\mathbf{G}$ 的左平移下不变，但在右平移下不变。

## 解答

以 $g_{a,b}(z)=az+b$ 表示元素，把 $g_{a,b}$ 识别为 $g_{a,b}(i)=b+ia$。左乘 $g_{a_0,b_0}$ 在这一坐标中为 $z\mapsto a_0z+b_0$，是全纯自同构。右乘 $g_{a_0,b_0}$ 则将 $(a,b)$ 送到 $(aa_0,b+ab_0)$，即
$$
x+iy\longmapsto x+b_0y+i a_0y .
$$
此仿射映射满足 Cauchy–Riemann 条件当且仅当 $a_0=1,b_0=0$。故左平移保持所给结构，非单位的右平移均不保持；题末第二个“不变”应读作“不保持解析结构”。

---
