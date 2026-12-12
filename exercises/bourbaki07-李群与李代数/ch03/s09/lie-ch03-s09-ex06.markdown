## 题面

**第 6 题**

令 $\Gamma$ 为 §4 练习 5 (b) 中定义的 3 维单连通幂零实李群. 令 $\alpha \in \mathbf{R}$ 为无理数. 令 P 为 $P$$\Gamma \times \mathbf{R}$ 的离散子群, 由 $((0,0,x),\alpha x)$ ($x \in \mathbf{Z}$) 组成. 令 $G = (\Gamma \times \mathbf{R}) / P$. 证明 $(G,G)$ 在 G 中不是闭的.$G$

## 解答

按题给的秩一离散子群，所称非闭性不成立。事实上，
$(\Gamma\times\mathbb R,\Gamma\times\mathbb R)=Z(\Gamma)\times\{0\}\simeq\mathbb R\times\{0\}$，因为 §4 第 5 题的 Heisenberg 群的每个中央元素都是交换子。取商后 $(G,G)$ 的原像为 $(Z(\Gamma)\times\{0\})P$，在中央 $\mathbb R^2$ 坐标中是 $\mathbb R\times\alpha\mathbb Z$。这是闭集，因此 $(G,G)$ 是闭的。

若再把中央向量 $(0,1)$ 加入 $P$ 的生成元，则得到题意所需的非闭导出群例子：新的 $P$ 是由 $(1,\alpha),(0,1)$ 生成的离散满格，而上述原像变为 $\mathbb R\times(\alpha\mathbb Z+\mathbb Z)$，因 $\alpha$ 无理而在中央平面稠密且不相等，所以其像不闭。

---
