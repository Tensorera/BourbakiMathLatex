## 题面

设 M 是主理想整环 A 上的模；M 的子模 N 被称为纯的，如果对所有 $\alpha \in A$ ，则对 $N \cap (\alpha M) = \alpha N$ .

a) M 的子模 N 是纯的，当且仅当对于所有 $\alpha \in A$ 和每个元素 $\dot{x} \in M/N$ （其零化子为 $A\alpha$ ），存在一个元素 $x \in \dot{x}$ ，其零化子为 $A\alpha$ 。

b) 证明 M 的挠子模是纯的。 M 的元素的族 $(x_{t})$ 是拟自由的（习题 4），当且仅当子模 $Ax_{t}$ 的和是直和并且是 M 的纯子模。证明如果 P 和 Q 是 M 的子模，使得 $P \cap Q$ 和 $P + Q$ 是纯的，则 P 和 Q 是纯的。如果 Q 是 M 的纯子模，且 $P \supset Q$ 是 M 的子模，则 P 在 M 中是纯的，当且仅当 P/Q 在 M/Q 中是纯的。

c) 证明 M 的每个作为 M 的直因子的子模 N 都是纯的。对于 M 的直因子的滤过族的并集，同样成立。反之，如果 N 是 M 的纯子模，且 M/N 是循环子模的直和，证明 N 是 M 的直因子（使用 a））。给出 M 的直因子 P 和 Q 的例子，使得 $P \cap Q$ （相应地 $P + Q$ ）不是纯子模（对于第一个例子，取 $M = (\mathbf{Z}/4\mathbf{Z}) \oplus (\mathbf{Z}/2\mathbf{Z})$ ，对于第二个例子，取 $M = Z^{2}$ ）。

d) 设 N 是 M 的纯子模，其零化子 Aα 非零。如果 f 是从 M 到 M/αM 的自然同态，证明 f 限制为从 N 到 f(N) 的同构，并且 f(N) 是 M/αM 的纯子模（使用 Bézout 恒等式）。由此推出（借助 c）和习题 4，c）） $f(N)$ 是 M/ $\alpha M$ 中的直因子，并且 N 是 M 中的直因子。特别地，如果模 M 的挠子模具有非零零化子（当它是有限生成时就是这种情况），则它是 M 中的直因子（参见 VII，第 20 页，定理 2 的推论 1）。

e) 设 $p$ 是一个素数；设 $\mathbf{N}$ 表示循环 $\mathbf{Z}$ -模 $\mathbf{Z} / (p^n)$ ( $n \geqslant 1$ ) 的直和，并令 $e_n$ 表示 $\mathbf{N}$ 中这样的元素：其所有坐标均为零，除了第 $n$ 个坐标，它等于 1 模 $p^n$ 的类。设 $\mathbf{M}$ 为 $\mathbf{Z}$ -模 $\mathbf{N} \times \mathbf{Q}$ 的由元素 $(e_n, p^{-n})$ 生成的子模。证明挠子模 $\mathbf{P}$ （ $\mathbf{M}$ 的）不是 $\mathbf{M}$ 中的直因子（注意， $\mathbf{M} / \mathbf{P}$ 的每个元素都能被 $p^n$ 整除，对所有 $n$ ，并且 $\mathbf{M}$ 中没有元素具有此性质，除了 $(0, 1)$ 的倍数）。

## 解答

a) 设 $N$ 纯，$\operatorname{Ann}(\dot x)=A\alpha$。对任意代表 $u$，写 $\alpha u=\alpha v$，其中 $v\in N$；则 $u-v$ 有要求的零化子。反过来，对于 $\alpha u\in N$，令 $\operatorname{Ann}(\bar u)=A\delta$，所以 $\alpha\in A\delta$。取同类且被 $\delta$ 消去的 $u'$，便有 $\alpha u=\alpha(u-u')\in\alpha N$。

b) 若 $\alpha u$ 为挠元且 $\alpha\ne0$，则 $u$ 也是挠元。拟自由性的等价性由定义取 $\beta=0$ 及比较各直和坐标得到。设 $p\in P\cap\alpha M$。由 $P+Q$ 的纯性写 $p=\alpha(p_0+q_0)$，则 $\alpha q_0\in P\cap Q$，可写成 $\alpha r$，其中 $r\in P\cap Q$，所以 $p=\alpha(p_0+r)\in\alpha P$；$Q$ 同理。若 $Q\subset P$ 且 $P$ 纯，由 $p=\alpha m\bmod Q$ 得 $\alpha m\in P$，可在 $P$ 中除以 $\alpha$，故 $P/Q$ 纯。反过来，若 $p\in P\cap\alpha M$，商模中可写 $p=\alpha p_0\bmod Q$；于是 $p-\alpha p_0\in Q\cap\alpha M=\alpha Q$，故 $p\in\alpha P$。

c) 对直和分解投影可以把 $\alpha m\in N$ 的除法移到 $N$；滤过并中一个元素已在某一纯子模内，同样适用。若 $M/N$ 是循环模的直和，按 a) 对每个生成元择取有同样零化子的代表，便得到商映射的一个截面。例一：在 $\mathbf Z/4\oplus\mathbf Z/2$ 取两个直因子 $\langle(1,0)\rangle$ 和 $\langle(1,1)\rangle$，交为 $\langle(2,0)\rangle$，其中 $(2,0)\in 2M$ 却不在交的两倍内。例二：在 $\mathbf Z^2$ 取直因子 $\langle(1,0)\rangle,\langle(1,2)\rangle$，其和是 $\mathbf Z\times2\mathbf Z$，其中 $(0,2)$ 属于 $2M$ 却不属于该和的两倍。

d) 有 $N\cap\alpha M=\alpha N=0$，故 $f|_N$ 单射。若 $n\in N$ 的像是 $\beta$ 倍，则 $n\in\beta M+\alpha M=\delta M$，其中 $\delta=(\alpha,\beta)$。写 $n=\delta n_0$，$n_0\in N$。由 $\delta=a\alpha+b\beta$，得 $n=b\beta n_0$，故 $f(N)$ 纯。由于 $M/\alpha M$ 被 $\alpha$ 消去，有界分解定理应用于其商，于是 c) 给出到 $f(N)$ 的投影。复合 $f$ 和 $(f|_N)^{-1}$ 即得 $M\to N$ 的收缩。挠子模纯，所以亦适用；有限生成挠子模由生成元零化子生成元的乘积消去。

e) 投影到 $\mathbf Q$ 的核恰为挠子模，像为 $\mathbf Z[1/p]$。若 $M$ 分裂，就会有一个同构于 $\mathbf Z[1/p]$ 的直因子，其中每个元素在 $M$ 内都可被任意 $p^r$ 整除。这样的元素的每个 $\mathbf N$ 坐标都必为零。而若 $\sum a_n(e_n,p^{-n})$ 的第一坐标为零，则 $p^n\mid a_n$ 对每个 $n$ 成立，第二坐标只能是整数。这与直因子投影到整个 $\mathbf Z[1/p]$ 矛盾。

---
