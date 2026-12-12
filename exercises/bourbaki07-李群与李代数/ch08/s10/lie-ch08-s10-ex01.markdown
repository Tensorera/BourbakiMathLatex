## 题面

**第 1 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $\mathfrak{s} = \mathfrak{sl}(2, k)$，$\mathfrak{g} = \mathfrak{sl}(3, k)$。把 $\mathfrak{s}$ 与 $\mathfrak{g}$ 的一个子代数相识别（借助 $\mathfrak{s}$ 的 3 次不可约表示）。证明 $\mathfrak{g}$ 的包含 $\mathfrak{s}$ 且在 $\operatorname{ad}_{\mathfrak{g}}\mathfrak{s}$ 下稳定的子空间都等于 $\mathfrak{s}$ 或 $\mathfrak{g}$；由此推出 $\mathfrak{s}$ 在 $\mathfrak{g}$ 的异于 $\mathfrak{g}$ 的子代数中是极大的。

## 解答

记 $\mathfrak{sl}_2$ 的最高权 $j$ 的单模为 $L(j)$。题中的三维模是自对偶的 $L(2)$。由 Clebsch–Gordan 分解，$\operatorname{End}(L(2))$ 作为 $\mathfrak s$-模为
$$
L(2)\otimes L(2)^*\simeq L(4)\oplus L(2)\oplus L(0).
$$
其中 $L(0)$ 是标量直线，迹零子空间为前两项。嵌入的 $\mathfrak s$ 是三维伴随单模，故正是唯一的 $L(2)$ 因子。因此 $\mathfrak g/\mathfrak s\simeq L(4)$ 简单，含 $\mathfrak s$ 的稳定子空间只有所列的两个。任何含 $\mathfrak s$ 的子代数必在其伴随作用下稳定，所以 $\mathfrak s$ 是极大真子代数。

---
