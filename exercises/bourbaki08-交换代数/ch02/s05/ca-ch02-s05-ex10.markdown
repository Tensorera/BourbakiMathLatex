## 题面

**第 10 题**

设 A 是一个环，$E(A)$ 是有限生成投射 A-模的同构类组成的集合；设 G 是 $E(A)$ 的元素的形式线性组合组成的 Z-模，N 是 G 的由形如 $\xi - \xi' - \xi''$ 的元素组成的子模，其中 $\xi, \xi', \xi''$ 是三个投射 A-模 M、M′、M″ 的类，使得存在一个正合列

$$
0 \rightarrow \mathrm{M} ^ {\prime} \rightarrow \mathrm{M} \rightarrow \mathrm{M} ^ {\prime \prime} \rightarrow 0
$$

（这等价于说，依《代数》第 II 章 §2 第 2 节，M 同构于直和 $M' \oplus M''$ ）。设 $K(A)$ 是商 Z-模 G/N，并且对每个有限生成投射 A-模，设 $\kappa(M)$ （或 $\kappa_{A}(M)$ ）是它在 $K(A)$ 中的类。

**(a)** 证明在 $K(\mathbf{A})$ 上存在唯一的交换环结构，其加法就是 Z-模 $K(\mathbf{A})$ 的加法，其乘法满足：对两个有限生成投射 A-模 M、N，有 $\kappa(\mathbf{M})\kappa(\mathbf{N}) = \kappa(\mathbf{M} \otimes_{\mathbf{A}} \mathbf{N})$ ；$\kappa(\mathbf{A})$ 是 $K(\mathbf{A})$ 的单位元。

**(b)** 对每个有限生成投射 A-模 M 及每个整数 $p \geqslant 0$ ，设 $\lambda^p$ 表示元素 $\kappa(\bigwedge^p M)$ （在 $K(A)$ 中）。证明

$$
\lambda^ {p} (\mathbf {M} \oplus \mathbf {N}) = \sum_ {r + s = p} \lambda^ {r} (\mathbf {M}). \lambda^ {s} (\mathbf {N}).
$$

设 $\lambda_{\mathrm{T}}(\mathbf{M})$ 表示元素 $\sum_{p=0}^{\infty} \lambda^{p}(\mathbf{M}) \mathrm{T}^{p}$ ，它属于环 $K(\mathrm{A})[[\mathrm{T}]]$ ，即环 $K(\mathrm{A})$ 上一个未定元的形式幂级数环；证明

$$
\lambda_ {\mathbf {T}} (\mathbf {M} \oplus \mathbf {N}) = \lambda_ {\mathbf {T}} (\mathbf {M}) \lambda_ {\mathbf {T}} (\mathbf {N});
$$

由此导出一个同态，仍记作 $x \mapsto \lambda_{\mathrm{T}}(x)$ ，它映 $K(\mathrm{A})$ 到 $K(\mathrm{A})[[\mathrm{T}]]$ 中常数项等于 1 的形式幂级数组成的乘法群。设 $\lambda^{p}(x)$ 表示 $T^{p}$ 在 $\lambda_{\mathrm{T}}(x)$ 中的系数；那么

$$
\lambda^ {p} (x + y) = \sum_ {r + s = p} \lambda^ {r} (x) \lambda^ {s} (y)
$$

对所有 $x, y$ （在 $\mathbf{K}(\mathbf{A})$ 中）成立。

**(c)** 若 $\mathbf{A}$ 是一个局部环，则环 $K(\mathbf{A})$ 典范地等同于 $\mathbf{Z}$ ，且 $\lambda^p(n) = \binom{n}{p}$。由此推出：若 $\mathbf{A}$ 是 $m$ 个局部环的直复合，则 $K(\mathbf{A})$ 同构于 $\mathbf{Z}^m$ 。

