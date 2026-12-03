## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 u 为复希尔伯特空间 E 中的部分算子。

**a)** 假设 u 是正的对称算子。设 $F(u)$ 为 u 的弗里德里希斯扩张，q 为与 $F(u)$ 相伴的正部分形式。证明 $\mathrm{F}(u)$ 是 $u$ 的唯一一个定义域包含于 $\operatorname{dom}(q)$ 的自伴扩张。

**b)** 假设 $u$ 是具有稠密定义域的闭部分算子。设 $q$ 为以 $\operatorname{dom}(u)$ 为定义域、由 $q(x,y) = \langle u(x) \mid u(y) \rangle$ 定义的正部分形式。证明表示 $q$ 的自伴部分算子是 $v = u^{*}u$ 。

**c)** 我们假设 u 对称且 $u^{2}$ 有稠密定义域。部分算子 $u^{2}$ 对称且正；$u^{2}$ 的弗里德里希斯扩张等于 $u^{*}u$ 。

## 解答

**(a)** $q$ 是 $u$ 在 $\operatorname{dom}u$ 上的正形式之闭包，故 $\operatorname{dom}u$ 在 $\operatorname{dom}q$ 的形式范数下稠密。若 $V$ 为题述的自伴扩张，对 $y\in\operatorname{dom}V$ 和 $x\in\operatorname{dom}u$，有 $q(x,y)=\langle ux,y\rangle=\langle x,Vy\rangle$。借上述稠密性，这一等式延拓到所有 $x\in\operatorname{dom}q$，从而按形式表示算子的定义，$y\in\operatorname{dom}F(u)$ 且 $F(u)y=Vy$。于是 $V\subset F(u)$，由自伴算子的极大对称性，两者相同。

**(b)** $q$ 的形式范数就是 $u$ 的图范数，所以 $q$ 稠定且闭。对 $y\in\operatorname{dom}u$，映射 $x\mapsto q(x,y)$ 关于底空间范数有界，恰当 $uy\in\operatorname{dom}u^*$；此时 $q(x,y)=\langle x,u^*uy\rangle$。因此表示算子等于 $u^*u$。

**(c)** 对 $x,y\in\operatorname{dom}u^2$，对称性给出 $\langle x,u^2y\rangle=\langle ux,uy\rangle$。故 $u^2$ 对称且正，而其 Friedrichs 形式是 $\|ux\|^2$ 从 $\operatorname{dom}u^2$ 的闭包。准确地说，若 $T=\overline{u|_{\operatorname{dom}u^2}}$，则该形式为 $T$ 的图形式，按 (b) 得 $F(u^2)=T^*T$。当 $u$ 闭且 $\operatorname{dom}u^2$ 是 $u$ 的图范数核心时，这便是 $u^*u$。

单有题设的底空间稠密性不能得到最后一个等式。例如在 $L^2(0,1)$ 中令 $u=-i\,d/dx$，定义域取 $C_c^\infty(0,1)+\mathbb C f$，其中 $f(x)=1+x(1-x)$。所有定义域向量的两端值相等，所以分部积分给出对称性。因为 $f'$ 两端分别为 $1,-1$，一个定义域元素的导数只有在其 $f$ 系数为零时才仍在此定义域，故 $\operatorname{dom}u^2=C_c^\infty(0,1)$，在 $L^2$ 中稠密。其平方的 Friedrichs 扩张是 Dirichlet 拉普拉斯。另一方面，$u$ 闭包的定义域为周期条件 $H^1_{\rm per}(0,1)$，故 $u^*$ 为周期一阶算子。因此常值函数 $1$ 不在 $u^*u$ 的定义域中（$1$ 不属于 $\operatorname{dom}u$），而且该定义域并非 Dirichlet 拉普拉斯的定义域：取支撑延伸到端点但端点值为零的 $H^2$ 函数，例如 $x(1-x)$，它属于后者，却不属于原 $\operatorname{dom}u$。两算子不能相等。

---
