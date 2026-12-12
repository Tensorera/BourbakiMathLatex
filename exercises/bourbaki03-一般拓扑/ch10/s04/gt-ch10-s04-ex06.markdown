## 题面

¶ 设 X 是完全正则空间，用 $\mathcal{C}^{\infty}(\mathbf{X};\mathbf{R})$ 表示 $\mathcal{B}(\mathbf{X};\mathbf{R})$ 中由 X 上全体有界连续实值函数组成的赋范子代数。为使 $\mathcal{C}^{\infty}(\mathbf{X};\mathbf{R})$ 的每个分离 X 的点且包含常值函数的子代数都在 $\mathcal{C}^{\infty}(\mathbf{X};\mathbf{R})$ 中稠密，必须且只需 X 是紧的。[设 $\beta\mathbf{X}$ 是 X 的斯通–切赫紧化（第 IX 章，§ 1，习题 7）。证明：若 $\beta\mathbf{X}-\mathbf{X}$ 非空，则存在 $\mathcal{C}^{\infty}(\mathbf{X};\mathbf{R})$ 的分离 X 的点且包含常值函数的非稠密子代数，为此注意 $\mathcal{C}^{\infty}(\mathbf{X};\mathbf{R})$ 可等同于 $\mathcal{C}(\beta\mathbf{X};\mathbf{R}).]$

## 解答

紧情形由实 Stone–Weierstrass 定理。反之若 \(X\) 非紧，取 \(p\in\beta X\setminus X\) 及 \(x_0\in X\)。用 Stone–Čech 延拓把 \(C_b(X;\mathbf R)\) 等距识别成 \(C(\beta X;\mathbf R)\)。后者中满足 \(f(p)=f(x_0)\) 的函数构成闭真子代数，并含常数。它仍分离 \(X\) 中任何不同的 \(x,y\)：在有限点集 \(\{p,x_0,x,y\}\) 上规定 \(f(x)\ne f(y)\) 及 \(f(p)=f(x_0)\)，规定可同时满足，由紧豪斯多夫空间的正规性延拓成连续函数。故该子代数给出所需不稠密的反例。

---
