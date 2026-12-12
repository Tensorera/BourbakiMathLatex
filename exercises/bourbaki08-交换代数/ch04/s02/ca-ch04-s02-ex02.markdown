## 题面

**第 2 题**

在 §1 习题 11 (b) 的例子中，证明 $\mathfrak{a} = \mathfrak{m}^2 \cap \mathfrak{p}_1 \cap \mathfrak{p}_2$ 是 $\mathfrak{a}$ 在 $\mathbf{A}$ 中的一个既约准素分解，且 $\mathfrak{a}$ 关于 $\mathfrak{m}$ 的饱和等于 $\mathfrak{a}$ （因而不是准素的）。

## 解答

已有 $\mathfrak p_1\cap\mathfrak p_2=(X,YZ)$，再与 $\mathfrak m^2$ 交得到 $(X^2,XY,XZ,YZ)=\mathfrak a$。两素理想准素，$\mathfrak m^2$ 的根极大，亦准素。去掉 $\mathfrak m^2$ 时交中新增 $X$，去掉 $\mathfrak p_1$ 时新增 $Z^2$，去掉 $\mathfrak p_2$ 时新增 $Y^2$，所以分解既约。关于素理想 $\mathfrak m$ 的饱和是按 $A\setminus\mathfrak m$ 局部化再收缩。三个对应素理想皆包含于 $\mathfrak m$，故该集合的元素在三个准素商上都乘法单射，于是各因子及其交都已饱和。该饱和仍有三个不同的伴随素理想，故不准素。

---
