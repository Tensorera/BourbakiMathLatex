## 题面

在下面的习题中，所有 Banach 空间都取在 C 上。

设 $u$ 为复 Hilbert 空间 E 的自同态，使得 $u$ 的谱包含于 C 中的开单位圆盘。设 F 为由 E 的元素组成的平方可和序列所构成的 Hilbert 空间 $\ell_{\mathrm{E}}^{2}(\mathbf{N})$（EVT，V，第 18 页，例），并设 $s_{\mathrm{F}}$ 为 F 的由下式确定的自同态

$$
s _ {\mathrm{F}} (a _ {0}, a _ {1}, \ldots , a _ {n}, \ldots) = (a _ {1}, \ldots , a _ {n} \ldots).
$$

存在 F 的一个闭子空间 H 与一个连续的双射线性映射 $v: E \rightarrow H$，使得 $u = v^{-1}s_{F}v$。

## 解答

由谱半径公式，有 $q<1$、$C<\infty$ 使 $\|u^n\|\le Cq^n$。设
$$
v(x)=(x,ux,u^2x,\ldots)\in\ell_E^2(\mathbb N).
$$
它有界，且 $\|v(x)\|\ge\|x\|$，所以单射、像 $H=v(E)$ 闭，逆由取第一坐标给出。又 $s_F v(x)=(ux,u^2x,\ldots)=v(ux)$，故 $H$ 在 $s_F$ 下不变，且 $u=v^{-1}s_F v$。

---
