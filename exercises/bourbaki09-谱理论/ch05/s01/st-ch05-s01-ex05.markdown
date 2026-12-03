## 题面

令 G 为拓扑群，H 为 G 的开子群。记 p 为典范投影 $G \rightarrow G/H$。

**a)** 令 $\sigma\colon\mathrm{G/H}\to\mathrm{G}$ 为满足 $p\circ\sigma=\mathrm{Id}_{\mathrm{G/H}}$ 的映射。记 $\beta\colon\mathrm{G}\times\mathrm{G/H}\to\mathrm{H}$ 为由 $\beta(g,x)=\sigma(gx)^{-1}g$ 定义的映射。映射 $\beta$ 是连续的。

**b)** 令 $\pi$ 为 H 在希尔伯特空间 E 中的有界表示。记 F 为希尔伯特空间 $\ell^2 (\mathrm{G / H};\mathrm{E})$。公式

$$
\varrho (g) f (x) = \pi (\beta (g ^ {- 1}, x) ^ {- 1}) f (g ^ {- 1} x)
$$

定义了 G 在 F 中的连续有界表示。

**c)** 若 F 上存在一个希尔伯特范数 q，使得表示 $\varrho$ 是 G 在 $(F,q)$ 中的酉表示，则 E 上存在一个希尔伯特范数 $\widetilde{q}$，使得 $\pi$ 是 H 在 $(E,\widetilde{q})$ 中的酉表示。

## 解答

**(a)** 题给公式遗漏了最后一个因子。$\sigma(gx)^{-1}g$ 一般不属于 $H$；例如 $g=1$ 而 $x\ne H$ 时，$\sigma(x)^{-1}\notin H$。正确的陪集余循环为
$$
\beta(g,x)=\sigma(gx)^{-1}g\sigma(x).
$$
两个元素 $g\sigma(x)$ 与 $\sigma(gx)$ 同属于同一个左陪集，所以该式落在 $H$。因 $H$ 开，$G/H$ 离散，截面及自然作用连续，故 $\beta$ 连续。直接相乘给
$$
\beta(gh,x)=\beta(g,hx)\beta(h,x).
$$

**(b)** 由 (a)，$\beta(g^{-1},x)^{-1}=\beta(g,g^{-1}x)$，因此逐点代入题给公式，余循环恒等式正给出 $\varrho(g)\varrho(h)=\varrho(gh)$，且 $\varrho(1)=I$。陪集被 $g$ 置换，故 $\|\varrho(g)\|\le\sup_{h\in H}\|\pi(h)\|$。若 $f$ 有限支撑，则 $g$ 在单位元足够近时固定所有涉及的陪集，且相应有限个系数由 $\beta$ 与 $\pi$ 的连续性强收敛到恒等。于是 $\varrho(g)f\to f$；再由有限支撑稠密及一致界，得到整个空间的强连续性。该强连续性与一致界给出作用的联合连续性。

**(c)** 可选 $\sigma(H)=1$，此时把 $E$ 嵌入为只在陪集 $H$ 有值的函数，该嵌入对 $H$ 交织 $\pi$ 与 $\varrho$。一般截面只使该陪集的作用成为由 $\pi(\sigma(H))$ 共轭的表示，预合成 $\pi(\sigma(H))^{-1}$ 即得同样的交织。将 $q$ 沿该嵌入拉回，得到等价且完备的希尔伯特范数 $\widetilde q$，因为 $q$ 是对 $F$ 的等价希尔伯特范数。于是 $\pi$ 关于 $\widetilde q$ 酉。

---
