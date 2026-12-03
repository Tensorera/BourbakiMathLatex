## 题面

¶ 设 A 是一个整环，K 是其分式域；对于每个 A-模 M，令 τ(M) 表示其挠模（II，§ 7，第 10 号）。

(a) 证明：代数 $\mathsf{T}(\mathbf{M})$ 没有零因子，当且仅当 A-模 $\mathsf{T}(\mathbf{M})$ 是无挠的（注意 $\mathsf{T}(\mathbf{M})_{(\mathbb{K})}$ 同构于 $\mathsf{T}(\mathbf{M}_{(\mathbb{K})})$ ，并利用习题 5）。

(b) 设 $u: \mathbf{M} \to \mathbf{M}'$ 是一个单射 A-模同态。证明 $\operatorname{Ker}(\mathsf{T}(u)) \subset \tau(\mathsf{T}(\mathbf{M}))$ ；若 $\mathbf{M}'$ 是无挠的，则 $\operatorname{Ker}(\mathsf{T}(u)) = \tau(\mathsf{T}(\mathbf{M}))$ （参见 II，§ 7，第 10 号，命题 27）。

(c) 给出一个无挠 A-模 M 的例子，使得 $\tau(\mathsf{T}(\mathbf{M}))$ 非零（II，§ 7，习题 31）。

## 解答

**(a)** 扩标与张量积相容，故 $\mathsf T_A(M)\otimes_A K\simeq\mathsf T_K(M\otimes_A K)$，后者无零因子。若原模无挠，则它单射进入这一代数，因而无零因子。反向若有非零挠元 $z$，就有 $az=0$ 其中 $a\in A$ 非零。$A$ 是张量代数的零次部分，故这给出非零零因子。

**(b)** 局部化保留 $u$ 的单射，且域上张量幂保留单射。所以 $\ker\mathsf T(u)$ 在局部化后为零，即包含于挠模。若目标 $\mathsf T(M')$ 无挠，则源的每个挠元都会映为零，故等号成立，特别在 $M'$ 平坦时成立。仅假设 $M'$ 自身无挠不够，下面的例子取 $u=\mathrm{id}_M$ 就给出反例。

**(c)** 取 $A=k[X,Y]$，$M=(X,Y)$ 为无挠理想。$X\otimes Y-Y\otimes X$ 在 $M^{\otimes 2}$ 中非零，因为将两因子映入 $M/(X,Y)M$ 后，$X,Y$ 的像构成 $k$-基，两个混合张量独立。另一方面，乘上 $X$ 得 $X\otimes XY-X\otimes YX=0$，故它是所求的非零挠元。

---
