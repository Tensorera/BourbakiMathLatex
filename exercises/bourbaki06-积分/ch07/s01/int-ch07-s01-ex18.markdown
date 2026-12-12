## 题面

设 X 为局部紧空间，G 为紧群，连续地作用于 X；E 为 X 中一个点的轨道，$\mathcal {F}$ 为 X 上连续数值函数所成的向量空间，使得对每个函数 $f \in \mathcal {F}$ 和每个 $s \in G$，都有 $\gamma (s) f \in \mathcal {F}$；再假设 $\mathcal {F}$ 包含 X 上的常值函数。令 $x _ {0} \in \mathrm{X}$ 为 G 下不变的点，并满足 $| f (x _ {0}) | \leqslant \sup _ {y \in E} | f (y) |$ 对每个函数 $f \in \mathcal {F}$ 成立。证明

从而有 $f(x_0) = \int_{\mathbf{G}} f(s \cdot z) ds$，对每个 $z \in \mathbf{E}$ 和每个 $f \in \mathcal{F}$ 成立。（证明存在一个正测度 $\nu$，定义在 $\mathbf{E}$ 上，总质量为 1，使得 $f(x_0) = \int_{\mathbf{E}} f(z) d\nu(z)$，对每个 $f \in \mathcal{F}$ 成立，然后应用 Lebesgue-Fubini 定理。）*当 $X = R^n$、$G$ 为正交群且 $x_0 = 0$ 时；应用 §2 的公式 (7)。*

## 解答

轨道 $E$ 是紧集。限制空间 $\mathcal F|_E$ 上可良定义 $L(f|_E)=f(x_0)$，因为题设使限制为零的函数在 $x_0$ 为零。它关于一致范数的范数至多 $1$，且 $L(1)=1$。用 Hahn–Banach 保持范数地延拓到 $C(E)$，所得泛函仍正：对实函数 $0\le u\le1$，由 $\|1-u\|_\infty\le1$ 得 $L(u)=1-L(1-u)\ge0$；若用复空间，可先用 $\|1+itv\|_\infty\le(1+t^2\|v\|_\infty^2)^{1/2}$ 对实 $v$ 及 $t\to0^\pm$ 证明 $L(v)$ 为实，再用同一论证。因此由 Riesz 表示，存在 $E$ 上的概率测度 $\nu$ 给出该泛函。

归一化 $G$ 的 Haar 测度为 $ds$。因 $x_0$ 固定且函数空间在作用下稳定，对每个 $s$ 有 $\int_E f(sy)\,d\nu(y)=f(x_0)$。积分并交换次序得
\[
f(x_0)=\int_E\left(\int_G f(sy)\,ds\right)d\nu(y).
\]
内积分在轨道 $E$ 上为常数：若 $y=tz$，只须作 Haar 的右乘变量替换 $s\mapsto st$。故右边等于题给 $z$ 的内积分。

若 $G$ 是 $\mathbf R^n$ 的正交群、$x_0=0$，轨道为某个以 $0$ 为心的球面，或半径零时的单点。正交群归一 Haar 的轨道平均就是 §2 公式 (7) 的紧群轨道平均。半径 $r>0$ 时它等于该球面上归一的面积测度积分（面积测度在正交群下不变，转移不变概率在传递紧轨道上由上述平均唯一）。半径零时则为 $f(0)$。

---
