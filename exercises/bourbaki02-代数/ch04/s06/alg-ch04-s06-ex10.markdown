## 题面

设 $a \in \mathbf{A}$。对每个多项式 $h \in \mathbf{A}[\mathbf{X}]$，令 $h_a(\mathbf{X}) = h(\mathbf{X} + a)$ ；证明 $\operatorname{res}(f_a, g_a) = \operatorname{res}(f, g)$，$\operatorname{dis}(f_a) = \operatorname{dis}(f)$ 。

## 解答

令 $\tau(h)=h(X+a)$。在任意固定次数上界的多项式自由模上，$\tau$ 在单项式基下是单位三角矩阵，故行列式为 $1$。计算结式的 Sylvester 线性映射为 $(u,v)\mapsto uf+vg$。将 $f,g$ 换成 $f_a,g_a$，新映射等于原映射先在源使用 $\tau^{-1}$、再在目标使用 $\tau$。两处所加行列式均为 $1$，故结式不变。

判别式也不变。在通用系数环的分式域中，平移使所有根由 $r_i$ 变为 $r_i-a$，首项系数和各根差不变。故乘积公式给出同一判别式。它是系数的整系数多项式恒等式，可从通用系数环特化到任意交换环 $A$。

---
