## 题面

**第 12 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

$\mathfrak{sl}(n,k)$ 的 Killing 型是 $(X,Y)\mapsto 2n\operatorname {Tr}(XY)$。$\mathfrak{sp}(n,k)$（$n$ 为偶数时）的 Killing 型是 $(X,Y)\mapsto (n + 2)\operatorname {Tr}(XY)$。$\mathfrak{o}_S(n,k)$（其中 $S$ 是秩为 $n$ 的非退化对称矩阵）的 Killing 型是 $(X,Y)\mapsto (n - 2)\operatorname {Tr}(XY)$。

## 解答

对 $\mathfrak{sl}_n$，在 $\operatorname{End}(k^n)$ 上展开 $\operatorname{ad}X=L_X-R_X$。同侧两项的迹各为 $n\operatorname{Tr}(XY)$；混合项的迹为 $\operatorname{Tr}(X)\operatorname{Tr}(Y)=0$。标量补空间上的伴随作用为零，故 Killing 型为 $2n\operatorname{Tr}(XY)$。

对正交与辛代数，分别用 $\bigwedge^2 V$ 与 $S^2 V$ 识别伴随模。设 $A= X\otimes I+I\otimes X,\ B=Y\otimes I+I\otimes Y$，$S$ 为交换因子的算子。展开得 $\operatorname{Tr}(AB)=2n\operatorname{Tr}(XY)$，且用 $\operatorname{Tr}(S(U\otimes V))=\operatorname{Tr}(UV)$ 得 $\operatorname{Tr}(SAB)=4\operatorname{Tr}(XY)$。投影 $(1-S)/2$ 和 $(1+S)/2$ 分别给 $(n-2)\operatorname{Tr}(XY)$、$(n+2)\operatorname{Tr}(XY)$。

---
