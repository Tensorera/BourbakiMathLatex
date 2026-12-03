## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 u 为希尔伯特空间 E 上的一个稠定闭部分算子。下列断言等价：

**a)** 算子 u 是正规的；

**b)** 存在 E 上预解意义上可交换的自伴算子 $u_{1}$ 与 $u_{2}$ ，使得 $u = u_{1} + iu_{2}$ ；

**c)** 我们有 $\operatorname{dom}(u) = \operatorname{dom}(u^*)$ ，且 $\| u(x)\| = \| u^{*}(x)\|$ 对所有 $x\in \operatorname{dom}(u)$ 成立；

**d)** 我们有 $uu^{*} = u^{*}u$ 。

若 $u$ 的预解集非空，这些断言等价于

**e)** 对每个 $\lambda \notin \operatorname{Sp}(u)$ ，预解式 $\operatorname{R}(u, \lambda)$ 是正规的。

## 解答

**a) 与 b)。** 若 $u$ 正规，以同一个谱测度定义 $u_1=(\operatorname{Re}z)(u)$、$u_2=(\operatorname{Im}z)(u)$，二者自伴且预解式交换。$\operatorname{dom}u=\operatorname{dom}u_1\cap\operatorname{dom}u_2$，因为 $|z|^2=(\operatorname{Re}z)^2+(\operatorname{Im}z)^2$；积分给出 $u=u_1+iu_2$。反之，由习题 7(c)，交换的自伴对可以同时表示为乘以两个实值函数 $g_1,g_2$ 的算子。其和 $m_{g_1}+im_{g_2}$ 恰是 $m_{g_1+ig_2}$，因二者的定义域相等，且后者正规。

**a) 蕴含 c)。** 在谱表示中，$u$ 与 $u^*$ 分别乘 $z$ 与 $\overline z$，故定义域和范数均相同。

**c) 蕴含 d)。** 假设共同定义域为 $D$。由极化，$\langle ux,uy\rangle=\langle u^*x,u^*y\rangle$ 对 $x,y\in D$ 成立。对给定 $y\in D$，存在 $h\in E$ 使 $\langle ux,uy\rangle=\langle x,h\rangle$ 对所有 $x\in D$ 成立，当且仅当 $uy\in\operatorname{dom}u^*$，此时 $h=u^*uy$。对右端的形式同理，以 $u^{**}=u$ 得所对应算子 $uu^*$。故二者的定义域与值均相同。

**d) 蕴含 a)。** 有界变换满足
$$
1-b(u)^*b(u)=(1+u^*u)^{-1},\qquad
1-b(u)b(u)^*=(1+uu^*)^{-1}.
$$
第二式也可由 $b(u^*)=b(u)^*$ 对第一式取伴随算子版本得到。因此 $u^*u=uu^*$ 使 $b(u)$ 正规，按定义 $u$ 正规。

**e)。** 若 $u$ 正规，预解式为有界谱函数，自然正规。反过来，取一个预解点 $\lambda$，若 $B=R(u,\lambda)$ 正规，则 $B$ 可表示为乘以有界函数 $g$。因 $B$ 单射，$g\ne0$ 几乎处处，而 $B^{-1}$ 的定义域是 $1/g$ 的乘法定义域。于是 $u=\lambda-B^{-1}$ 也是正规乘法算子。

---
