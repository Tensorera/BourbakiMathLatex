## 题面

设 E 是交换域 K 上的一个结合、交换且保单位的代数；设 $\mathbf{x} = (x_i)_{i \in I}$ 是 E 中两两可交换的元素族。设 U 是 $\mathrm{K}(\mathrm{X}_i)_{i \in I}$ 的子环，由所有 $f \in \mathrm{K}(\mathrm{X}_i)_{i \in I}$ （x 可代入 f）组成。证明：若 E 中非可逆元组成的集合是一个理想，则 U 中亦然。并证明此时 U 中非可逆元组成的理想是极大的。

## 解答

令 $R=K[(X_i)_{i\in I}]$，$S=\{b\in R\setminus\{0\}:b(\mathbf x)\in E^\times\}$。按代入定义，$U=S^{-1}R$，且求值给出保单位的环同态 $\varphi:U\to E$。若 $f\in U^\times$，则 $\varphi(f)\in E^\times$。反之，若 $f=a/b$（$b\in S$）且 $\varphi(f)$ 可逆，则 $a(\mathbf x)=\varphi(f)b(\mathbf x)$ 可逆，因而 $a\in S$，且 $b/a\in U$ 是 $f$ 的逆。

因此 $U$ 的非可逆元集合是 $E$ 的非可逆元理想在 $\varphi$ 下的原像，故是理想。它不含 $1$，而任何严格包含它的理想都含有一个可逆元，因而等于 $U$。故这个理想极大。

---
