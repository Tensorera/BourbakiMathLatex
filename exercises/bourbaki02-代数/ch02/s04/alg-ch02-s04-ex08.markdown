## 题面

设 E、F 是交换环 C 上的两个有限生成投射模。证明：若 u 是 E 的一个自同态，v 是 F 的一个自同态，则 $\operatorname{Tr}(u \otimes v) = \operatorname{Tr}(u)\operatorname{Tr}(v)$ .

## 解答

取 $E,F$ 的有限对偶基 $(e_i,e_i^*)$、$(f_j,f_j^*)$，即恒等映射分别写成 $x\mapsto\sum_i e_i^*(x)e_i$、$y\mapsto\sum_j f_j^*(y)f_j$。因此 $E\otimes_C F$ 的一组对偶基是 $(e_i\otimes f_j,e_i^*\otimes f_j^*)_{i,j}$。代入投射模上迹的求值公式得
$$
\operatorname{Tr}(u\otimes v)=
\sum_{i,j}e_i^*(u(e_i))f_j^*(v(f_j))
=\operatorname{Tr}(u)\operatorname{Tr}(v).
$$

---
