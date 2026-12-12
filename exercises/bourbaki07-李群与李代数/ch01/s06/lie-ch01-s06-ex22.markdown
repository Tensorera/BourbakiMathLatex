## 题面

**第 22 题**

第 6 节的约定除非另有说明均有效。

**(a)** 设 $\mathfrak{g}$ 为任意特征的代数闭域 $\mathbf{K}$ 上的幂零李代数。设 $\mathfrak{z}$ 为其中心，$\rho$ 为 $\mathfrak{g}$ 的有限维表示，$\beta$ 为相应的双线性形式。证明 $\mathfrak{z}\cap \mathcal{D}\mathfrak{g}$ 与 $\mathfrak{g}$ 关于 $\beta$ 正交。（利用 Jordan-Hölder 列归结为 $\rho$ 单的情形。然后注意，对 $z\in \mathfrak{g}\cap \mathcal{D}\mathfrak{g},\rho (z)$ 是迹为零的标量矩阵。再利用第 4 节练习 22 (b)。）由此推出，若 $\beta$ 非退化，则 $\mathfrak{g}$ 交换。（利用第 4 节练习 3 (a)。）

**(b)** 假设 $\mathbf{K}$ 的特征为 2。证明对可解李代数 $\mathfrak{gl}(2,\mathbf{K}) = \mathfrak{g}$，与恒等表示相应的双线性形式非退化，但中心 $\mathfrak{z}$ 包含在 $\mathcal{D}\mathfrak{g}$ 中且 $\neq \{0\}$。

**(c)** 设 g 为 K 上以 $(a, b, c, d, e, f)$ 为基的 6 维李代数，其乘法表为 $[a, b] = -[b, a] = d$、$[a, c] = -[c, a] = e$、$[b, c] = -[c, b] = f$，其余括积均为 0。设 β 为 g 上的双线性形式，满足 β $(c, d) = \beta(d, c) = 1$、β $(a, f) = \beta(f, a) = 1$、β $(b, e) = \beta(e, b) = -1$，且 β 在所论基的有序偶上的其余取值均为 0。证明 β 不变，g 幂零，$\mathfrak{z} = \mathcal{D}g \neq \{0\}$，且 β 非退化。

## 解答

**(a)** 对表示的组成列取块上三角矩阵，$\operatorname{Tr}(\rho(z)\rho(x))$ 等于各简单次商的对应迹之和，所以可设表示简单。此时 $\rho(z)=cI$ 对中心元素成立。又若 $z\in\mathcal D\mathfrak g$，有 $c\dim V=\operatorname{Tr}\rho(z)=0$。由 §4 第 22 题（b），简单模上每个 $\rho(x)$ 只有一个特征值 $\lambda_x$。于是 $\operatorname{Tr}(\rho(z)\rho(x))=c\,\lambda_x\dim V=0$，在任意特征成立。若 $\mathfrak g$ 不交换，其非零导出理想与中心有非零交（§4 第 3 题），从而这种迹形式退化。

**(b)** 矩阵配对 $(A,B)\mapsto\operatorname{Tr}(AB)$ 非退化，因为 $E_{ij}$ 与 $E_{ji}$ 互为对偶基。特征二时，$\mathcal D\mathfrak{gl}_2=\mathfrak{sl}_2$，其导出代数为 $KI$（§4 第 9 题），再下一项为零，所以 $\mathfrak{gl}_2$ 可解。其非零中心 $KI$ 包含于 $\mathfrak{sl}_2$。

**(c)** 写 $A=\langle a,b,c\rangle,\ Z=\langle d,e,f\rangle$。括号给 $\bigwedge^2 A\simeq Z$，而 $Z$ 中心化全部，故 Jacobi 恒等式成立且代数二步幂零、导出理想为 $Z$。若 $0\ne x\in A$，可取 $y\in A$ 与它独立，使 $[x,y]\ne0$，所以中心也恰为 $Z$。题给配对使 $A,Z$ 双对偶，因此非退化。为证不变性，只需看三个输入均在 $A$ 的情况，其余自动为零。在 $A$ 上，$\beta([x,y],z)$ 正是以 $(a,b,c)$ 为基的行列式：题列三个值给出交错符号。行列式保持循环排列，所以 $\beta([x,y],z)=\beta(x,[y,z])$，得不变性。

---
