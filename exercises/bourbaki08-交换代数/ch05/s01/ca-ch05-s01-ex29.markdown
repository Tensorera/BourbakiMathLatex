## 题面

**第 29 题**

设 k 为特征 $\neq2$ 的域，A 为一个未定元的多项式环 k[T]，a、b 为 k 中两个元素，满足 $a\neq0$、$b\neq0$ 且 $a\neq b$。设 $\mathbf{K}=k(\mathbf{T})$ 为 A 的分式域，L、M 为 K 的扩张，分别由 $\mathbf{X}^{2}-\mathbf{T}(\mathbf{T}-a)$ 的一个根和 $\mathbf{X}^{2}-\mathbf{T}(\mathbf{T}-b)$ 的一个根添加到 K 而得。设 B、C 分别为 A 在 L 与 M 中的整闭包，它们是有限生成自由 A-模。证明 $L\otimes_{K}M$ 是一个域，是 K 的可分有限扩张，但 $B\otimes_{A}C$（它与 $L\otimes_{K}M$ 的一个子环典范地等同）不是 A 在 $L\otimes_{K}M$ 中的整闭包。

## 解答

写 $u^2=T(T-a)$、$v^2=T(T-b)$。这两个平方类及其乘积均非平凡，因为在 $T-a$ 或 $T-b$ 的赋值为奇数。因此两个二次扩张不同且线性无交，$L\otimes_K M$ 等于双二次域 $K(u,v)$，并且可分。两个根式中的多项式各自平方自由，故由习题 23 (a)，$B=A\oplus Au$、$C=A\oplus Av$。于是 $B\otimes_A C$ 的 $A$ 基为 $1,u,v,uv$，在 $L\otimes_K M$ 中仍为 $K$ 基，故自然嵌入。

在合成域中 $(uv/T)^2=(T-a)(T-b)\in A$，所以 $uv/T$ 在 $A$ 上整；但它在上述基中的 $uv$ 系数是 $1/T\notin A$。故 $uv/T\notin B\otimes_A C$，该环不是整闭包。

---
