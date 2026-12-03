## 题面

设 A 为主理想整环，设 M 为挠 A-模，设 x, y 为 M 的两个元素，并设 Aα 与 Aβ 分别为 x, y 的零化子；若 δ 为 α 与 β 的一个最大公因子，证明 $x + y$ 的零化子 Aγ 使得 γ 整除 α 与 β 的最小公倍数 αβ/δ，并且是 αβ/δ² 的倍数。当 α 与 β 是 A 的同一个不可约元素 π 的不同幂 $\pi^{\mu}$ , $\pi^{\nu}$ 时，证明 $\gamma = \pi^{\sup(\mu, \nu)}$ 。

## 解答

所有生成元都按相伴关系取。设 $L=\alpha\beta/\delta$。因为 $L$ 同时消去 $x,y$，故 $\gamma\mid L$。另一方面，$\gamma x=-\gamma y$ 同时被 $\alpha,\beta$ 消去，因而被 $\delta$ 消去。于是 $\alpha\mid\delta\gamma,\ \beta\mid\delta\gamma$，即 $L\mid\delta\gamma$。由此 $\alpha\beta/\delta^2\mid\gamma$。

若 $\mu<\nu$，则 $\pi^{\nu-1}x=0$ 而 $\pi^{\nu-1}y\ne0$，所以 $\pi^{\nu-1}(x+y)\ne0$。结合上界 $\gamma\mid\pi^\nu$ 即得结论。$\nu<\mu$ 时交换 $x,y$。

---
