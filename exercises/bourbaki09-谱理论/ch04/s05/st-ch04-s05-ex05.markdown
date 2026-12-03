## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 u 为希尔伯特空间 E 上的一个正规部分算子。u 的剩余谱是空的。

## 解答

对任意 $\lambda\in\mathbb C$，正规算子的谱表示表明 $u-\lambda$ 及其伴随 $u^*-\bar\lambda$ 具有相同的核，都是单点 $\{\lambda\}$ 的谱投影的像（也可直接用两者在共同定义域上的范数相等）。又对稠定算子有
$$
\overline{\operatorname{ran}(u-\lambda)}^\perp=\ker(u^*-\bar\lambda).
$$
因此 $u-\lambda$ 若单射，其像即稠密。这排除了剩余谱。

---
