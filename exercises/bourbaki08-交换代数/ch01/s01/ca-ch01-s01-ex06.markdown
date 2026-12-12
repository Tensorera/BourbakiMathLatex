## 题面

**第 6 题**

设给定正合序列 $0 \to A' \xrightarrow{u} A \xrightarrow{v} A''$ 与两个单同态 $A' \xrightarrow{a'} C', A'' \xrightarrow{a''} C''$ ，其中 $A, A', A'', C', C''$ 是同一个环上的模。证明：若 $C'$ 是内射模（《代数学》第二章 §2 习题 11），则存在单同态 $a: A \to C' \oplus C''$ 使图

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch1-ch7/images/part001_5ee4bea9.jpg)

是交换的（i 与 p 是典范映射）。

## 解答

$u$ 单射，故在 $u(A')$ 上定义的映射 $u(x')\mapsto a'x'$ 良定义；由 $C'$ 内射，将它延拓为 $\ell:A\to C'$。令 $a(x)=(\ell x,a''v x)$，即有 $au=ia'$ 和 $pa=a''v$。若 $a(x)=0$，由 $a''$ 单射得 $vx=0$，可写 $x=ux'$。再由 $\ell x=a'x'=0$ 及 $a'$ 单射得 $x'=0$，所以 $a$ 单射。

---
