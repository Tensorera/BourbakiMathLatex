## 题面

**第 6 题**

设 $\mathbf{E}$ 是一个模。令 $\mathbf{ME}$ 为 $\mathbf{E}$ 的自由代数（代数，第三章，§2，习题 13）。回忆 $\mathrm{ME} = \bigoplus_{n\geqslant 1}\mathrm{E}_n$，其中

$$
\mathrm{E} _ {1} = \mathrm{E}, \qquad \mathrm{E} _ {n} = \bigoplus_ {p + q = n} \mathrm{E} _ {p} \otimes \mathrm{E} _ {q} \quad \text {if} \quad n \geqslant 2,
$$

且 ME 上的代数结构由典范映射 $\mathbf{E}_n\otimes \mathbf{E}_m\to \mathbf{E}_{n + m}$ 定义。

**(a)** 设 J 是 ME 中包含形如 xx 以及 $(xy)z + (yz)x + (zx)y$（其中 x、y、z 属于 E）的元素的最小双边理想。令 LE = ME/J。证明 J 是 ME 的分次理想；从而得到 LE 的一个分次 $(\mathrm{L}^{n}\mathrm{E})_{n\geqslant1}$。

**(b)** 证明 LE 是一个李代数；它称为模 E 的自由李代数。证明对每个李代数 g 和每个线性映射 f: $E \to g$，存在唯一一个延拓 f 的李代数同态 F: $LE \to g$。

**(c)** 定义同构 $\mathbf{E} \to \mathbf{L}^1\mathbf{E}$ 和 $\wedge^2\mathbf{E} \to \mathbf{L}^2\mathbf{E}$。证明 $\mathbf{L}^3\mathbf{E}$ 可与 $\mathbf{E} \otimes \wedge^2\mathbf{E}$ 对由下列元素生成的子模取商所得的模相识别：

$$
x \otimes (y \wedge z) + y \otimes (z \wedge x) + z \otimes (x \wedge y) \quad \text { for } x, y, z \text { in } E.
$$

**(d)** 证明当 E 是以 X 为基的自由模时，LE 可与第 2 号中定义的自由李代数 $\mathrm{L}(\mathbf{X})$ 相识别。

**(e)** 证明 E 到 LE 的包络代数 U(LE) 中的典范映射可以延拓为张量代数 TE 到 U(LE) 的一个同构。

**(f)** 设 $\sigma$ 是从 $\wedge^2\mathrm{E}$ 到 $\mathsf{T}^2\mathsf{E}$ 的线性映射，满足

$$
\sigma (x \wedge y) = x \otimes y - y \otimes x.
$$

构造一个使 $\sigma$ 不是单射的模 E。由此推出，对于这个模，LE 到 U(LE) 的典范映射不是单射（参见第一章 §2 的习题 9）。

## 解答

**(a)、(b)** 为得到题意中的自由李代数，生成关系中的 $x,y,z$ 必须遍历 $\mathrm{ME}$。若只遍历原模 $E$，则 (b) 一般不成立。以二维向量空间 $E=Kx+Ky$ 为例，低三阶的商中，先对二阶的交换交替关系取商，这在三阶留下 $(\wedge^2E\otimes E)\oplus(E\otimes\wedge^2E)$ 两个独立直因子。三阶原题的 Jacobi 关系在此前一个因子中是交替三线性式，因此在二维时为零。于是 $(xy)x+x(xy)$ 在商中非零，两项分别属于两个直因子，故商不满足括号反对称性。

以下用更正后的理想。可用齐次 $xx$、齐次 $xy+yx$ 及齐次变量的 Jacobi 式生成它：分解一般变量得到这些项，反过来 $xy+yx=(x+y)^2-x^2-y^2$。所以该理想是分次的。商中交替性和 Jacobi 恒等式成立，故为李代数。任一从 $E$ 到李代数的线性映射先唯一延拓为自由非结合代数的同态，再消灭全部定义关系，因而唯一通过此商。

**(c)** 一阶没有关系，故 $L^1E=E$。二阶关系为所有 $x\otimes x$，所以 $L^2E=\wedge^2E$，映射 $x\wedge y\mapsto[x,y]$ 给出同构。三阶利用二阶关系先得到 $(\wedge^2E\otimes E)\oplus(E\otimes\wedge^2E)$。三阶反对称性把前一因子与后一因子按换序后的负值等同。余下的 Jacobi 关系恰为题列三项和（取右嵌套次序），因此该商就是 $L^3E$。

**(d)** 若 $E$ 以 $X$ 为基，从 $E$ 到任一模的线性映射由在 $X$ 上的任意映射唯一决定。故 (b) 的泛性质与以 $X$ 为自由生成集的李代数的泛性质相同，得到所需同构。

**(e)** 对任一单位结合代数 $A$，从 $U(LE)$ 到 $A$ 的代数同态，等价于从 $LE$ 到 $A$ 的交换子李代数的同态，再等价于从 $E$ 到 $A$ 的线性映射。这也是 $T(E)$ 的泛性质，且对应保持 $E$ 的典范映射，故题给映射延拓为同构。

**(f)** 取 $K=\mathbb F_2[a,b,c]/(a^2,b^2,c^2)$，令 $F=K^3$，基为 $e_1,e_2,e_3$，并令 $E=F/Kr$，其中 $r=ae_1+be_2+ce_3$。在 $\wedge^2F$ 中置
$$
w=ab\,e_1\wedge e_2+ac\,e_1\wedge e_3+bc\,e_2\wedge e_3.
$$
它在 $F\otimes F$ 的反对称化像恰为 $r\otimes r$，因为对角系数平方为零，且特征为二。因此在 $E\otimes E$ 的像为零。另一方面，$\wedge^2E=\wedge^2F/(r\wedge F)$，$w$ 在此商中非零。确实，若 $w=r\wedge v$，比较总次数二可设 $v$ 的坐标都是 $a,b,c$ 的一次式。记这三个坐标中各自同位字母的系数为 $\lambda_1,\lambda_2,\lambda_3\in\mathbb F_2$。比较三对 $e_i\wedge e_j$ 的相应 $ab,ac,bc$ 系数，得到 $\lambda_i+\lambda_j=1$ 对每个 $i<j$ 成立；三式相加得 $0=1$。因此 $\sigma$ 非单射。由 (c)、(e)，它正是 $LE\to U(LE)$ 在二阶的限制，故后者非单射。

---
