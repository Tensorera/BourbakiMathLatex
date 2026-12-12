## 题面

设 D 是 C 的下述子集：由 $-\pi < \mathcal{R}(z) \leqslant \pi$ ，$\mathcal{I}(z) > 0$ 所定义的集与线段 $\mathcal{I}(z) = 0$ ，$0 \leqslant \mathcal{R}(z) \leqslant \pi$ 的并。试证：函数 $\cos z$ 在 D 上的限制是 D 到 C 上的一个双射；$\cos z$ 在 D 的内部的限制是这个开集到 C 中半直线 $y = 0$ ，$x \leqslant 1$ 的余集上的一个同胚。

## 解答

令 $w=e^{iz}$，则 $\cos z=(w+w^{-1})/2$。当 $\operatorname{Im}z>0$、$-\pi<\operatorname{Re}z\le\pi$ 时，$z\mapsto w$ 双射到 $0<|w|<1$，因为模长唯一确定虚部，主辐角区间 $(-\pi,\pi]$ 唯一确定实部。题中的实线段则对应上半单位圆，包括端点。

给定 $u\in\mathbb C$，候选 $w$ 是 $w^2-2uw+1=0$ 的根，二根互为倒数。如果有根在单位圆上，则 $u=(w+\bar w)/2\in[-1,1]$。此时恰一个根在上半圆（计端点为单个根）。否则二根模长分居 $1$ 的两侧，恰一个根满足 $0<|w|<1$。故 $\cos$ 在 $D$ 上双射到 $\mathbb C$。

去掉边界时，删去实线段及 $z=\pi+iy$（$y>0$）。二者的像合在一起正为 $(-\infty,1]$，后一条边的像是 $-\cosh y$。在剩余开集上 $\sin z\ne0$，故复逆函数定理给出各点附近的连续逆，并由双射拼成全局连续逆。因此所给限制是同胚。

---
