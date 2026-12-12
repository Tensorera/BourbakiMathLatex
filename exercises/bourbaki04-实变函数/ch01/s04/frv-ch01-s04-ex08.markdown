## 题面

设 $f$ 是开区间 $I \subset \mathbf{R}$ 上的上半连续实值有限函数。这时 $f$ 凸当且仅当 $\limsup_{h \to 0, h \neq 0} \frac{f(x + h) + f(x - h) - 2f(x)}{h^2} \geqslant 0$ 对一切 $x \in I$ 成立。（先证明：对一切 $\varepsilon > 0$，函数 $f(x) + \varepsilon x^2$ 是凸的，使用 I, p.~31 的命题 9。）

## 解答

若凸，则每个对称二阶差非负，必要性立即。反之，固定 $\varepsilon>0$ 置 $g(x)=f(x)+\varepsilon x^2$，其对称二阶差除以 $h^2$ 的上极限至少为 $2\varepsilon>0$。若 $g$ 不凸，取一条弦使某内部图像点严格在弦上方。用该弦的仿射函数 $\ell$ 作差，$g-\ell$ 上半连续，在此闭区间取得正最大值且最大点在内部。该点的所有较小对称二阶差均 $\le0$，矛盾。故 $g$ 凸，再令 $\varepsilon\downarrow0$ 得 $f$ 凸。

---
