## 题面

设 E 为 Banach 空间，K 为 E 的不止是一点的预紧子集，d 为 K 的直径。证明存在一点 $x_{0} \in K$ 和一个数 r，使 0 < r < d 且 $\|x - x_{0}\| \leqslant r$ 对所有 $x \in K$ 成立（取足够小的 $\varepsilon > 0$ 与 K 的 n 个点 $y_{1}, \ldots, y_{n}$ ，使 K 的每个点都在 $<\varepsilon$ 的距离内接近某个 $y_{j}$ ，并令 $x_{0} = \frac{1}{n}(y_{1} + \cdots + y_{n})$ 。）由此得出 Ryll-Nardzewski 定理对 E 中凸的强紧集的一个新证明。

## 解答

对于一般不凸 $K$，中心应在 $\operatorname{conv}K$，题面 $x_0\in K$ 不成立，例如 $K$ 恰由两个不同点组成时，每个点到另一点的距离正是 $d$。

取 $0<\varepsilon<d$，取 $K$ 中的有限 $\varepsilon$ 网 $y_1,\ldots,y_n$，置 $x_0=n^{-1}\sum_j y_j$。对任意 $x\in K$，至少一项 $\|x-y_j\|<\varepsilon$，且其余都至多 $d$。故可取 $r=(\varepsilon+(n-1)d)/n<d$。当 $K$ 凸时所取中心在 $K$。

对可逆仿射等距群在非空凸强紧集上的作用，取一个最小的非空紧凸不变集 $M$。若直径 $d>0$，上段使 $\{z\in M:\sup_{x\in M}\|x-z\|\le r\}$ 非空，它闭凸且因等距及满射性而不变，而且因 $r<d$ 是真子集，矛盾。故 $M$ 为固定点。这给出强紧情形的直径证明；一般远距仿射作用可用前题。

---
