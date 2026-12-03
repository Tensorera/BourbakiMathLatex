## 题面

设 $k$ 为一个域， $\mathbf{C} = k[\mathbf{X}, \mathbf{Y}]$ ；考虑子环 $\mathbf{A} = k[\mathbf{X}^4, \mathbf{Y}^4]$ , $\mathbf{B} = k[\mathbf{X}^4, \mathbf{X}^3\mathbf{Y}, \mathbf{XY}^3, \mathbf{Y}^4]$ 与 $\tilde{\mathbf{B}} = k[\mathbf{X}^4, \mathbf{X}^3\mathbf{Y}, \mathbf{X}^2\mathbf{Y}^2, \mathbf{XY}^3, \mathbf{Y}^4]$ ，它们都是 $\mathbf{C}$ 的子环。包含关系 $\mathbf{A} \subset \mathbf{B} \subset \tilde{\mathbf{B}}$ 使我们可以在 $\mathbf{B}$ 与 $\tilde{\mathbf{B}}$ 上定义 A-模结构。证明 $\tilde{\mathbf{B}}$ 是平坦 A-模，而 A-模 $\mathbf{B}$ 不是平坦的。

## 解答

写 $u=X^4,v=Y^4$。$\widetilde B$ 含全部总次数为 $4$ 的倍数的单项式（每个这样的指数可拆成总次数 $4$ 的指数），按各变量指数模 $4$ 分组得到自由 $A$-基 $1,X^3Y,X^2Y^2,XY^3$。在 $B$ 中，前三种余数类型中的 $(0,0),(3,1),(1,3)$ 仍给相应自由分量，而 $(2,2)$ 分量为 $(u,v)X^2Y^2$：$X^2Y^2$ 本身不在 $B$，两个最小的所需补项 $X^6Y^2,X^2Y^6$ 则分别是 $(X^3Y)^2,(XY^3)^2$。所以 $B$ 有直因子同构于 $I=(u,v)$。但 $u\otimes v-v\otimes u$ 在 $I\otimes_A I$ 中非零（看 $(I/I^2)\otimes_k(I/I^2)$），而映到 $A\otimes_A I$ 为零，故 $I$、进而 $B$ 不平坦。

---
