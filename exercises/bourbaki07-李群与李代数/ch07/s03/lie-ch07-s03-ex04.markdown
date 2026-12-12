## 题面

**第 4 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 $\mathfrak{g} = \mathfrak{sl}(2, \mathbf{R})$ ，$x = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ ，$y = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ 。证明 $\mathbf{R}x$ 与 $\mathbf{R}y$ 是 $\mathfrak{g}$ 的嘉当子代数，且它们在 $\operatorname{Aut}(\mathfrak{g})$ 下不共轭。

## 解答

$x,y$ 都是 $\mathfrak{sl}_2(\mathbb R)$ 的正则元：在复化中各有两个不同本征值，伴随本征值分别为 $0,\pm2$ 与 $0,\pm2i$。它们的广义零空间分别是自身所张实直线，所以都为 Cartan 子代数。Killing 形式满足 $B(x,x)=8,\ B(y,y)=-8$，也由上述伴随本征值平方求和可见。实自同构保持 Killing 形式，而同一直线上的非零数倍不改变此符号，故两直线不能共轭。

---
