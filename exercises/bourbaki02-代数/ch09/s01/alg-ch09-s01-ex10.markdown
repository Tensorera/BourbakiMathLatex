## 题面

¶ 设 E、E′ 分别是体 A、A′ 上两个左向量空间，维数 ≥3；设 ℱ(E) （相应地 ℱ(E′)）是 E （相应地 E′）的有限维子空间所构成的（关于包含关系的）格序集。

a) 设 $p$ 是 $\mathfrak{F}(\mathrm{E})$ 到 $\mathfrak{F}(\mathrm{E}')$ 中的一个映射，使得对每个 $\mathbf{M} \in \mathfrak{F}(\mathrm{E})$ 有 $\dim p(\mathbf{M}) = \dim \mathbf{M}$ ，且对 $(\mathbf{M}, \mathbf{N})$ （$\mathfrak{F}(\mathrm{E})$ 的元素的对）有 $p(\mathbf{M} + \mathbf{N}) = p(\mathbf{M}) + p(\mathbf{N})$ 。证明 $p$ 是单射；若 $p$ 是双射，则存在一个双射半线性映射 $u$ （从 $\mathrm{E}$ 到 $\mathrm{E}'$ 中），使得有 $u(\mathbf{M}) = p(\mathbf{M})$ （对一切 $\mathbf{M} \in \mathfrak{F}(\mathrm{E})$ ）（利用第 II 章，第 2 版，附录 III，习题 10）。

b) 给出一个例子，其中 $A' = A$ 是交换的，$E' = E$ 是有限维的，且存在一个 $\mathfrak{F}(E)$ 到其自身的映射 p，使得 $\dim p(M) = \dim M$ 、$p(M + N) = p(M) + p(N)$ 、$p(M \cap N) = p(M) \cap p(N)$ ，但不存在 E 到其自身的单射半线性映射 u，使得 $u(M) = p(M)$ （对 $M \in \mathfrak{F}(E)$ ）。（考虑存在 A 的一个有限次数且同构于 A 的扩体 $A''$ 的情形，例如 $\mathbf{A} = \mathbf{F}_{p}(\mathbf{X})$ ，其中 $p$ 是素数；这时 $\mathrm{E}'' = \mathrm{A}'' \otimes_{\mathbf{A}} \mathrm{E}$ 是 $\mathrm{A}''$ 上的向量空间，其维数与 $\mathrm{E}$ 在 $\mathrm{A}$ 上的维数相同；考虑映射 $\mathrm{M} \to \mathrm{A}'' \otimes_{\mathbf{A}} \mathrm{M}$ 。

c) 我们假设 $A' = A$ 。设 $\omega$ 是 $\mathfrak{F}(E)$ 到 $\mathfrak{F}'(E')$ （$E'$ 的有限余维数子空间所成之集）上的一个双射，使得 $\text{codim } \omega(M) = \dim M$ ，且 $\omega(M + N) = \omega(M) \cap \omega(N)$ 。证明存在一个半双线性型 $\Phi$ （在 $E \times E'$ 上，右非退化），且使得 $\omega(M) = M^0$ （对一切 $M \in \mathfrak{F}(E)$ ）。（利用第 II 章，第 4 节，第 6 小节，定理 1）。

## 解答

**a)** 若 $p(M)\subset p(N)$，则 $p(M+N)=p(N)$，由维数相等得 $M+N=N$。因此 $p$ 反映包含，特别是单射。如果双射，则它为有限维子空间格的同构，特别在射影点上为保直线的双射。由射影几何基本定理（第二章附录 III 习题 10），因维数均至少 $3$，它由某个双射半线性映射 $u:E\to E'$ 诱导。每个有限维子空间由其一维子空间张成，故 $u(M)=p(M)$。

**b)** 取 $A=\mathbb F_p(t)$，令 $A''=\mathbb F_p(s)$，通过 $t=s^p$ 将 $A$ 嵌入 $A''$。$A''$ 作为抽象域与 $A$ 同构，但 $[A'':A]=p>1$。取 $E=A^n$，$n\ge3$，将 $E''=A''\otimes_A E$ 的标量按这个域同构运回 $A$，并选取由标准基给出的 $E''\simeq E$。定义 $p(M)$ 为 $A''\otimes_A M$ 在这识别下的像。扩标保持维数及和，且因域扩张平坦而保持交。

在 $E''$ 中，第一、二坐标斜率为 $s\notin A$ 的一维子空间不来自 $A$ 上的一维子空间，故 $p$ 在射影点上不满射。如果 $u$ 满足题中的集合等式，则取 $M=E$ 可知 $u(E)=E$。若允许半线性的标量同态仅为域嵌入，满射同样迫使该嵌入满射：$u$ 在一组 $n$ 元基上的像必须张成 $E$，因而为基，再比较任意系数。于是 $u$ 在一维子空间上将给出满射，矛盾。

**c)** 有限余维子空间 $W\subset E'$ 的零化子 $\operatorname{Ann}(W)\subset E'^*$ 有限维，取零化子给出与 $E'^*$ 的有限维子空间之间的逆序双射（有限维线性代数及泛函延拓）。因此 $M\mapsto\operatorname{Ann}(\omega(M))$ 为保持维数和和的格同构。把右对偶 $E'^*$ 看作左 $A^{\mathrm{op}}$-空间，应用 a) 得半线性双射 $v:E\to E'^*$，对应反自同构 $\tau:A\to A$，满足 $v(ax)=v(x)\tau(a)$。定义 $\Phi(x,y)=\tau^{-1}(v(x)(y))$，则第一槽线性、第二槽对 $\tau^{-1}$ 半线性。$v(E)=E'^*$ 的泛函分离 $E'$，故右非退化。由构造，$M^0$ 是 $v(M)$ 的零化子，恰为 $\omega(M)$。

---
