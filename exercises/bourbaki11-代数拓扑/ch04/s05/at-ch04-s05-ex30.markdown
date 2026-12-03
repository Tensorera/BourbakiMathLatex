## 题面

令 $v = (v_{1},\ldots ,v_{n})\colon \mathbf{R}^{n}\to \mathbf{R}^{n}$ 是 $\mathrm{C}^1$ 类映射，令 $\delta$ 是满足 $>0$ 的实数；作如下假设：

- $v$ 的支集包含于 $[- \delta, 1 + \delta] \times \mathring{\mathbf{B}}_{n-1}$ 中；

- 对每个 $x \in [0, 1 - \delta[$，都有 $v_1(x, 0, \ldots, 0) > 0$，且 $v_1(1, 0, \ldots, 0) = 0$；

- 对每个 $x \in [0,1]$，都有 $v_{2}(x,0,\ldots,0) = \cdots = v_{n}(x,0,\ldots,0) = 0$。

令 $\Phi\colon\mathbf{R}^{n}\times\mathbf{R}\to\mathbf{R}^{n}$ 为映射 $(x,t)\mapsto v(x)$ 的积分流（VAR，9.1.3）；对 $t\in\mathbf{R}$，令 $\Phi_{t}$ 为映射 $x\mapsto\Phi(x,t)$。

**a)** 证明存在实数 $\tau$，使得 $\Phi_{\tau}([0,1] \times \{0\}) \subset [1 - \delta, 1] \times \{0\}$。

**b)** 令 $j\colon[-\delta,1+\delta]\times\mathbf{B}_{n-1}\to\mathbf{R}^{n}$ 是连续单射映射。对每个 $t\in[0,1]$，置 $\mathrm{A}_{t}=j([t,1]\times\{0\})$。证明对每个 $t\in]0,1[$，子空间 $A_{0}$ 和 $A_{t}$ 同痕。

**c)** 设 P 是 $\mathbf{R}^{n}$ 中同胚于 $[0,1]$ 且为有限族线段之并的子集。证明 P 与一条线段同痕。

## 解答

---
