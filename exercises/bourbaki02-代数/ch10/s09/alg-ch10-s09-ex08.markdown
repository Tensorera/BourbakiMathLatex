## 题面

设 A 是一个环，M 是一个 A-模， $\boldsymbol{x}' = (x_1, \ldots, x_p)$ 和 $\boldsymbol{x}'' = (x_{p+1}, \ldots, x_n)$ 是 A 的元素的两个序列；我们用 $\boldsymbol{x}$ 表示序列 $(x_1, \ldots, x_n)$ ，用 $\boldsymbol{M}'$ 表示 A-模 $\mathrm{M}/(\boldsymbol{x}')$ M。

a) 若 $x'$ 对 M 是完全切割的，且 $x''$ 对 M' 是完全切割的，证明 x 对 M 是完全切割的。

b) 若序列 $x$ 和 $x'$ 对 M 是完全切割的，证明序列 $x''$ 对 M' 是完全切割的。

c) 给出一个 A-正则序列 $(x, y)$ 的例子，它包含在 A 的根中，使得 x 对 A/yA 是完全切割的，但 y 对 A 不是完全切割的。

## 解答

**(a, b)** 由习题 7(b)，$x'$ 对 $M$ 完全切割时，第二页只有 $j=0$ 一行，且 $H_0(x',M)=M'$。故谱序列退化，得到各次同构 $H_i(x,M)\simeq H_i(x'',M')$，所问两个蕴含随即成立。

**(c)** 取域 $k$，令 $R=k[X,Y]_{(X,Y)}$，$N=k(X)$，借 $R\to R/(Y)=k[X]_{(X)}\to N$ 使之成为 $R$-模。取平方零扩张 $A=R\ltimes N$，其乘法为 $(r,a)(s,b)=(rs,rb+sa)$。它是局部环，极大理想为 $(X,Y)R\ltimes N$。写 $x=(X,0)$、$y=(Y,0)$。乘 $x$ 在 $R$ 上单射、在 $N$ 上可逆，因而在 $A$ 上单射，且 $A/xA\simeq R/XR$；乘 $y$ 在后者上单射，所以 $(x,y)$ 正则。另一方面 $A/yA\simeq (R/YR)\ltimes N$，乘 $x$ 仍单射，故 $x$ 对此商完全切割。但 $y$ 消去非零理想 $0\ltimes N$，故 $y$ 对 $A$ 并非完全切割。

---
