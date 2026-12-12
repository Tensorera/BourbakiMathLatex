## 题面

**第 12 题**

设 Y 是一个完全正则空间，$\mathbf{A} = \mathcal{C}^{\infty}(\mathbf{Y}; \mathbf{R})$ ，$\mathbf{B} = \mathcal{C}(\mathbf{Y}; \mathbf{R})$ 。证明 Y 的 Stone-Čech 紧化 $\beta Y$ 典范地等同于 $\operatorname{Spec}(A)$ 的一个处处稠密子空间，并且典范地等同于 $\operatorname{Spec}(B)$ 的一个处处稠密子空间。

## 解答

$A$ 是有界连续函数环，通过延拓识别为 $\mathcal C(\beta Y;\mathbb R)$。将 $x\in\beta Y$ 对应到 $A$ 的求值极大理想 $\mathfrak m_x$。连续函数分离点，故此映射单射。对基本开集 $D(f)$，逆像是 $\overline f(x)\ne0$ 的集合，且这类余零集构成 $\beta Y$ 的开基，故是拓扑嵌入。其像稠密，因为这些素理想之交为零，于是其闭包为 $V(0)$。

对 $B$，用 §2 练习 15 的 Stone–Čech 极大理想描述，将 $x$ 对应到 $\mathfrak J(x)=\{f:x\in\overline{Z(f)}^{\,\beta Y}\}$，其中 $Z(f)$ 在 $Y$ 中取。$D(f)$ 的逆像是该闭包的补集，故连续。若 $U$ 是 $x$ 的开邻域，在紧 Hausdorff 空间 $\beta Y$ 取连续函数 $h$ 在 $x$ 值为 $1$ 且支撑含于 $U$。对 $h|_Y\in B$，$D(h|_Y)$ 的逆像含 $x$，而在支撑外的点属于 $\overline{Z(h|_Y)}$，故该逆像包含于 $U$。这既分离不同点又说明逆映射连续，所以也是拓扑嵌入。对于 $x\in Y$，$\mathfrak J(x)$ 就是通常的求值理想，因此这些理想之交为零，像稠密。

---
