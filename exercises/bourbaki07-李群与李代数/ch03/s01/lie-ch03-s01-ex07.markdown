## 题面

**第 7 题**

设 E 是 R 上的完备可赋范空间，F 是 E 的闭向量子空间，并且不存在从 E 到 $\mathbf{F} \times (\mathbf{E}/\mathbf{F})$ 的双连续线性双射。令 X 为解析流形 $R \times E \times F$。令 G 为 F 的加法群，它通过映射

$$
(g, (\lambda , e, f)) \mapsto (\lambda , e + g, f + \lambda g)
$$

从 $\mathbf{G} \times \mathbf{X}$ 到 $\mathbf{X}$ 的作用映射。对所有 $x \in \mathbf{X}$，令 $\mathbf{R}_x$ 为 $x$ 的 G-轨道，它是 $\mathbf{X}$ 的准子流形。于是命题 10 的条件 (a) 得到满足，但不存在具有下列性质的有序对 $(\mathbf{Y}, \pi)$：$\mathbf{Y}$ 是解析流形，$\pi$ 是从 $\mathbf{X}$ 到 $\mathbf{Y}$ 的态射，且对所有 $x \in \mathbf{X}$，

$$
\mathrm{T} _ {x} (\pi): \mathrm{T} _ {x} (\mathrm{X}) \rightarrow \mathrm{T} _ {\pi (x)} (\mathrm{Y})
$$

是满射的，且核为 $\mathrm{T}_x(\mathbf{R}_x)$。

（假设 $(\mathrm{Y},\pi)$ 存在。令 $\mathbf{H}$ 为 $\mathbf{Y}$ 在 $\pi (0,0,0)$ 处的切空间。于是 $\mathbf{H}$ 同构于 $\mathbf{R}\times \mathbf{F}\times (\mathrm{E} / \mathrm{F})$。另一方面，$\mathbf{H}$ 与 $\mathrm{T}_{\pi (x)}\mathrm{Y}$ 同构，当 $x$ 充分接近 $(0,0,0)$ 时，因而同构于 $\mathbf{R}\times \mathbf{E}$。）

## 解答

群作用自由，因为 $e+g=e$ 蕴含 $g=0$。作用图映射 $(g,x)\mapsto(x,gx)$ 是到下列闭子集的同胚：其中 $\lambda'=\lambda$、$e'-e\in F$、$f'-f=\lambda(e'-e)$。这些条件是闭的，逆映射从 $e'-e$ 连续恢复 $g$。因此作用适当，满足命题 10(a)。各轨道都是平移后的闭图
$$
\{(0,u,\lambda u):u\in F\};
$$
故为准子流形，其切空间正是这个图。

反设存在所求 $\pi$。由 Banach 空间开映射定理，其满射切映射给出目标切空间与按该核取商的双连续线性同构。若 $\lambda=0$，该商为 $\mathbb R\times(E/F)\times F$。若 $\lambda\ne0$，以 $(a,e,f)\mapsto(a,e-f/\lambda)$ 取商，得到 $\mathbb R\times E$。取非零且充分小的 $\lambda$ 与 $e=f=0$，连续性保证其像与原点的像在 $\mathbf Y$ 的同一坐标邻域，故两目标切空间同构。于是 $\mathbb R\times E\simeq\mathbb R\times(E/F)\times F$。

可消去共同的一维因子：在同一个空间中，两个闭超平面总双连续线性同构。确实，取一个不属于任一超平面的向量，沿它的张成直线从一个超平面投影到另一个，即有连续线性逆映射的同构。用给定同构将两个余维一的因子放在同一空间中，即得 $E\simeq F\times(E/F)$，与假设矛盾。

---
