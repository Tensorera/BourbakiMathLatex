## 题面

设 A 是一个交换域，E 是 A 上的一个向量空间，具有可数无穷基 $(e_n)_{n \geqslant 1}$ 。如下定义 E 上的一个双线性型 $\Phi$ ：令 $\Phi(e_{i+1}, e_i) = 1$ （对 $i \geqslant 1$ ），$\Phi(e_k, e_j) = 0$ （对 $k \neq j + 1$ 与 $j \geqslant 1$ ）。证明线性映射 $d_\Phi$ （与 $\Phi$ 右相伴者）是单射，但线性映射 $s_\Phi$ （与 $\Phi$ 左相伴者）不是单射。

## 解答

按定义 $d_\Phi(y)(x)=\Phi(x,y)$、$s_\Phi(x)(y)=\Phi(x,y)$。写 $y=\sum_j b_j e_j$，则 $\Phi(e_{j+1},y)=b_j$，故 $d_\Phi(y)=0$ 蕴含 $y=0$。另一方面 $\Phi(e_1,y)=0$ 对所有 $y$ 成立，所以 $0\ne e_1\in\ker s_\Phi$。

---
