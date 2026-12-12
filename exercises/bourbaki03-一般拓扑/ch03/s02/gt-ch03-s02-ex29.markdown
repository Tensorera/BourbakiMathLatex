## 题面

\* 设 G 是拓扑群 R ，$\varphi$ 是 R 到其商群 $\mathbf{T} = \mathbf{R} / \mathbf{Z}$ 上的典范映射，$\theta$ 是一个无理数。群 G 连续地作用于 $\mathbf{E} = \mathbf{T}^2$ ，按规则 $(s, (x, y)) \to (x + \varphi(s), y + \varphi(\theta s))$ 。试证每个 $z \in \mathbf{E}$ 的稳定子群仅由 0 组成，$z$ 的轨道在 E 中稠密，且它不是相对于 G 的一个拓扑齐性空间*。

## 解答

该作用由两个连续同态和群加法给出，故连续。若 $s$ 固定一个点，必须同时有 $s\in\mathbb Z$、$\theta s\in\mathbb Z$，由 $\theta$ 无理得 $s=0$。

设 $\gamma(s)=(\varphi(s),\varphi(\theta s))$。固定任意第一坐标，取一个实代表 $t$；在 $s=t+n$（$n\in\mathbb Z$）时，第二坐标因 $\{\varphi(n\theta)\}$ 稠密而稠密。为见后者，可用抽屉原理得到任意小的非零模 $1$ 间距，再用其正整数步长逼近圆周任一点。故 $\gamma(\mathbb R)$ 稠密，各轨道为其平移也稠密。

轨道作为 $G$-集合等于 $G/\{0\}$，但其诱导拓扑不同。取趋于无穷的正整数 $n_j$ 使 $\varphi(n_j\theta)\to0$（抽屉原理给任意小的间距，且任何有限组非零整数的距离都离 $0$ 为正）。则 $\gamma(n_j)\to(0,0)$，而 $n_j$ 不趋于 $0$。故连续轨道双射的逆不连续，轨道并非题意的拓扑齐性空间。

---
