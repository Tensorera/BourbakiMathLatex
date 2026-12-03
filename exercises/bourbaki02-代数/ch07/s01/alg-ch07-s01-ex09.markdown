## 题面

\*（闵可夫斯基定理）若 $a, b, c, d$ 是实数，且 $\mathbf{D} = \begin{vmatrix} a & b \\ c & d \end{vmatrix}$ ，则不等式 $|na + mb| \leqslant \mathbf{A}$ , $|nc + md| \leqslant \mathbf{B}$ 有非零整数解 $(n, m)$ ，只要 $\mathbf{A} > 0$ , $\mathbf{B} > 0$ , $\mathbf{D} > 0$ 且 $\mathbf{AB} \geqslant \mathbf{D}$ ，且这样的解只有有限多个（考虑离散子群 $\mathbf{G}$ ——$\mathbf{R}^2$ 中由 $(a, c)$ 和 $(b, d)$ 生成的子群——，并证明矩形 $\mathbf{E}$ ——由关系 $0 \leqslant x \leqslant \mathbf{A}$ , $0 \leqslant y \leqslant \mathbf{B}$ 定义，其面积大于在向量 $(a, c)$ 和 $(b, d)$ 上构造的平行四边形的面积——包含两个模 $\mathbf{G}$ 同余的不同向量；用反证法论证，注意到否则 $p^2$ 个矩形——它们由 $\mathbf{E}$ 借助平移（ $ha + kb$ , $hc + kd$ ）（其中 $0 \leqslant h < p$ 且 $0 \leqslant k < p$ ）得到——将是两两不相交的）。

## 解答

向量 $(a,c),(b,d)$ 张成格 $\Lambda$，其半开基本平行四边形 $P$ 面积为 $D$。先设 $AB>D$。把矩形 $E=[0,A]\times[0,B]$ 切成各个 $E\cap(P+\lambda)$，$\lambda\in\Lambda$，再分别平移回 $P$。只有有限多块，因为矩形有界而 $\Lambda$ 离散。若没有两个不同的 $E$ 中点模 $\Lambda$ 同余，平移后的各块两两不交，总面积便至多为 $D$，与 $AB>D$ 矛盾。因此有两个不同的点同余，取它们的差就得到所求非零格点，且其两个坐标绝对值分别不超过 $A,B$。

若 $AB=D$，取边界分别为 $(1+1/k)A,(1+1/k)B$ 的矩形，已证情形给出相应非零格点。这些格点全落在一个有界矩形中。线性同构把 $\Lambda$ 送回 $\mathbb Z^2$，故有界集中的格点只有有限多个。因此有同一非零格点在无穷多个 $k$ 中出现，取极限即满足原边界。也由同一有限性可知原问题的整数解有限。

---
