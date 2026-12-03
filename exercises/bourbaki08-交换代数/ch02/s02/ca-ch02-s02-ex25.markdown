## 题面

**第 25 题** ¶

沿用习题 24 的记号，假设 A 是一个左 neat 环。

**(a)** 证明典范映射 $j_{\mathbf{A}}: \mathbf{A} \to \mathbf{A}_{\mathcal{F}}$ 是单射的，这使我们可以把 A 等同于 $\mathbf{A}_{\mathcal{F}}$ 的一个子群。设 $\mathcal{F}'$ 是左理想 $l'$ （ $\mathbf{A}_{\mathcal{F}}$ 的，满足 $l'_{\mathcal{F}} = \mathbf{A}_{\mathcal{F}}$ ）组成的集合；证明 $\mathcal{F}'$ 是左理想 $l'$ （ $\mathbf{A}_{\mathcal{F}}$ 中满足 $l' \cap m' \neq 0$ （对每个左理想 $m' \neq 0$ ， $\mathbf{A}_{\mathcal{F}}$ 的））组成的集合。（先证明对每个左理想 $m' \neq 0$ （ $\mathbf{A}_{\mathcal{F}}$ 的），有 $A \cap m' \neq 0$ ；另一方面注意诸理想 $l' \in \mathcal{F}'$ 恰是 $\mathbf{A}_{\mathcal{F}}$ 的包含某个理想 $m \in \mathcal{F}$ 的左理想。）证明环 $\mathbf{A}_{\mathcal{F}}$ 是左 neat 环。

**(b)** 证明 $\mathbf{A}_{\mathcal{F}}$ 是一个内射 A-模，也就是说（《代数》第 II 章 §2 习题 11），对 A 的每个左理想 I 以及所有

$$
u \in \operatorname{Hom} _ {\mathbf {A}} (\mathfrak {l}, (\mathrm{A} _ {\mathcal {F}}) _ {s}),
$$

存在 $a' \in \mathbf{A}_{\mathcal{F}}$ 使 $u(x) = xa'$ （对所有 $x \in \mathfrak{l}$ ）。（利用习题 24 (b) 与习题 19 (c)。）由此推出，A-模 $\mathbf{A}_{\mathcal{F}}$ 的每个自同态都形如 $u: x \mapsto xa'$ ，其中 $a' \in \mathbf{A}_{\mathcal{F}}$ （注意由习题 19 (e)，$\operatorname{Hom}_{\mathbf{A}}(\mathbf{A}, \mathbf{A}_{\mathcal{F}}) = \operatorname{Hom}_{\mathbf{A}_{\mathcal{F}}}(\mathbf{A}_{\mathcal{F}}, \mathbf{A}_{\mathcal{F}})$ ）；同样有 $\operatorname{Ker}(u) = (\operatorname{Ker}(u))_{\mathcal{F}}$ 。

**(c)** 证明对每个左理想 $\mathfrak{l}$ （ $\mathbf{A}$ 的），$\mathfrak{l}_{\mathcal{F}}$ 是 $\mathbf{A}_{\mathcal{F}}$ 的一个直因子。（设 $\mathfrak{m}$ 是 $\mathbf{A}$ 的一个左理想，满足 $\mathfrak{m} \cap \mathfrak{l} = 0$ 且 $\mathfrak{m} + \mathfrak{l} \in \mathcal{F}$ ；把 $\mathfrak{m} + \mathfrak{l}$ 到 $\mathfrak{m}$ 上的、在 $\mathfrak{l}$ 上为零的投射延拓为一个自同态 $p$ （ $\mathbf{A}_{\mathcal{F}}$ 的）；证明 $p^2 = p$ 且 $\operatorname{Ker}(p) = \mathfrak{l}_{\mathcal{F}}$ 。）

**(d)** 证明 $A_{F}$ 是一个绝对平坦环（第 I 章 §2 习题 17）。（化为 $A = A_{F}$ 的情形。若 u 是自同态 $x \mapsto xa$ （左 A-模 $A_{s}$ 的），则 $\operatorname{Ker}(u) = (\operatorname{Ker}(u))_{\mathcal{F}}$ ，因而 $\operatorname{Ker}(u)$ 在 $A_{s}$ 中有一个补理想 m；注意 $\operatorname{Im}(u)$ 同构于 m，从而是内射的（《代数》第 II 章 §2 习题 11），因此是 $A_{s}$ 的一个直因子（同上）。最后，利用《代数》第 II 章 §1 习题 13。）

## 解答

---
