## 题面

设 A 为主理想整环，其分式域为 K。

a) 证明：对于每个A-模M，典范同态 $c_{\mathbf{M}}: \mathbf{M} \to \mathbf{D}(\mathbf{D}(\mathbf{M}))$ 是单射的（参见II，第389页，习题13）。

b) 若 $u: \mathbf{M} \to \mathbf{N}$ 是 A-模的一个同态，定义从 $D(\operatorname{Im}(u))$ 到 $\operatorname{Im}(D(u))$ 、从 $D(\operatorname{Ker}(u))$ 到 $\operatorname{Coker}(D(u))$ 以及从 $D(\operatorname{Coker}(u))$ 到 $\operatorname{Ker}(D(u))$ 的自然同构。

c) 设 M 是一个 A-模，N 是 M 的一个子模。在第 9 节的记号下，证明 $N^{00} = N$ （利用 a) 和 b)）。模 $N^{0}$ 具有有限长度，当且仅当 M/N 具有有限长度。反之，对 D(M) 的任意有限长度子模 $N'$ ，模 $N'^{0}$ 是 M 的一个子模，使 $M/N^{0}$ 具有有限长度，且 $N' = N'^{00}$ 。

$d$ ) 若 $\mathbf{M}$ 是挠 A-模，且 $\mathbf{M}_{\pi}$ 表示 $\pi$ -准素分量（属于 $\mathbf{M}$ ），证明 $\mathrm{D}(\mathbf{M})$ 同构于 $\prod_{\pi \in \mathbb{P}}\mathrm{Hom}(\mathbf{M}_{\pi},\mathbf{U}_{\pi})$ ，其中 $\mathbf{P}$ 是 A 的不可约元素的一个代表系，且 $U_{\pi}$ 是 K/A 的 $\pi$ -准素分量，对每个 $\pi \in P$ （VII，第 54 页，习题 3）。

e) 由d)推出， $\mathrm{D}(\mathrm{K}/\mathrm{A})$ 同构于乘积 $\prod_{\pi\in P}\hat{\mathbf{A}}_{(\pi)}$ ，其中

$\hat{\mathbf{A}}_{(\pi)}$ 表示 VII，第 54 页，习题 2 中定义的环 $\mathbf{A}_{(\pi)}$ 的完备化，其拓扑由取理想 $\pi^n\mathbf{A}_{(\pi)}$ 为 0 的开邻域基来定义（此完备化还可等同于逆向极限 $\lim (\mathbf{A} / \mathbf{A}\pi^n)$ ）。

f) 若 M 是有限长度的 A-模，且 a 是其零化子，证明 D(M) 同构于与 M 相伴的忠实 (A/a)-模的对偶。

g) 设 M 是有限长度的 A-模。证明：若 N 是 M 的子模，则存在 M 的子模 P，使得 M/N 同构于 P，且 M/P 同构于 N（利用 VII，第 26 页，命题 10 及 VII，第 27 页，命题 12）；具有这些性质的 M 的两个子模称为互反的。证明：对所有 $\alpha \in A$ ，M 的子模 $M(\alpha)$ （由所有满足 $x \in M$ 且 $\alpha x = 0$ 的元素组成）与子模 $\alpha M$ 是互反的。

## 解答

用第 9 节的约定，$A$ 非域，$D(M)=\operatorname{Hom}_A(M,K/A)$。若 $A$ 是域，则 $K/A=0$，a) 对非零模不成立。

a) 对 $0\ne x\in M$，若 $Ax\simeq A/\alpha A$，将 $x$ 送到 $\alpha^{-1}+A$；若 $Ax$ 自由，取 $K/A$ 中任一非零元作为其像。$K/A$ 可除，故内射，能把此映射延拓到 $M$。故典范求值能检测每个非零 $x$。

b) 写 $I=\operatorname{Im}u$。$D(I)\to\operatorname{Im}D(u)$ 由沿 $M\to I$ 拉回给出满射，因为每个 $I\to K/A$ 可延拓到 $N$；它显然单射。$D(M)\to D(\ker u)$ 是满射，其核恰是从 $I$ 拉回的映射，故诱导第二个同构（取逆即题面方向）。$D(\operatorname{coker}u)\to\ker D(u)$ 由商映射拉回给出，因为消去 $I$ 的映射都唯一经过商。

c) $N^0=D(M/N)$，而 a) 用于 $M/N$ 给出 $N^{00}=N$。有限长度模与其对偶同构，这在循环因子上来自 $(K/A)[\alpha]=\alpha^{-1}A/A\simeq A/\alpha A$。若 $N^0$ 长度有限，a) 将 $M/N$ 嵌入 $D(N^0)$，亦有限长。给定有限长度 $N'\subseteq D(M)$，求值使 $M/N'^0$ 嵌入 $D(N')$，其长度有限。配对两边都非退化，故反向亦有 $N'\hookrightarrow D(M/N'^0)$。长度比较使两嵌入均满，故 $N'=N'^{00}$；题面的商分母这里应为 $N'^0$。

d) $M=\bigoplus_\pi M_\pi$，从直和出发的同态组成各分量同态的乘积。每个 $M_\pi$ 的元素被 $\pi$ 的幂消去，故像位于 $U_\pi$。

e) $U_\pi$ 是循环子模 $A(\pi^{-n}+A)$ 的递增并。自同态在第 $n$ 个子模上由模 $\pi^n$ 的乘数确定，一致性即各乘数对降模相容。因此 $\operatorname{End}_A(U_\pi)\simeq\varprojlim A/\pi^nA$，并与局部化的完备化同构。应用 d)。

f) 写 $\mathfrak a=(\alpha)$。像被 $\alpha$ 消去，所以 $D(M)=\operatorname{Hom}_{A/\mathfrak a}(M,(K/A)[\alpha])$。选取生成元 $\alpha\ne0$ 后，乘 $\alpha$ 给出 $(K/A)[\alpha]\simeq A/\mathfrak a$，从而得到其在 $A/\mathfrak a$ 上的对偶。

g) 任取同构 $D(M)\simeq M$，将 $N^0$ 送到 $P$。由 b) 得 $P\simeq D(M/N)\simeq M/N$ 与 $M/P\simeq D(N)\simeq N$。乘 $\alpha$ 给出 $M/M(\alpha)\simeq\alpha M$。此外，$(\alpha M)^0=D(M)[\alpha]\simeq M(\alpha)$，而 $(\alpha M)^0\simeq D(M/\alpha M)\simeq M/\alpha M$，给出互反的另一半。

---
