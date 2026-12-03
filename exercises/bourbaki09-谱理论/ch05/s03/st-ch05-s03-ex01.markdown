## 题面

设 G 为局部紧群。设 $\pi$ 为 G 在复希尔伯特空间 E 中的酉表示，且 $x \in \mathrm{E}$ 。我们有 $\pi(g)x = x$ （对所有 $g \in \mathrm{G}$ ），当且仅当正定函数 $g \mapsto \langle x | \pi(g)x \rangle$ 为常数。

## 解答

若 $x$ 不变，系数显然恒为 $\|x\|^2$。反之常数由 $g=1$ 必等于 $\|x\|^2$，而酉性给
$$
\|\pi(g)x-x\|^2=2\|x\|^2-2\operatorname{Re}\langle x,\pi(g)x\rangle=0.
$$
故 $\pi(g)x=x$ 对所有 $g$ 成立。

---
