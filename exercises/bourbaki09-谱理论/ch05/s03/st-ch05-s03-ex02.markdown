## 题面

设 G 为局部紧群。对 G 上的每个正定函数 $\varphi$ ，我们用 $(\pi_{\varphi}, x_{\varphi})$ 表示 $\varphi$ 的一个循环希尔伯特表示。

**a)** 设 $\varphi_1, \varphi_2$ 与 $\varphi_3$ 为 G 上的正定函数。若 $\varphi_3 = \varphi_1 + \varphi_2$ ，则存在从 $\pi_{\varphi_1}$ 到 $\pi_{\varphi_3}$ 的单射 G-态射。

**b)** 若 $\varphi$ 是非零的常值正定函数，则 $\pi_{\varphi}$ 是一维的平凡表示。

**c)** 对 G 在希尔伯特空间 E 中的每个酉表示 $\pi$ 以及每个 $x \in \mathrm{E}$ ，存在从 $\pi_{\varphi}$ 到 $\pi$ 的单射 G-态射，其中 $\varphi(g) = \langle x \mid \pi(g)x \rangle$ 。

**d)** 设 H 为 G 的闭子群，$\varphi$ 为 G 上的正定函数。用 $\psi$ 表示 $\varphi$ 在 H 上的限制；它是 H 上的正定函数，且存在从 $\pi_{\psi}$ 到 $\operatorname{Res}_{\mathrm{H}}^{\mathrm{H}}(\pi)$ 的单射 H-态射。

## 解答

**(a)** 在循环轨道有限线性组合上定义 $T:E_{\varphi_3}\to E_{\varphi_1}$，将 $\sum a_j\pi_{\varphi_3}(g_j)x_{\varphi_3}$ 送到用 $\varphi_1$ 替换后的同一组合。由 $\varphi_3=\varphi_1+\varphi_2$，原组合的范数平方是两份相应范数平方之和，所以 $T$ 良定义且压缩。延拓后它有稠密像，且交织群作用。因此其伴随 $T^*$ 单射，并由两表示的酉性交织逆向的群作用，给出所需态射。

**(b)** 由第 1 题，非零常值正定函数的循环向量是非零不变向量，其轨道张成一维，因此循环表示为一维平凡表示。

**(c)** 两族 $\pi_\varphi(g)x_\varphi$ 与 $\pi(g)x$ 的 Gram 矩阵相同，均由 $\varphi(g^{-1}h)$ 给出。故按相同轨道组合定义的映射是等距的，扩张到完备化，把 $E_\varphi$ 等距交织到 $\pi$ 中由 $x$ 生成的闭子空间。

**(d)** 正定性在子群上保持，因为所有有限 Gram 矩阵还是原来的矩阵。对 $\operatorname{Res}^G_H\pi_\varphi$ 和同一个循环向量应用 (c)（此时只用 $H$ 的轨道），得所需单射。目标应写成该 $H$-限制表示。

---
