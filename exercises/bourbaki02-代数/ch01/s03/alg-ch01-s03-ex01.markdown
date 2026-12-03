## 题面

设 $\alpha \mapsto f_{\alpha}$ 是 $\Omega$ 在 E 上的一个作用。设 F 为 $\Omega$ 在 $\mathbf{E}^{\mathbb{E}}$ 中的像，G 为 $\mathbf{E}^{\mathbb{E}}$ 在律 $(f,g) \mapsto f \circ g$ 下由 F 与 E 的恒等映射生成的稳定子集。

(a) 证明 E 的每个在 $\Omega$ 的作用下稳定的子集，在 $E^{E}$ 在 E 上的典范作用限制到 G 上之下也是稳定的（第 1 号，例 3）。

(b) 设 X 是 E 的一个子集；证明由 X 生成的 E 的稳定子集是诸 $f(x)$ （f 遍历 G，x 遍历 X）所成的集合。

## 解答

**(a)** 设 $A\subseteq E$ 在 $\Omega$ 的作用下稳定。所有满足 $h(A)\subseteq A$ 的自映射 $h\colon E\to E$ 构成一个在复合下稳定的子集。它包含恒等映射，也包含每个 $f_\alpha$。由 $G$ 的定义，其中的每个映射都保持 $A$，故所述限制作用也保持 $A$。

**(b)** 令 $Y=\{g(x):g\in G,\ x\in X\}$。恒等映射属于 $G$，故 $X\subseteq Y$。对 $\alpha\in\Omega$，有 $f_\alpha(g(x))=(f_\alpha\circ g)(x)\in Y$，所以 $Y$ 在 $\Omega$ 的作用下稳定。反之，任一含 $X$ 的稳定子集 $A$ 都由 (a) 满足 $g(X)\subseteq A$ 对每个 $g\in G$ 成立，因而含 $Y$。这正是所求的最小稳定子集。

---
