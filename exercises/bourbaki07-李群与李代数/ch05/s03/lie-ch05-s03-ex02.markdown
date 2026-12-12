## 题面

**第 2 题**

设 V 是一个赋有内积的有限维实向量空间，F 是 V 的正交群中由反射生成的有限子群，$\Lambda$ 是 V 的一个在 F 下稳定的离散子群，W 是 V 中由 F 与以属于 $\Lambda$ 的向量为平移向量的诸平移所生成的位移群。设 H 是 V 中使 $s_{H} \in F$ 的超平面 H 的集合。设 R 是与 H 的某个元素正交的 $\Lambda$ 中元素的集合。

**a)** W 由反射生成当且仅当 R 生成 $\Lambda$。

**b)** 在 $\mathbf{R}^2$（赋有内积 $((x,y),(x',y'))\mapsto xx' + yy'$）中，设

$$
e _ {1} = (1, 0), \quad e _ {2} = \left(- \frac {1}{2}, \frac {\sqrt {3}}{2}\right), \quad e _ {3} = \left(- \frac {1}{2}, - \frac {\sqrt {3}}{2}\right), \quad \Delta_ {i} = \mathbf {R} e _ {i},
$$

F 是由诸 $s_{\Delta_{i}}$ 生成的二面体群，$\Lambda$ 是 $R^{2}$ 的一个离散子群，由诸 $e_{i}$ 生成，该子群在 F 下稳定。证明 W 不由反射生成。

## 解答

a) \(W=\Lambda\rtimes F\)。若 \(t_\lambda w\) 是仿射反射，其线性部 \(w\) 必是某个 \(s_H\)，且 \(\lambda\in H^\perp\)，因为固定点方程为 \((1-s_H)x=\lambda\)。反之，对这类 \(\lambda\)，\(t_\lambda s_H\) 就是关于 \(H+\lambda/2\) 的反射。因此所有反射生成的群由原来的线性反射及平移 \(t_\lambda\)（\(\lambda\in R\)）生成。\(R\) 在 \(F\) 下稳定，故该群为 \(\langle R\rangle\rtimes F\)，给出判据。

b) 以 \(e_1,e_2\) 为 \(\Lambda\) 的基，\(e_3=-e_1-e_2\)。三条反射轴就是给定的 \(\Delta_i\)。向量 \(a e_1+b e_2\) 垂直于三者之一时，分别有 \(2a=b\)、\(2b=a\)、\(a+b=0\)。每一种都推出 \(a+b\equiv0\pmod3\)。因此 \(R\) 生成的群位于指数 \(3\) 的真子格 \(\{a+b\equiv0\pmod3\}\) 中，由 a) 得结论。

---
