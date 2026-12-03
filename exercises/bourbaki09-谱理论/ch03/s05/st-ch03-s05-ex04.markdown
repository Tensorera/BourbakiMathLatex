## 题面

在下面的习题中，当 E 是巴拿赫空间时，我们用 $\mathcal{C}alk(E)$ 表示卡尔金代数 $\mathcal{L}(E)/\mathcal{L}^{c}(E)$ 。用 $\pi$ 表示从 $\mathcal{L}(E)$ 到 $\mathcal{C}alk(E)$ 上的典范投影 。

若 E 是复希尔伯特空间，我们给 $\mathcal{C}alk(\mathrm{E})$ 赋以由 $\mathcal{L}(\mathrm{E})$ 的对合经取商而诱导的对合。

设 E 是复希尔伯特空间。设 $\xi$ 是 $\mathcal{C}alk(E)$ 的一个可逆元素，我们称 $\xi$ 的指标为 E 的任一弗雷德霍姆自同态 $u$ （满足 $\pi(u) = \xi$ ）的指标。

**a)** 证明：对每个埃尔米特的 $\xi \in \mathcal{C}alk(\mathrm{E})$ ，存在埃尔米特的 $u \in \mathcal{L}(\mathrm{E})$ 使得 $\pi(u) = \xi$ 。

**b)** 证明：对每个酉的且指标为零的 $\xi \in \mathcal{C}alk(\mathrm{E})$ ，存在酉的 $u \in \mathcal{L}(\mathrm{E})$ 使得 $\pi(u) = \xi$ 。（设 $v$ 可逆且满足 $\pi(v) = \xi$ ；考察 $v = j|v|$ 这一 $v$ 的极分解，验证 $|v| - 1_{\mathrm{E}}$ 是紧的，再推出 $v - j$ 是紧的。）

**c)** 证明：对每个酉的 $\xi \in \mathcal{C}alk(\mathrm{E})$ （满足 $\xi^2 = 1$ ），存在酉的 $u \in \mathcal{L}(\mathrm{E})$ 使得 $u^2 = 1$ 且 $\pi(u) = \xi$ 。

$d)$ 对每个元素 $p \in \mathcal{C}alk(\mathrm{E})$ ，只要 $p^2 = p$ ，就存在投影 $\mathrm{P} \in \mathcal{L}(\mathrm{E})$ 使得 $\pi(\mathrm{P}) = p$ 。

## 解答

**(a)** 任取提升 $A$，则 $(A+A^*)/2$ 是自伴提升，因为 $\xi=\xi^*$。

**(b)** 先取任一 Fredholm 提升。指标零使其核与余空间等维，可加一个从核到余空间的有限秩同构，得到可逆提升 $v$。写 $v=j|v|$。因 $\pi(v^*v)=1$，有 $|v|^2-I$ 紧，且 $(|v|+I)^{-1}$ 有界，所以 $|v|-I=(|v|^2-I)(|v|+I)^{-1}$ 紧。故 $v-j$ 紧，酉算子 $j$ 即所求。

**(c)** $\xi^2=1$ 且 $\xi$ 酉，故 $\xi$ 自伴。取自伴提升 $A$，则 $A^2-I$ 紧。用 Borel 谱演算令 $u=s(A)$，其中 $s(t)=1$ 对 $t\ge0$，$s(t)=-1$ 对 $t<0$。于是 $u$ 自伴且平方为一。函数 $s(t)-t=(t^2-1)g(t)$，其中 $g(t)=-1/(1+t)$ 对 $t\ge0$，$g(t)=-1/(t-1)$ 对 $t<0$，是有界函数。故 $u-A=(A^2-I)g(A)$ 紧。

**(d)** 若 $p=p^*$，把 (c) 用于 $2p-1$，再取 $P=(I+u)/2$ 即得正交投影提升。一般幂等元可不自伴，此时“投影”应允许斜投影。令
$$
a=p^*p+(1-p)^*(1-p),\qquad s=a^{1/2}.
$$
有 $a\ge\tfrac12 I$，且展开得 $ap=p^*a$，故 $q=sps^{-1}$ 是自伴幂等元。先取 $q$ 的正交投影提升 $Q$。再由 (a) 取 $\log s$ 的自伴提升 $H$，则 $S=e^H$ 是 $s$ 的可逆提升。于是 $P=S^{-1}QS$ 满足 $P^2=P$ 并提升 $p$。若要求 $P$ 必须正交，这对非自伴 $p$ 不可能，因为商映射保持伴随。

---
