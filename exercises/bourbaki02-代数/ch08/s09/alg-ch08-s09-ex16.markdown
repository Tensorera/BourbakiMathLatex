## 题面

设 A 是一个环，$\mathfrak{a}$ 是含于 A 的根中的一个双边理想。设 M 与 N 是 A-模，$u: \mathrm{M} \to \mathrm{N}$ 是一个同态。用 $\overline{u}: \mathrm{M} / \mathfrak{aM} \to \mathrm{N} / \mathfrak{aN}$ 表示 A/ $\mathfrak{a}$-模的、由 $u$ 导出的同态。

a) 假设 M 与 N 都是有限生成的且 N 是投射的。若 $\overline{u}$ 是双射，则 u 亦然。

b) 给出一个 M 与 N 都是秩 1 自由模且 $\overline{u}$ 是单射但 $\operatorname{Ker}(u) \neq 0$ 的例子。c) 假设 M 与 N 都是投射的。若 $\overline{u}$ 诱导出到一个直因子上的同构，则 u 是单射（化归到 M 与 N 是自由且相等并且 $\overline{u}$ 是恒等的情形，然后利用 a)）。此外，若 M 是有限生成的，则 u 的像是 N 的一个直因子。

c) 假设 M 是有限生成的且 N 是投射的。若 $\overline{u}$ 是双射，则 u 亦然（把 c) 应用于一个同态 $v: N \to M$，它满足 $\overline{v} = \overline{u}^{-1}$，从而断定 N 是有限生成的）。

d) 若 M 是投射的且 M/ $\mathfrak{aM}$ 为零，则 M 为零。

## 解答

记 $\bar M=M/\mathfrak aM$，其余同理。按两处同标 c) 的顺序回答。

**a)** $\bar u$ 满射意味着 $\operatorname{coker}u=\mathfrak a\operatorname{coker}u$。该商有限生成，由 Nakayama 引理为零，故 $u$ 满射。由于 $N$ 投射，$M=\ker u\oplus N$，核有限生成。模掉 $\mathfrak a$ 后的单射性给出 $\ker u=\mathfrak a\ker u$，再用 Nakayama 引理知核为零。

**b)** 取 $A=K[X,Y]/(XY,Y^2)$，$\mathfrak a=(\bar Y)$，由其平方为零知 $\mathfrak a\subset\Re(A)$。令 $M=N=A$ 并令 $u$ 为乘 $\bar X$。模 $\mathfrak a$ 后是 $K[X]$ 上乘 $X$，故单射，但 $u(\bar Y)=0$ 且 $\bar Y\ne0$。

**第一处 c)** 若 $P$ 投射而 $w:P\to P$ 模 $\mathfrak a$ 为恒等，则 $w$ 单射。把 $P$ 作为自由模 $F$ 的直因子，在补模上把 $w$ 延拓为恒等。若 $x$ 属于延拓的核，取支撑包含 $x$ 的有限自由坐标直因子 $F_0$，把延拓限制并投影到 $F_0$。所得 $F_0$ 的自同态模 $\mathfrak a$ 为恒等，由 a) 可逆，因此 $x=0$。

现在取 $\bar u$ 的左逆 $\bar v$，由 $N$ 投射将其提升为 $v:N\to M$。$vu$ 模 $\mathfrak a$ 为恒等，故单射，推出 $u$ 单射。若 $M$ 有限生成，则 a) 还使 $vu$ 可逆，于是 $(vu)^{-1}v$ 是 $u$ 的左逆，像为直因子。

**第二处 c)** 由 $N$ 投射可把 $\bar u^{-1}$ 提升成 $v:N\to M$。因 $\bar v$ 满射且 $M$ 有限生成，对 $\operatorname{coker}v$ 用 Nakayama 引理可知 $v$ 满射。另一方面 $uv$ 是投射模 $N$ 上模 $\mathfrak a$ 为恒等的自同态，由上一步的引理单射，故 $v$ 也单射。于是 $N\simeq M$ 有限生成，再用 a) 得 $u$ 同构。

**末问)** 若 $M/\mathfrak aM=0$，零自同态和恒等自同态在该商上一致。对零自同态应用第一处 c) 的引理，它必须单射，故 $M=0$。

---
