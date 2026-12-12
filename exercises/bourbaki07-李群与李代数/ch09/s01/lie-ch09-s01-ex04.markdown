## 题面

**第 4 题**

证明命题 3（节 3）中的条件分别等价于下列每个条件：

(ii') 群 $\operatorname{Ad}(\mathbf{G})$ 在 $\operatorname{Aut}(\mathbf{L}(\mathbf{G}))$ 中相对紧。

(ii'\,') 群 $\operatorname{Ad}(\mathbf{G})$ 在 $\operatorname{End}(\mathbf{L}(\mathbf{G}))$ 中相对紧。

**(v)** G 的单位元 e 的每个邻域都包含一个在内自同构下稳定的 e 的邻域（参见~《积分》，§3，节 1，命题 1）。

## 解答

在命题 3 的有限分支假设下，原条件 (ii) 立即蕴含 (ii')、(ii'')。反之，若 \(\operatorname{Ad}(G)\) 在 \(\operatorname{End}(\mathfrak g)\) 中有界，则逆的集合也有界（它与原集合相同）。因此每个极限算子仍可逆：由统一逆范数界得统一正下界 \(\|Av\|\ge c\|v\|\)，并传到极限。括号保持条件是闭的，所以闭包含于 \(\operatorname{Aut}(\mathfrak g)\)，是紧群。在它上平均得 \(\operatorname{Ad}(G)\)-不变内积，正是命题 3 的 (iii)。这也处理了 (ii')。

不变内积的任意小球在 \(\operatorname{Ad}(G)\) 下稳定，其指数像给 (v)。反过来，取指数在半径 \(r\) 的球上为微分同胚，令 \(U\) 为 (v) 给出的、包含于半径 \(r/2\) 的指数球中的共轭稳定邻域。取 \(\delta>0\) 使半径 \(\delta\) 的球的指数像包含于 \(U\)。对 \(\|x\|<\delta\)，每个 \(g\) 及 \(0\le t\le1\) 有 \(\exp(t\operatorname{Ad}(g)x)\in U\)。若 \(\|\operatorname{Ad}(g)x\|\ge r/2\)，随 \(t\) 连续必达到半径 \(r/2\)，与指数在半径 \(r\) 球上的单射及 \(U\) 的包含关系矛盾。因此得到 \(\|\operatorname{Ad}(g)\|\le r/(2\delta)\) 的一致界，即 (ii'')。

---
