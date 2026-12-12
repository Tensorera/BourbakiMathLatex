## 题面

采用 II, 第 72 页, 习题 1 的记号，再假设空间 $\mathbf{E}$ 是局部凸的。

**a)** 存在一个正连续线性型 $g$（$\mathbf{E}$ 中的），它延拓 $f$，其充要条件是：$f$ 在 $M \cap (\mathbf{W} + \mathbf{P})$ 中下有界，对至少一个邻域 $\mathbf{W}$（$\mathbf{E}$ 中 0 的）而言。

**b)** 给定一点 $x \in \mathbf{E}$，存在一个正连续线性型 $g$（$\mathbf{E}$ 中的），使 $g(x) = 1$，其充要条件是 $-x \notin \overline{\mathbf{P}}$。

## 解答

**a)** 若有正连续延拓 $g$，取 $g$ 在其上绝对值有界的零邻域 $W$，则对 $x=w+u\in M\cap(W+P)$ 有 $f(x)=g(w)+g(u)\ge g(w)$，故下有界。反之，由局部凸性取连续半范数 $p$ 使 $\{p<1\}\subset W$，并取 $C>0$ 使 $f>-C$ 于 $M\cap(W+P)$。将 $f/C$ 和 $p$ 代入第二章 §3 第 1 题，得到被 $p$ 控制的正延拓，再乘以 $C$ 即得连续的 $g$。

**b)** 若存在所述 $g$，它在 $\overline P$ 上仍非负，而 $g(-x)=-1$，故 $-x\notin\overline P$。反之，对点 $-x$ 和闭凸集 $\overline P$ 作局部凸分离（若空间非 Hausdorff，先商去零的闭包），有连续实线性型 $g$ 使 $g(-x)<\inf_{\overline P}g$。由于 $\overline P$ 是含零的锥，这一下确界有限意味着 $g$ 在锥上非负，且下确界为零。于是 $g(x)>0$，归一化即可。

---
