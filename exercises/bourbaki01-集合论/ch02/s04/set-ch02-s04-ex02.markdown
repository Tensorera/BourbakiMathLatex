## 题面

设 G 是一个图。证明对于每个集合 X，我们有

$$
\mathrm{G} (\mathrm{X}) = \operatorname{pr} _ {2} (\mathrm{G} \cap (\mathrm{X} \times \operatorname{pr} _ {2} \mathrm{G})) \quad \text { 且 } \quad \mathrm{G} (\mathrm{X}) = \mathrm{G} (\mathrm{X} \cap \operatorname{pr} _ {1} \mathrm{G}).
$$

## 解答

$z\in G\langle X\rangle$ 等价于存在 $x\in X$ 满足 $(x,z)\in G$。对这样的见证，自动有 $z\in\operatorname{pr}_2G$ 和 $x\in\operatorname{pr}_1G$。把前一条件写进图的限制便得第一个等式，把后一条件写进 $X$ 便得第二个等式。反向包含也由同一见证给出。

---
