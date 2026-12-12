## 题面

**第 2 题**

**(a)** 设 $\mathfrak{a}$、$\mathfrak{b}$ 为 Dedekind 整环 $\mathbf{A}$ 的两个整理想；证明存在一个整理想 $\mathfrak{c}$，它与 $\mathfrak{b}$ 互素，并使得 $\mathfrak{ac}$ 为主理想（使用第一节第 5 节命题 9）。

**(b)** 设 $\mathfrak{a}, \mathfrak{b}$ 为 $\mathbf{A}$ 的两个整理想；证明存在 $x \neq 0$ 属于 $\mathbf{A}$ 的分式域，使 $x\mathfrak{a}$ 是 $\mathbf{A}$ 的一个与 $\mathfrak{b}$ 互素的整理想（同法）。推出模 $\mathfrak{a}/\mathfrak{ab}$ 同构于 $\mathbf{A}/\mathfrak{b}$。

## 解答

以下取 $\mathfrak a,\mathfrak b$ 为非零整理想。令 $J$ 为二者素除子支集的并，有限。

**(a)** 用近似命题取 $x\in K^\times$，使 $v_{\mathfrak p}(x)=v_{\mathfrak p}(\mathfrak a)$ 对 $\mathfrak p\in J$ 成立，且其余赋值非负。令 $\mathfrak c=(x)\mathfrak a^{-1}$，这是整理想且其赋值在 $\mathfrak b$ 的支集上全为零，故与 $\mathfrak b$ 互素。同时 $\mathfrak a\mathfrak c=(x)$。

**(b)** 同样取 $x\in K^\times$，其在 $J$ 上的赋值为 $-v_{\mathfrak p}(\mathfrak a)$，在其他处非负。于是 $I=x\mathfrak a$ 是与 $\mathfrak b$ 互素的整理想。乘以 $x$ 给 $\mathfrak a/\mathfrak a\mathfrak b\simeq I/I\mathfrak b$。由 $I+\mathfrak b=A$ 及 $I\cap\mathfrak b=I\mathfrak b$，包含到 $A$ 再取模给出 $I/I\mathfrak b\simeq A/\mathfrak b$。

非零条件对一般断言必要，例如 $\mathfrak b=0$ 时与其互素的整理想只能是 $A$，所以 (a) 会要求任意 $\mathfrak a$ 主；(b) 若 $\mathfrak a=0$ 且 $\mathfrak b$ 为真理想，两边的模显然不同。

---