**(d)** 设 $\phi: \mathbf{A} \to \mathbf{B}$ 是一个环同态。证明存在唯一的环同态 $\phi': \mathbf{K}(\mathbf{A}) \to \mathbf{K}(\mathbf{B})$ ，使得 $\phi'(\kappa_{\mathbf{A}}(\mathbf{M})) = \kappa_{\mathbf{B}}(\mathbf{M}_{(\mathbf{B})})$ 对每个有限生成投射 A-模 $\mathbf{M}$ 成立；于是 $\phi'(\lambda^p(x)) = \lambda^p(\phi'(x))$ 对所有 $x \in \mathbf{K}(\mathbf{A})$ 成立；若 $\psi: \mathbf{B} \to \mathbf{C}$ 是另一个环同态，则 $(\psi \circ \phi)' = \psi' \circ \phi'$ 。

**(e)** 设 $\phi: A \to B$ 是一个环同态，$B$ 关于它是一个有限生成投射 $A$ -模；对每个有限生成投射 $B$ -模 $N$ ，$\phi_{*}(N)$ 这时是一个有限生成投射 $A$ -模；由此推出存在一个 $Z$ -模同态 $\phi_!: K(B) \to K(A)$ ，使得

$$
\phi_! (\kappa_ {\mathrm{B}} (\mathrm{N})) = \kappa_ {\mathrm{A}} (\phi_ {*} (\mathrm{N})).
$$

证明：对所有 $x \in K(A)$ 与 $y \in K(B)$ ，有 $\phi_!(y \cdot \phi'(x)) = \phi_!(y) \cdot x$ 。若 $\psi: B \to C$ 是另一个使 $C$ 为有限生成投射 $B$ -模的环同态，则 $(\psi \circ \phi)_! = \phi_! \circ \psi_!$ 。

## 解答

**(a)** 取两个有限生成投射模的有限自由补模，将张量积嵌入有限自由张量积作直因子，故它仍有限生成投射。张量积对直和分配、交换且结合，单位为 $A$。因题中短正合列分裂，关系恰是直和关系，故张量规则下降为 $K(A)$ 上的结合交换乘法，并有单位 $\kappa(A)$。生成元的乘法已给定，故唯一。

**(b)** 自然分解 $\bigwedge^p(M\oplus N)\simeq\bigoplus_{r+s=p}\bigwedge^r M\otimes\bigwedge^s N$，取类即得首式，逐系数给出 $\lambda_T(M\oplus N)=\lambda_T(M)\lambda_T(N)$。常数项为 $\kappa(A)=1$，故这些级数可逆。对直和类的乘法性因此沿交换群的 Grothendieck 群泛性质唯一延拓到 $K(A)$ 的加法群，取系数就是题给一般公式。

**(c)** 局部环上的有限生成投射模自由，且秩唯一，故 $K(A)\simeq\mathbb Z$，张量秩相乘。$\lambda_T(\kappa(A))=1+T$，故任意整数 $n$（包括负数）对应 $(1+T)^n$，其系数为广义二项式系数。有限环积的模按坐标幂等元分解，有限投射、直和与张量逐坐标，故 $m$ 个局部环的积给 $\mathbb Z^m$。

**(d)** 基变换保持有限投射、直和、张量与单位，故诱导所述唯一环同态。它也与外幂自然交换，所以在投射模的生成类上保持 $\lambda_T$；对一般虚类用 (b) 及乘法逆元推广，取系数得 $\lambda^p$ 的等式。基变换的张量结合律给复合公式。

**(e)** $N$ 是某个 $B^r$ 的直因子；限制标量后，$B^r$ 为有限投射 $A$-模，故 $N$ 亦是，且限制保持直和。于是定义了 $\phi_!$。对实际投射模 $P,N$，有
$$
\phi_*(N\otimes_B(B\otimes_A P))\simeq \phi_*(N)\otimes_A P
$$
（送 $n\otimes(b\otimes p)$ 到 $bn\otimes p$），给出投影公式，双线性推广到一般 $x,y$。连续两次限制等于沿复合限制，故 $(\psi\circ\phi)_!=\phi_!\circ\psi_!$。

---
