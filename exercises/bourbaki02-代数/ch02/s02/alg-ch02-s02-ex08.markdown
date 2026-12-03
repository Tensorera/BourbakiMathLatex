## 题面

(a) 设 E 是自由 A-模，F、G 是两个 A-模，且 $u: \mathbf{E} \to \mathbf{G}$ , $v: \mathbf{F} \to \mathbf{G}$ 为两个线性映射。证明若 $u(\mathbf{E}) \subset v(\mathbf{F})$ ，则存在一个线性映射 $w: \mathbf{E} \to \mathbf{F}$ ，使得 $u = v \circ w$ 。

(b) 给出两个非零自同态 $u, v$ （ $\mathbf{Z}$ -模 $\mathbf{E}$ 的，该模定义于习题 6(c)）的例子，使得不存在自同态 $w$ （ $\mathbf{E}$ 的）满足 $u = v \circ w$ （尽管 $u(\mathbf{E}) = v(\mathbf{E}) = \mathbf{E}$ ）。

(c) 给出两个自同态 $u, v$ （ $\mathbf{Z}$ -模 $\mathbf{Z}$ 的）的例子，使得 $u^{-1}(0) = v^{-1}(0) = \{0\}$ ，但不存在自同态 $w$ （ $\mathbf{Z}$ 的）满足 $u = w \circ v$ （参见 §7，习题 14）。

## 解答

**(a)** 对 $E$ 的每个基元素 $e_i$，选 $y_i\in F$ 使 $v(y_i)=u(e_i)$。将 $e_i\mapsto y_i$ 线性延拓为 $w$，则 $vw=u$。

**(b)** 在 $U_p$ 上取 $u=\mathrm{id}$、$v=p\,\mathrm{id}$，两者均满射。若 $vw=\mathrm{id}$，则 $w$ 单射且非零。由习题 6(c)，$w$ 还满射，因此 $v=w^{-1}$ 可逆，与 $v$ 有非零核矛盾。

**(c)** 在 $\mathbb Z$ 上取 $u=\mathrm{id}$、$v=2\,\mathrm{id}$。它们均单射，但每个 $w$ 是乘以某个整数 $k$，而 $2k=1$ 无整数解。

---
