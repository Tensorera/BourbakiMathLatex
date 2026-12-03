## 题面

设 C 与 C' 为两个 A-模复形；假设复形 C 与 B(C)（相应地，C' 与 Z(C')）是投射的（相应地，内射的）。证明从 H(C) 到 H(C') 的每个复形的态射都由从 C 到 C' 的某个态射诱导。

## 解答

记循环及边界分别为 $Z_n,B_n$，目标复形用撇号。设指定的同调同态为 $h_n$。

在投射情形，$C_n=Z_n\oplus T_n$，其中 $d:T_n\simeq B_{n-1}$，因为 $B_{n-1}$ 投射。故 $Z_n,T_n$ 亦投射。把 $Z_n\twoheadrightarrow H_n\xrightarrow{h_n}H'_n$ 提升为 $a_n:Z_n\to Z'_n$，则 $a_n(B_n)\subset B'_n$。将 $a_{n-1}d:T_n\to B'_{n-1}$ 沿 $d':C'_n\twoheadrightarrow B'_{n-1}$ 提升，和 $a_n$ 合并即得链映射。

在内射情形，$Z'_n$ 在 $C'_n$ 中有补模，因而 $B'_{n-1}\simeq C'_n/Z'_n$ 是内射模。再裂开 $B'_n\subset Z'_n$，得到内射模 $H'_n$ 及其提升 $H'_n\hookrightarrow Z'_n$。把 $Z_n\to H'_n$ 延拓成 $C_n\to H'_n$ 后接此提升。其像是循环，它杀掉 $B_n$，所以给出诱导 $h_n$ 的链映射。

---
