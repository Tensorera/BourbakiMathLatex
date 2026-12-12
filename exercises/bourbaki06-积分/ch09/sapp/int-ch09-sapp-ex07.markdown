## 题面

设 E 是一个实 Hilbert 空间。证明 E 上的 Sazonov 拓扑由半范数 $Q^{1/2}$ 组成的集合定义，其中 Q 取遍 E 上核正二次型所成的集合。（利用 Exer. 6。）

## 解答

令 $H_0(x)=\|x\|^2$。若 $Q$ 是核正二次型，则 $\operatorname{Tr}(Q/H_0)<\infty$。特别 $Q(x)\le\operatorname{Tr}(Q/H_0)\|x\|^2$，故 $Q^{1/2}$ 连续，并可在 Sazonov 定义中取 $H=H_0$，所以它是该拓扑的定义半范数。反之，任一 Sazonov 定义半范数形如 $Q^{1/2}$，有连续正二次型 $H$ 使 $\operatorname{Tr}(Q/H)<\infty$。$H$ 连续且二次齐次，故 $H\le aH_0$ 对某 $a>0$ 成立。习题 6 给出 $\operatorname{Tr}(Q/H_0)\le a\operatorname{Tr}(Q/H)<\infty$，故 $Q$ 核。两个定义半范数的集合相同。

---
