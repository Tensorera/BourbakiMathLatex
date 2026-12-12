## 题面

**第 5 题**

设给定正合序列 $A^{\prime} \xrightarrow{u} A \xrightarrow{v} A^{\prime\prime} \to 0$ 与两个满同态 $B^{\prime} \xrightarrow{a^{\prime}} A^{\prime}, B^{\prime\prime} \xrightarrow{a^{\prime\prime}} A^{\prime\prime}$ ，其中 A, A', A”, B', B” 是同一个环上的模。证明：若 $B^{\prime\prime}$ 是投射模，则存在满同态 $a: B^{\prime} \oplus B^{\prime\prime} \to A$ 使图

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch1-ch7/images/part001_093beead.jpg)

是交换的（i 与 p 是典范映射）。

## 解答

由 $v$ 满射与 $B''$ 投射，取 $\ell:B''\to A$ 使 $v\ell=a''$。定义 $a(b',b'')=u a'(b')+\ell(b'')$，即有 $ai=ua'$、$va=a''p$。给定 $x\in A$，先以 $a''$ 满射选 $b''$ 使 $a''b''=v x$。于是 $x-\ell(b'')\in\ker v=\operatorname{Im}u$，再用 $a'$ 满射得到 $x-\ell(b'')=u a'(b')$。故 $a$ 满射。

---
