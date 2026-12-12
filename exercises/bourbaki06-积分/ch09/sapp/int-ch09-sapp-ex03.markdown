## 题面

设 E 与 F 是两个实向量空间，u 是 E 到 F 中的一个线性映射；若 Q 与 H 是 F 上的正二次型，使得 $\mathrm{H}(x)=0$ 蕴含 $\mathrm{Q}(x)=0$（对 $x\in F$），则 $\mathrm{Tr}\left(\mathrm{Q}\circ\mathrm{u}/\mathrm{H}\circ\mathrm{u}\right)\leqslant\mathrm{Tr}\left(\mathrm{Q}/\mathrm{H}\right)$。

## 解答

若 $(e_1,\ldots,e_m)$ 在 $E$ 上对 $H\circ u$ 标准正交，则 $(ue_1,\ldots,ue_m)$ 在 $F$ 上对 $H$ 标准正交。因此
\[
\sum_j(Q\circ u)(e_j)=\sum_jQ(ue_j)\le\operatorname{Tr}(Q/H).
\]
又 $(H\circ u)(x)=0$ 时由假设 $(Q\circ u)(x)=0$，故迹定义可直接取上述有限正交族的上确界。这就给出所求。

---
