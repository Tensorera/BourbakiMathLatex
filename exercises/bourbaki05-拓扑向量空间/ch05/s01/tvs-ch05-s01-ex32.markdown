## 题面

设 $\mathrm{E}$ 是维数 $\geqslant 2$ 的赋范空间（实的或复的），使得对每个 $\varepsilon$（满足 $0 < \varepsilon < 2$），关系 $\| x \| = 1$、$\| y \| = 1$、$\| x - y \| \geqslant \varepsilon$（在 $\mathrm{E}$ 中）蕴含不等式 $\| \frac{1}{2}(x + y) \| \leqslant \left(1 - \frac{\varepsilon^2}{4}\right)^{1/2}$。证明 $\mathrm{E}$ 上的范数是准希尔伯特的。（化归为 E 是实且 2 维的情形，并按 V, p. 61 的习题 4, a) 的方式论证。）

## 解答

取 $\|x\|=\|y\|=1$，若距离为 $d\in(0,2)$，令 $\varepsilon=d$，则
$$
\|x+y\|^2+\|x-y\|^2\le4.
$$
$d=2$ 时令 $\varepsilon\uparrow2$，同样得结论；$d=0$ 则直接等号。齐次性给所有等范数向量的同一不等式，故由习题 4 a) 得范数来自内积。

---
