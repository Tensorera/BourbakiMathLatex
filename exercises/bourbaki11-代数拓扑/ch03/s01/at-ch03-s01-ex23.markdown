## 题面

设 X 和 Y 是拓扑空间。同伦 $\sigma\colon\mathrm{X}\times\mathbf{I}\to\mathrm{Y}$ 若存在实数 $\delta>0$，使得 $\sigma(x,t)=\sigma(x,0)$ 对所有 $x\in\mathrm{X}$ 和每个 $t\in[0,\delta]$ 都成立，则称其为平稳的。设 A 是 X 的闭子空间；记 $j$ 为 A 到 X 的典范嵌入。如果对于每个拓扑空间 Y、每个连续映射 $f\colon\mathrm{X}\to\mathrm{Y}$ 以及每个平稳同伦 $\sigma\colon\mathrm{A}\times\mathbf{I}\to\mathrm{Y}$（其起点等于 $f\mid\mathrm{A}$），都存在同伦 $\widetilde{\sigma}\colon\mathrm{X}\times\mathbf{I}\to\mathrm{Y}$，其起点为 $f$，并延拓 $\sigma$，则称对 (X,A) 的平稳同伦同伦扩张性质成立。

**a)** 证明下列性质等价：

**(i)** 对 (X, A) 平稳同伦扩张性质成立。

**(ii)** (X, A) 与 $(\mathrm{Cyl}(j), \alpha_{j}(\mathrm{A} \times \{0\}))$ 同伦等价；

**(iii)** 存在连续映射 $\varphi\colon X\to\mathbf{I}$，使得 $\varphi(a)=0$ 对所有 $a\in A$ 成立；并且存在同伦 $\sigma\colon X\times\mathbf{I}\to X$，使得 $\sigma(x,0)=x$ 对 $x\in X$ 成立，$\sigma(a,t)=a$ 对 $(a,t)\in A\times\mathbf{I}$ 成立，并且 $\sigma(x,1)\in A$（若 $\varphi(x)<1$）。

**(iv)** 存在连续映射 $\varphi\colon\mathrm{X}\to\mathbf{I}$、X 的子空间 V 以及同伦 $\sigma\colon\mathrm{V}\times\mathbf{I}\to\mathrm{X}$，使得 $\varphi(x)=1$（若 $x\notin\mathrm{V}$），$\varphi(a)=0$（对 $a\in\mathrm{A}$），$\sigma(x,0)=x$（对 $x\in\mathrm{V}$），$\sigma(a,t)=a$（对 $(a,t)\in\mathrm{A}\times\mathbf{I}$），并且 $\sigma(x,1)\in\mathrm{A}$（若 $\varphi(x)<1$）。

**b)** 假设对 (X, A) 平稳同伦延拓性质成立，并且存在连续函数 $u \colon X \to I$，使得 $u^{-1}(0) = A$。证明对 (X, A) 同伦扩张性质成立。

## 解答

记 $M=\operatorname{Cyl}(j)$，用柱高 $r=0$ 表示顶端 $A_0$、$r=1$ 表示柱底，$p:M\to X$ 为典范收缩。

**a)** (i) 蕴含 (ii)：把 $A$ 上从柱底沿柱线到顶的同伦在起始时停一段，即 $\alpha(a,\rho(t))$，其中 $\rho$ 从 $1$ 到 $0$ 且起始恒 $1$。从柱底包含 $\beta:X\to M$ 开始扩张，记为 $H$，末项 $s$ 满足 $s(A)=A_0$。$pH$ 连接 $\mathrm{id}_X$、$ps$ 且固定 $A$。在 $M$ 的柱底部分用 $H$，在柱体用 $\alpha(a,r\rho(t))$，粘合为从 $\mathrm{id}_M$ 到 $sp$ 且固定 $A_0$ 的同伦。因此得到 (ii)。

(ii) 蕴含 (iii)：$M$ 的柱高连续，靠近高 $0$ 的柱段可沿柱线缩到 $A_0$，并用柱高截断使变形全局定义且固定 $A_0$。若 $s:X\to M,g:M\to X$ 是 (ii) 给出的对的同伦逆，用连续函数 $\min(1,3\, \operatorname{height}(sx))$ 作控制。先在 $X$ 上相对 $A$ 从恒等移到 $gs$，再经 $g$ 施行上述柱段变形，就得到 (iii)。

(iii) 显然蕴含 (iv)。反向，对 (iv) 的同伦将时间乘以 $\varphi$ 的连续截断，在 $\varphi\le1/3$ 为 $1$、在 $\varphi\ge2/3$ 为 $0$，在所给定义域外用恒等。因为 $\{\varphi<1\}\subset V$，所得为全局连续同伦。用 $\min(1,3\varphi)$ 作新控制，得 (iii)。

最后由 (iii) 推 (i)，可显式构造到柱的映射 $s:X\to M$。在 $\varphi\le1/3$ 用 $\alpha(\sigma(x,1),3\varphi(x))$，在 $\varphi\ge1/3$ 用 $\beta(\sigma(x,\eta(\varphi(x))))$，其中 $\eta(1/3)=1$、$\eta=0$ 于 $[2/3,1]$，中间连续。两式在边界吻合，$s|_A$ 为顶端包含，$ps\simeq\mathrm{id}_X$ 相对 $A$（在原变形中用连续的限定时间）。柱顶 $A_0$ 是带柱段的闭余纤维化，故有通常的同伦扩张性质。由习题 22(a) 的平稳时间传递论证，只用 $ps\simeq\mathrm{id}_X$ 相对 $A$ 即可把柱顶的平稳扩张传回 $X$，得 (i)。

**b)** 由 (iii) 取控制函数 $\varphi$ 与变形。用 $\max(\varphi,u)$ 替代，零集恰为 $A$，而小于 $1$ 的点仍有原变形进入 $A$。这是闭对子同伦扩张的判据，故得到通常性质。

---
