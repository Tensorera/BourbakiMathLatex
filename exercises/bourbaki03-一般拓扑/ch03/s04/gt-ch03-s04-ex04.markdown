## 题面

给出一个豪斯多夫拓扑群 G 逆紧地作用于一个豪斯多夫拓扑空间 X 的例子，使得映射 $(s, x) \rightarrow s.x$ 不是闭的，且典范映射 $X \rightarrow X/G$ 不是闭的[参看习题 1 b)]。

## 解答

取 $G=\mathbb R$，$X=\mathbb R^2$，作用为 $s.(x,y)=(s+x,y)$。映射 $(s,(x,y))\mapsto((x,y),(s+x,y))$ 是到 $X^2$ 中“两个第二坐标相等”的闭子空间的同胚，逆由两个第一坐标之差给出。因此作用逆紧。轨道投影同胚于 $(x,y)\mapsto y$，它把闭双曲线 $xy=1$ 映为 $\mathbb R\setminus\{0\}$，故不闭。

另一方面，作用映射把 $G\times X$ 的闭子集 $\{(s,(x,y)):x=-s,\ sy=1\}$ 映为 $\{0\}\times(\mathbb R\setminus\{0\})$，这不是 $X$ 的闭集，故作用映射也不闭。

---
