## 题面

**第 51 题**

设 A 是 $\lambda$-环，$(\mathbf{X}_i)_{i\in I}$ 是一族未定元。引入未定元族 $(\lambda_n\mathbf{X}_i)_{(n,i)\in \mathbf{J}\times \mathbf{I}}$，使得 $\lambda_1\mathbf{X}_i = \mathbf{X}_i$（对所有 $i\in I$）。考虑多项式代数 $\mathrm{B} = \mathrm{A}\big[(\lambda_n\mathbf{X}_i)_{(n,i)\in \mathbf{J}\times \mathbf{I}}\big]$。

环同态 $\lambda: A \to \Lambda(A) \subset \Lambda(B)$ 可唯一扩张为环同态 $\lambda: B \to \Lambda(B)$，使得

$$
\lambda (X _ {i}) = 1 + \sum_ {n \in \mathbf {J}} (\lambda_ {n} X _ {i}) T ^ {n}
$$

并且对 $q \geqslant 2$，有

$$
\lambda (\lambda_ {q} \mathrm{X} _ {i}) = \lambda_ {q} ^ {\mathrm{B}} (\lambda (\mathrm{X} _ {i})).
$$

**a)** 证明 (B, λ) 是 λ-环。（这相当于证明环同态图表

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part001_09ec3539.jpg)

是交换的。只需在环 B 的一个生成集上加以验证。）

**b)** 设 C 是 $\lambda$-环，$\rho:A \to C$ 是 $\lambda$-态射，$(c_i)_{i\in I}$ 是 C 中元素的一个族。存在唯一的 $\lambda$-态射 $\rho':B \to C$，它扩张 $\rho$，且满足 $\rho'(X_i) = c_i$（对所有 $i\in I$）。

## 解答

记 $x_{q,i}$ 为题中的自由变量，$x_{1,i}=X_i$。写 $C_0=\Lambda(B)$、$\delta=\lambda^B:C_0\to\Lambda(C_0)$。先按题给式在 $A$ 与所有自由变量上赋值，得到唯一的环同态 $h:B\to C_0$。令 $f_i=1+\sum_{n\ge1}x_{n,i}T^n$，则 $h(X_i)=f_i$，且对 $q\ge1$ 有 $h(x_{q,i})=\delta_q(f_i)$（$q=1$ 是首系数恒等）。一次系数投影 $C_0\to B$ 是环同态；它与 $h$ 复合在 $A$ 上为恒等。习题 46(d) 在 $m=1$ 的多项式为 $Q_{q,1}=s_q$，所以 $h(x_{q,i})=\delta_q(f_i)$ 的一次系数为 $x_{q,i}$。因此该复合是恒等。由于 $h$ 保加法，这已给预 $\lambda$-结构。

**a)** 比较两个环同态 $\delta h$ 与 $\Lambda(h)h:B\to\Lambda(C_0)$。在 $A$ 上它们相同，由 $A$ 的 $\lambda$ 恒等式及习题 45 的自然性。在 $X_i$ 上，两者的第 $q$ 系数相同：前者给 $\delta_q(f_i)$，后者给 $h(x_{q,i})$。对于其余生成元 $x_{q,i}$，用 $h(x_{q,i})=\delta_q(f_i)$。习题 45(c) 的 $\delta$ 是 $\lambda$-态射，所以 $\delta(\delta_q(f_i))=\lambda_q^{C_0}(\delta(f_i))$。同时 $\Lambda(h)$ 对任意环同态 $h$ 都是规范 $\lambda$-态射，故 $\Lambda(h)(\delta_q(f_i))=\lambda_q^{C_0}(\Lambda(h)(f_i))$。两边内参数已在 $X_i$ 处证得相同。于是图在所有生成元上交换，全局亦然，故 $(B,h)$ 是 $\lambda$-环。

**b)** 必须有 $\rho'(x_{q,i})=\lambda_q^C(c_i)$，故至多一个。按此值及 $\rho$ 延拓为多项式环同态。检验 $\Lambda(\rho')h=\lambda_C\rho'$：在 $A$ 上由 $\rho$ 的假设，在 $X_i$ 上由 $f_i$ 的系数定义；在 $x_{q,i}$ 上由规范结构对 $\Lambda(\rho')$ 的自然性，再由 $C$ 的 $\lambda$-恒等式，得
$\Lambda(\rho')(\delta_q(f_i))=\lambda_q^{C}(\lambda_C(c_i))=\lambda_C(\lambda_q(c_i))$，
其中右式内的 $\lambda_q$ 指 $C$ 的系数运算，左式中带上标的 $\lambda_q^{C}$ 指 $\Lambda(C)$ 的规范运算。故所得确为 $\lambda$-态射。

---
