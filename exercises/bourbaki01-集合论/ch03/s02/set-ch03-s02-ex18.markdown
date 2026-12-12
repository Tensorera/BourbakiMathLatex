## 题面

¶ 在练习17（b）中定义的过程中，取 $\alpha_{0}=1+1$ （滥用记号，记为2），

$$
w (\xi) = \xi , \quad g (\xi , \eta) = \xi \eta .
$$

把 $f(\xi, \eta)$ 记作 $\xi^{\eta}$ ，并定义 $\alpha^{0}$ 为1（对所有序数 $\alpha$ ）；同时定义 $0^{\beta}$ 为0，且 $1^{\beta}$ 为1（对所有序数 $\beta \geqslant 1$ ）。

(a) 证明如果 $\alpha > 1$ 并且 $\beta < \beta'$ ，我们有 $\alpha^{\beta} < \alpha^{\beta'}$ 并且，对于每个序数 $\alpha > 1$ , $\alpha^{\xi}$ 是关于 $\xi$ 的正规函数符号。此外，如果 $0 < \alpha \leqslant \alpha'$ ，我们有 $\alpha^{\beta} \leqslant \alpha'^{\beta}$ .

(b) 证明 $\alpha^{\xi}.\alpha^{\eta} = \alpha^{\xi +\eta}$ 并且 $(\alpha^{\xi})^{\eta} = \alpha^{\xi \eta}$ .

(c) 证明：如果 $\alpha \geqslant 2$ 并且 $\beta \geqslant 1$ , $\alpha^{\beta} \geqslant \alpha \beta$ .

(d) 对于每一对序数 $\beta \geqslant 1$ 并且 $\alpha \geqslant 2$ ，存在三个序数 $\xi, \gamma, \delta$ 使得 $\beta = \alpha^{\xi}\gamma + \delta$ ，其中 $0 < \gamma < \alpha$ 并且 $\delta < \alpha^{\xi}$ ，并且这三个序数由这些条件唯一确定。

## 解答

对 $\alpha\ge2$，该构造给出 $\alpha^1=\alpha$、$\alpha^{\beta+1}=\alpha^\beta\alpha$（$\beta\ge1$），在非零极限处等于较低幂的上确界。按题定义 $\alpha^0=1$，后继式对 $\beta=0$ 也成立。保上确界均指非空族，如习题 17 中的说明，否则空族值为 $0$ 而 $\alpha^0=1$。

**(a)** 乘法 $g(\xi,\eta)=\xi\eta$ 在题给范围内满足 $g(\xi,\eta)>\xi$，并两参数递增，由习题 17 得正指数上的严格性和正规性。零指数值 $1$ 小于正指数的每个值，因而扩到全部指数。若 $2\le\alpha\le\alpha'$，对底数的单调性由习题 17(d)（或由幂的递推归纳）得到；底数 $1$ 和指数 $0$ 的情形直接按定义检查。

**(b)** 序数乘法结合且在右变量正规（左项非零），所以习题 17(e) 适用并给出两式（底数至少二且指数均正时）。指数为零则由幂和乘法的单位/零乘积定义检查。底数为 $1$ 时全为 $1$；底数为 $0$ 时，只需检查指数是否为零，并用两个序数的和、积何时为零，等式也成立。

**(c)** 对 $\beta\ge1$ 归纳。初始 $\alpha^1=\alpha$。若 $\alpha^\beta\ge\alpha\beta$，因为 $\alpha\ge2$ 且 $\alpha^\beta\ge\alpha$，有
$$
\alpha^{\beta+1}=\alpha^\beta\alpha
\ge\alpha^\beta\cdot2
=\alpha^\beta+\alpha^\beta
\ge\alpha\beta+\alpha
=\alpha(\beta+1).
$$
极限情形对归纳不等式取上确界即可。

**(d)** $\{\xi:\alpha^\xi\le\beta\}$ 含 $0$，且有界（$\alpha^\xi\ge\xi$，由严格递增和极限连续归纳得到）。它的上确界仍属于该集合，记为 $\xi_0$，则 $\alpha^{\xi_0}\le\beta<\alpha^{\xi_0+1}=\alpha^{\xi_0}\alpha$。由习题 15(f)，唯一写成 $\beta=\alpha^{\xi_0}\gamma+\delta$，其中 $\gamma<\alpha$、$\delta<\alpha^{\xi_0}$。$\gamma=0$ 会给出 $\beta<\alpha^{\xi_0}$，不可能。反过来，任何符合题意的三元组都满足 $\alpha^\xi\le\beta<\alpha^{\xi+1}$，故 $\xi$ 必为 $\xi_0$，再由带余分解唯一性得另外两项。

---
