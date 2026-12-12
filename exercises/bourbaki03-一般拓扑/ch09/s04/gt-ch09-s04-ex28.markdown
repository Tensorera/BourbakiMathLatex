## 题面

设 X 是度量空间，d 是 X 上的度量，A 是 X 的一个闭子集，并设 $f: A \to [1, 2]$ 是连续实值函数。证明 X 上的实值函数 g——$g(x) = f(x)$ （若 $x \in A$ ），而

$$
g (x) = \frac {\mathrm{1}}{d (x , \mathrm{A})} \inf _ {y \in \mathrm{A}} (f (y) d (x, y))
$$

若 $x \in \mathbb{C}A$ 则取上式——在 $X$ 上连续。由此对度量空间给出定理 2 的一个证明。

## 解答

若 $A$ 为空，延拓可任取常数，以下设 $A$ 非空。令 $u(x)=\inf_{y\in A}f(y)d(x,y)$。族中每个函数关于 $x$ 都为 $2$-Lipschitz，故下包络也为 $2$-Lipschitz（在两点用同一候选点比较后取下确界）。于是 $g=u/d(\cdot,A)$ 在 $X\setminus A$ 连续，而且 $1\le g\le2$。

固定 $a\in A$，当 $x\notin A$ 趋于 $a$，$d(x,A)\to0$。对任意 $\epsilon>0$，选择 $y_x\in A$ 使 $d(x,y_x)<(1+\epsilon)d(x,A)$，则 $y_x\to a$，且 $g(x)\le(1+\epsilon)f(y_x)$。令 $\epsilon\downarrow0$ 得上极限至多 $f(a)$。对下界，取 $\delta>0$ 使 $d(y,a)<\delta$ 时 $f(y)\ge f(a)-\epsilon$。如此的 $y$ 都使比值 $f(y)d(x,y)/d(x,A)$ 至少为 $f(a)-\epsilon$；其余 $y$ 在 $x$ 足够近 $a$ 时有 $d(x,y)\ge\delta/2$，故该比值至少 $\delta/(2d(x,A))$，也最终大于 $f(a)-\epsilon$。取候选点的下确界并令 $\epsilon\downarrow0$，得下极限至少 $f(a)$。所以 $g$ 在边界连续。

仿射换元给出任意闭有界实区间值函数的同范围延拓。若原函数有限实值而可能无界，用同胚先将其值域放入 $]1,2[$，用已证公式延到 $[1,2]$。把延拓 $g$ 改成 $(g+(3/2)d(\cdot,A))/(1+d(\cdot,A))$，它在 $A$ 上不变且全空间取值于 $]1,2[$；再作逆换元即可。这给出度量空间的 Tietze 延拓定理。

---
