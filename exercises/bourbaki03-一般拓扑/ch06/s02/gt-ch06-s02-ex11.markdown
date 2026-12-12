## 题面

设 $C_{n,p}$ 是 $R^{n}$ 中由方程

$$
x _ {1} ^ {2} + x _ {2} ^ {2} + \dots + x _ {p} ^ {2} - x _ {p + 1} ^ {2} - \dots - x _ {n} ^ {2} = 0 \quad (\mathrm{I} \leqslant p \leqslant n - \mathrm{I}).
$$

所定义的“二次锥面”，证明 $\{0\}$ 在 $\mathbf{C}_{n,p}$ 中的补集同胚于 $\mathbf{S}_{p-1} \times \mathbf{S}_{n-p-1} \times \mathbf{R}$ 。

## 解答

写坐标为 $(u,v)\in\mathbf R^p\times\mathbf R^{n-p}$。锥面去掉原点后，$\|u\|=\|v\|=r>0$。所求同胚取
\[
(u,v)\longmapsto(u/r,v/r,\log r),
\]
其逆为 $(s,t,c)\mapsto(e^cs,e^ct)$，两者均连续。

---
