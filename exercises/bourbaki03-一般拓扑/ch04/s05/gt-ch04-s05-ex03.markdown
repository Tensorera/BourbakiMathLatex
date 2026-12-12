## 题面

设 $f$ 是定义在无穷集 $\mathbf{X}$ 上的实值函数，$\mathfrak{G}$ 是 $\mathbf{X}$ 的有限子集的余集所成的滤子。试证：$\limsup_{\mathfrak{G}} f$ 是所有这样的实数 $x$ （集合 $f([x, +\infty])$ 为无穷集）所成之集的上确界。

## 解答

这里应取逆像 $\{t\in X:f(t)\ge x\}$。设 $L=\inf_{F\subset X,\ F\ {\rm finite}}\sup_{X\setminus F} f$。若该逆像无限，则删掉任何有限集后仍有 $f\ge x$ 的点，故 $L\ge x$。反过来，若 $x<L$，每个余有限集中都有 $f>x$ 的点，否则其中的上确界不超过 $x$。因此该逆像不能有限。取所有这种 $x$ 的上确界即为 $L$，包括扩充值情形。

---
