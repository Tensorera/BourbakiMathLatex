## 题面

用 $\mu$ 表示 $\mathbf{R}$ 上的 Lebesgue 测度。称 $x \in \mathbf{R}$ 为 $\mathbf{R}$ 的子集 A 的密度点，如果当 $h$ 与 $k$ 经取 $>0$ 的值而趋于 0 时，商 $\mu^{*}(\mathrm{A} \cap [x - h, x + k]) / (h + k)$ 趋于 1。证明：$\mathbf{R}$ 的任意子集 A 中不是 A 的密度点的点所成之集对 $\mu$ 可忽略。（化归于 A 含于紧区间 $[a, b]$ 的情形，并考察函数 $s_{\mathrm{A}}(x) = \mu^{*}(\mathrm{A} \cap [a, x])$。取一个包含 A 的开集递减序列 $(\mathrm{A}_n)$，使以 $s_{\mathrm{A}_n}(x) - s_{\mathrm{A}}(x)$ 为通项的级数在 $[a, b]$ 上收敛，并利用习题 13。）

## 解答

先设 \(A\subset[a,b]\)。取包含 \(A\) 的 Lebesgue 可测集 \(B\subset[a,b]\) 使 \(\mu(B)=\mu^*(A)\)，可由开外逼近的可数交得到。对每个可测 \(E\subset B\)，有 \(\mu^*(A\cap E)=\mu(E)\)：否则
\[
 \mu^*(A)\le\mu^*(A\cap E)+\mu^*(A\setminus E)
 \le\mu^*(A\cap E)+\mu(B\setminus E)<\mu(B),
\]
矛盾。因此对任意区间 \(J\)，\(\mu^*(A\cap J)=\mu(B\cap J)\)。

令 \(F(x)=\int_a^x1_B(t)\,dt\)。由第 14 题，几乎每个 \(x\in B\) 有 \(F'(x)=1\)。在这些点，左右各自的平均值都趋于 \(1\)。合并的比例
\[
 \frac{\mu(B\cap[x-h,x+k])}{h+k}
 =\frac{h}{h+k}\frac{F(x)-F(x-h)}h
   +\frac{k}{h+k}\frac{F(x+k)-F(x)}k
\]
因而在 \(h,k\) 独立趋零时仍趋于 \(1\)。由上段等式，此比例也等于题述对 \(A\) 的外测度比例。故 \(A\) 中除零测集外皆为密度点。一般 \(A\) 对 \(A\cap[-n,n]\) 应用，再只取区间内部的点，在足够小的邻域中这与原 \(A\) 一致。可数并即得。

---
