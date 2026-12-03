## 题面

(a) 若 E 是 A-模，则 E 的每个单射自同态 u 在环 $\operatorname{End}_{\mathbf{A}}(\mathbf{E})$ 中不是左零因子。反之，若对于 E 的每个子 A-模 $F \neq \{0\}$ 存在 E 的一个自同态 $v \neq 0$ ，使得 $v(\mathbf{E}) \subset \mathbf{F}$ ，则在 $\operatorname{End}_{\mathbf{A}}(\mathbf{E})$ 中不是左零因子的元素是单射自同态。上述条件在存在线性形式 $x' \in E^*$ 和一个 $x \in E$ 使得 $\langle x, x' \rangle$ 在 A 中可逆时得到满足，特别地，当 E 是自由模时得到满足。

(b) 每个自同态 $\neq 0$ （ $\mathbf{Z}$ -模 $\mathbf{Q}$ 的）都是双射的，尽管不存在线性形式 $\neq 0$ 于 $\mathbf{Q}$ 上。

(c) 设 $U_{p}$ 为 §1 习题 12(d) 中定义的 Z-模。证明自同态 $x \mapsto px$ （ $U_{p}$ 的）不是单射，并且在 $\operatorname{End}_{\mathbf{Z}}(\mathbf{U}_{p})$ 中不是左零因子。

## 解答

**(a)** 若 $u$ 单射，$uv=0$ 蕴含 $v=0$。若 $\ker u\ne0$，则题设提供非零 $v$ 使 $v(E)\subseteq\ker u$，故 $uv=0$。若有线性形式 $x'$ 及元素 $x$ 使 $x'(x)$ 可逆，可缩放 $x$ 使 $x'(x)=1$。对任意 $y\in F\setminus\{0\}$，$v(z)=x'(z)y$ 将 $x$ 送到 $y$，满足所需条件。非零自由模可取一个基坐标，零模的结论也直接成立。

**(b)** $u:\mathbb Q\to\mathbb Q$ 由 $u(1)=r$ 决定，因为 $nu(m/n)=mr$。因此 $u$ 是乘以 $r$，在 $r\ne0$ 时可逆。到 $\mathbb Z$ 的同态为零，因为 $\mathbb Q$ 的元素可被所有正整数整除。

**(c)** 乘 $p$ 在 $U_p$ 上的核含 $1/p+\mathbb Z$。$U_p$ 的每个真子群都有限，因为每个阶为 $p^n$ 的元素生成唯一的 $p^n$ 阶子群，而含有任意大阶的元素便会包含全部这些循环群。乘 $p$ 在 $U_p$ 上满射，故其同态像也对 $p$ 可除。非零有限 $p$ 群不具有此性质，所以每个非零自同态都满射。因而 $(p\,\mathrm{id})v=0$ 迫使 $v=0$，否则 $v$ 的像是全模，不能被 $p$ 消去。

---
