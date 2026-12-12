## 题面

**第 6 题**

a) 令 A 为诺特（交换）环，m 为包含于 A 的根基中的 A-理想，并令 gr(A) 为与 A 的 m-进滤过相关联的分次环。给 A 的每个理想关联 gr(A) 的一个理想，并由此推出 Kdev(A) ≤ Kdev(gr(A))（参见习题 4, c)）。因此有 dim(A) ≤ dim(gr(A))（习题 5, c)）。

**b)** 现在假设 m = xA，其中 x 属于 A 的根基。证明 gr(A) 同构于分次代数 (A/m)[T] 的一个商。证明 (A/m) [T] 的分次理想有序集 F 同构于 A/m 的递增理想序列集合；由此根据（习题 4, d)）得到 dev(F) = Kdev(A/(x)) + 1，进而 dim(A) ≤ dim(A/m) + 1。

## 解答

**a)** 对理想 $I$ 取由诱导过滤得到的分次理想
\[
\operatorname{gr}(I)=\bigoplus_{n\ge0}(I\cap\mathfrak m^n+\mathfrak m^{n+1})/\mathfrak m^{n+1}.
\]
若 $I\subset J$ 且两个像相等，对任一 $z\in J$ 逐次匹配每一阶的首项，得 $z\in I+\mathfrak m^n$ 对所有 $n$ 成立。因 $\mathfrak m$ 在 Jacobson 根中，Krull 交定理用于有限生成模 $A/I$ 给出 $\bigcap_n(I+\mathfrak m^n)=I$，故 $I=J$。所以这个映射严格递增，第 4 题给出 $\operatorname{Kdev}(A)\le\operatorname{Kdev}(\operatorname{gr}A)$。$\operatorname{gr}A$ 由 $\mathfrak m/\mathfrak m^2$ 的有限生成元生成于 $A/\mathfrak m$，故 Noether。用第 5 题可把偏差换成维数。

**b)** 当 $\mathfrak m=(x)$ 时，把 $T$ 送到 $x$ 的一次初形给出 $(A/\mathfrak m)[T]\twoheadrightarrow\operatorname{gr}A$。在 $(A/\mathfrak m)[T]$ 中，齐次理想为 $\bigoplus_{n\ge0}I_nT^n$，其中 $I_n\subset I_{n+1}$（乘 $T$）；反过来任意这样的序列都给出齐次理想。由于 $A/\mathfrak m$ Noether，序列必稳定。第 4 题 d) 因而给出 $\operatorname{dev}(F)=\operatorname{Kdev}(A/\mathfrak m)+1$。分次商的分次理想可按逆像嵌入 $F$，而 a) 中所有 $\operatorname{gr}(I)$ 都是分次理想。于是 $\dim A=\operatorname{Kdev}(A)\le\operatorname{dev}(F)=\dim(A/\mathfrak m)+1$。

---
