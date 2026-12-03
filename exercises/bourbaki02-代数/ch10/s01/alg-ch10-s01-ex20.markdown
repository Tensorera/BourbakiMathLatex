## 题面

设 A 是一个主理想环， $a$ 为 A 的一个非零元素，B = A/Aa。证明 B-模 B $_{s}$ 是内射的。

## 解答

按本题的主理想整环约定，$A$ 是 PID。用 Baer 判据。$B$ 的每个理想由 $\bar d$ 生成，其中 $d\mid a$。写 $a=de$，则 $\operatorname{Ann}_B(\bar d)=B\bar e$。任一 $f:B\bar d\to B$ 的值 $f(\bar d)$ 被 $\bar e$ 消去，故由整环消去知 $f(\bar d)\in B\bar d$。取 $c$ 使 $f(\bar d)=c\bar d$，则 $f$ 延拓为全 $B$ 上乘 $c$，故 $B$ 内射。若把“主理想环”扩大为允许零因子的任意主理想交换环，字面需限制：例如 $A=\mathbf Z\times\mathbf Z$，$a=(2,0)$ 时，$B$ 的 $\mathbf Z$ 因子不自内射。

---
