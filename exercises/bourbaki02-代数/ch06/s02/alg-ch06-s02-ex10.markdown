## 题面

¶ 除非另有明确说明，本文所考虑的所有环均假定为交换环。

a) 设 K 是一个可序域，E 是 K 的一个伽罗瓦扩张。证明：要么 E 是可序的，要么存在 K 的一个包含于 E 的可序代数扩张 F，使得 E 是 F 的二次扩张（使用 V 第 70 页定理 6）。

b) 证明多项式 $X^{4} + 2$ 在 Q 上不可约，并且在 Q 上添加该多项式的一个根所得到的 Q 的 4 次扩张 K 不包含除 Q 以外的任何可序子域（利用伽罗瓦理论找出 K 的所有子域）。

## 解答

**(a)** 在含 $E$ 的 $K$ 的代数闭包 $\Omega$ 中，取 $K$ 的任一已选定全序的实闭包 $R$。由极大序域的刻画，$\Omega=R(i)$，其中 $i^2=-1$，并有固定域为 $R$ 的共轭对合 $\sigma$。由于 $E/K$ 是 Galois 扩张，$\sigma(E)=E$。若 $\sigma|_E$ 为恒等，则 $E\subset R$ 可序。否则取 $F=E\cap R$，即 $\sigma|_E$ 的固定域，则 $F$ 可序，且 $[E:F]=2$。为直接看到后一点，取 $u\in E$ 使 $u-\sigma(u)=v\ne0$。对任一 $x\in E$，$(x+\sigma(x))/2$ 与 $(x-\sigma(x))/(2v)$ 都属于 $F$，于是 $E=F+Fv$。

**(b)** $T^4+2$ 在素数 $2$ 处满足 Eisenstein 判据。取一个根 $\alpha$，记 $K=\mathbb Q(\alpha)$，$L=\mathbb Q(\alpha^2)$，则 $(\alpha^2)^2=-2$，$[K:L]=[L:\mathbb Q]=2$。若 $i\in K$，因 $L\ne\mathbb Q(i)$，可得 $K=L(i)$。而 $L(\sqrt{\alpha^2})=L(\sqrt{-1})$ 若成立，则 $-\alpha^2$ 必为 $L$ 中的平方。其从 $L$ 到 $\mathbb Q$ 的范数为 $2$，在 $\mathbb Q$ 中不是平方，所以这是不可能的。

故分裂域 $N=K(i)$ 的次数为 $8$，其 Galois 群由 $r:\alpha\mapsto i\alpha,\ i\mapsto i$ 和 $s:\alpha\mapsto\alpha,\ i\mapsto-i$ 生成，满足 $r^4=s^2=1$、$srs=r^{-1}$。$K$ 对应子群 $\langle s\rangle$。含 $\langle s\rangle$ 的四阶子群只有 $\langle r^2,s\rangle$，因为若还含 $r$ 的奇次幂，或含 $r$ 的奇次幂与 $s$ 的乘积，就会生成整个群。因此 $K$ 的中间子域只有 $\mathbb Q,L,K$。在 $L$ 中 $-2$ 是平方，在 $K$ 中它是四次幂，故二者均不可序。

---
