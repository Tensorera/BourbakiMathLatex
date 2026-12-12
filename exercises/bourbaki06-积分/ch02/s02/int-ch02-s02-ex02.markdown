## 题面

**a)** 设 L 是 Riesz 空间 E 上的一个正线性形式。考虑 E 的一个元素 a > 0 以及满足下列条件的正线性形式 $M \leqslant L$ 所成的集：$1^{\circ} M(x) = L(x)$ 对每个满足 $0 \leqslant x \leqslant a$ 的 x 成立；$2^{\circ} M(x) = 0$ 对每个与 a 互奇异的 $x \geqslant 0$ 成立。试证这个正线性形式的集有一个最大元素 $L_{a}$ ，且对每个 $x \geqslant 0$ ，$L_{a}(x) = \inf L(y)$ ，其中 y 取遍满足 $0 \leqslant y \leqslant x$ 且 x - y 与 a 互奇异的一切元素所成的集。试证 $L_{\lambda a} = L_{a}$ 对每个标量 $\lambda > 0$ 成立，且若 a 与 b 互奇异，则 $L_{a+b} \leqslant L_{a} + L_{b}$ 。若 E 是完全格序的，试证当 a 与 b 在 E 中互奇异时 $L_{a+b} = L_{a} + L_{b}$ 。

**b)** 取 E 为区间 $\mathbf{I} = [0,1]$ （属于 $\mathbf{R}$ ）上连续实值函数所成的 Riesz 空间，并取 $L(x) = x\left(\frac{1}{2}\right)$ ；试用一个例子证明可以有 $L_{a + b} < L_a + L_b$ ，对两个互奇异元素 $a, b$ （属于 $\mathbf{E}$ ）而言。

## 解答

**(a)** 对 $x\ge0$ 定义
$S_a(x)=\sup\{L(z):0\le z\le x,\ z\perp a\}$。
它取值在 $[0,L(x)]$。此函数加性：若 $z\le x+y$ 且 $z\perp a$，格的分解引理给 $z=z_1+z_2$，$0\le z_1\le x$、$0\le z_2\le y$，两项因受 $z$ 支配仍与 $a$ 奇异；反向可直接合并两边任意允许的项。故它延拓为正线性形式。置 $L_a=L-S_a$，即得题给下确界公式。若 $0\le x\le a$，这样的 $z$ 只能为零，故 $L_a(x)=L(x)$；若 $x\perp a$ 可取 $z=x$，故 $L_a(x)=0$。任一允许的 $M$ 对每个允许的 $z$ 都满足 $M(x)=M(x-z)\le L(x-z)$，所以 $M\le L_a$。正比例不改变奇异条件，故 $L_{\lambda a}=L_a$。

若 $a\perp b$，对 $z,w\le x$ 正且分别与 $a,b$ 奇异，$z\wedge w$ 与 $a+b$ 奇异，且 $z\vee w\le x$。故
$L(z)+L(w)=L(z\wedge w)+L(z\vee w)\le S_{a+b}(x)+L(x)$。
取两边的上确界并移项得 $L_{a+b}\le L_a+L_b$。若 $E$ Dedekind 完备，$S_a(x)=L(P_{B_a^\perp}x)$，因为这个投影正好是 $[0,x]$ 中与 $a$ 奇异的最大元。因此 $L_a=L\circ P_{B_a}$，而奇异两带的投影之和就是其并带的投影，得等号。

**(b)** 取 $a(t)=(1/2-t)^+$、$b(t)=(t-1/2)^+$。任一连续非负 $z\perp a$ 在左半区间为零，故也在 $1/2$ 为零；$z\perp b$ 同理。于是 $S_a=S_b=S_{a+b}=0$，故 $L_a=L_b=L_{a+b}=L$。在常数 $1$ 上比较可见 $L_{a+b}<L_a+L_b$。

---
