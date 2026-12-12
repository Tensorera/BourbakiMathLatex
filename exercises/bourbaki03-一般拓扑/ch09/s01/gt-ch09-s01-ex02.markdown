## 题面

设 $f$ 是 $\mathbf{X} \times \mathbf{X}$ 到 $[0, +\infty]$ 中的一个映射。那么，由诸集 $\overline{f}^{1}([0, a])$ （其中 $a$ 取遍所有实数 $>0$ ）组成的族，构成 $\mathbf{X}$ 上某个一致结构的围域基本系，当且仅当 $f$ 满足下列条件：$a) f(x, x) = 0$ 对所有 $x \in \mathbf{X}$ 成立；$b)$ 对每个 $a > 0$ ，存在 $b > 0$ ，使得关系 $f(x, y) \leqslant b$ 蕴含 $f(y, x) \leqslant a$ ；$c)$ 对每个 $a > 0$ ，存在 $c > 0$ ，使得关系 $f(x, z) \leqslant c$ 与 $f(z, y) \leqslant c$ 蕴含 $f(x, y) \leqslant a$ 。

条件 $b)$ 与 $c)$ 特别在下述情形得到满足：存在 $\varphi$ ——一个 $I = [0, +\infty]$ 到其自身上的连续映射，它在点 $0$ 处取值零——以及 $\psi$ ——一个 $I \times I$ 到 $I$ 中的连续映射，它在点 $(0, 0)$ 处取值零——使得恒有

$$
f (y, x) \leqslant \varphi (f (x, y)) \quad \text { and } \quad f (x, y) \leqslant \psi (f (x, z), f (z, y)).
$$

## 解答

令 $E_a=\{(x,y):f(x,y)\le a\}$。它们非空指标有向，且 $E_{\min(a,b)}=E_a\cap E_b$。包含对角线等价于 a)，对换坐标的公理等价于对每个 $a$ 可取 $E_b^{-1}\subset E_a$，即 b)。围域合成公理等价于对每个 $a$ 可取 $E_c\circ E_c\subset E_a$，即 c)。故这些条件恰好刻画一致结构基本系。

附加条件下，$\varphi$ 在 $0$ 连续且 $\varphi(0)=0$，故给定 $a>0$ 可取 $b>0$ 使 $\varphi([0,b])\subset[0,a]$。同理由 $\psi$ 在 $(0,0)$ 的连续性可取 $c>0$ 使 $\psi([0,c]^2)\subset[0,a]$。代入已知不等式即得 b)、c)。

---
