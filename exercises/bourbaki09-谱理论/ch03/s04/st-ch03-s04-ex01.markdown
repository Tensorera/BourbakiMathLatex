## 题面

设 E 和 F 是巴拿赫空间，u 是一个连续线性映射 $E \rightarrow F$ 。我们有 $((u)) > 0$，当且仅当 u 的像在 F 中是闭的。

## 解答

置 $N=\ker u$，定义 $\gamma(u)=((u))$。若 $\gamma(u)>0$，则 $u$ 诱导的单射 $\widetilde u:E/N\to F$ 有正下界。因为 $E/N$ 完备，其像完备，故在 $F$ 中闭。反之若像闭，$\widetilde u:E/N\to\operatorname{im}u$ 是 Banach 空间间的连续双射，逆由有界逆定理连续，因此有正下界。若 $u=0$，像为零且书中约定 $\gamma(0)=+\infty$，仍符合等价。

---
