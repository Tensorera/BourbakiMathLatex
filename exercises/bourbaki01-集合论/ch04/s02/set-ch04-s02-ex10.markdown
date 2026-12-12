## 题面

\* 设 $\Sigma$ 令 A 为具有完备阿基米德有序域结构物种的集合。对于每个赋予该物种结构的集合 A， $\Sigma$ ，让 $\varphi_{\mathbf{A}}$ 是唯一的同构 $\mathbf{A}$ 到上 $\mathbf{R}$ 。如果 $\mathbf{A}, \mathbf{B}$ 是两个配备了物种结构的集合，证明 $\Sigma$ 的态射 $\mathbf{A}$ 进入。 $\mathbf{B}$ 可以被视为映射 $f$ 的 $\mathbf{A}$ 进入。 $\mathbf{B}$ 使得 $\varphi_{\mathbf{B}}(f(x)) \geqslant \varphi_{\mathbf{A}}(x)$ 对于所有 $x \in \mathbf{A}$ 对于这一态射概念，证明存在双射态射但不是同构，尽管该物种 $\Sigma$ 是单值的。*

## 解答

以 $\varphi_A$ 识别各对象与 $\mathbb R$，条件即所代表的映射 $u$ 满足 $u(x)\ge x$。恒等满足；$u,v$ 满足时 $v(u(x))\ge u(x)\ge x$，故复合满足。结构同构都表示为实数上的恒等映射。若 $u$ 及其逆都满足条件，代入 $y=u(x)$ 得 $x=u^{-1}(u(x))\ge u(x)\ge x$，说明这类态射中的同构确为原结构同构。另一方面 $x\mapsto x+1$ 为双射态射，逆映射在每一点都小于该点，故非同构。单值性来自完备阿基米德有序域之间同构的存在和唯一性。

---
