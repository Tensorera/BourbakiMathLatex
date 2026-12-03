## 题面

¶ 设 L 是交换域 K 的一个有限伽罗瓦扩张（伽罗瓦群为 G）。设 V 与 V' 是 K-向量空间，w（相应地，w'）是 V（相应地，V'）上一个 $(p,q)$ 型张量。从 $(V,w)$ 到 $(V',w')$ 的一个 L-同构是一个 L-线性同构 $u:V_{(L)}\to V_{(L)}'$，使得 $u^{\otimes p}\otimes(^{t}u^{-1})^{\otimes q}$ 把 w 的像映为 $w'$ 的像。我们用 $\operatorname{Aut}_{\mathrm{L}}(\mathrm{V},w)$ 表示 $(\mathrm{V},w)$ 的 L-自同构所成的群，G 在其上通过 $\sigma\varphi=(1_{\mathrm{V}}\otimes\sigma)\circ\varphi\circ(1_{\mathrm{V}}\otimes\sigma)^{-1}$ 作用。

a) 设 u 是从 $(\mathrm{V}, w)$ 到 $(\mathrm{V}^{\prime}, w^{\prime})$ 的一个 L-同构，$\sigma$ 是 G 的一个元素；映射 $\sigma u = (1_{\mathrm{V}^{\prime}} \otimes \sigma) \circ u \circ (1_{\mathrm{V}} \otimes \sigma)^{-1}$ 是从 $(\mathrm{V}, w)$ 到 $(\mathrm{V}^{\prime}, w^{\prime})$ 的一个 L-同构，从而 $c(\sigma) = u^{-1} \circ \sigma u$ 是 $\operatorname{Aut}_{\mathrm{L}}(\mathrm{V}, w)$ 的一个元素。证明映射 $c : G \to \operatorname{Aut}_{\mathrm{L}}(\mathrm{V}, w)$ 属于 $Z^{1}(\mathrm{G}, \operatorname{Aut}_{\mathrm{L}}(\mathrm{V}, w))$，并且它的类 $\theta(\mathrm{V}^{\prime}, w^{\prime})$（在 $H^{1}(\mathrm{G}, \operatorname{Aut}_{\mathrm{L}}(\mathrm{V}, w))$ 中的）不依赖于 u 的选取。

b) 证明映射 $(\mathrm{V}^{\prime},t^{\prime})\mapsto\theta(\mathrm{V}^{\prime},t^{\prime})$ 定义了一个双射（从偶 $(\mathrm{V}^{\prime},w^{\prime})$（L-同构于 $(\mathrm{V},w)$ 的）的 K-同构类所成之集到集合 $\mathrm{H}^{1}(\mathrm{G},\mathrm{Aut}_{\mathrm{L}}(\mathrm{V},w))$ 的）。（设 c 是 $\mathrm{Z}^{1}(\mathrm{G},\mathrm{Aut}_{\mathrm{L}}(\mathrm{V},w))$ 的一个元素，由习题 5, d) 推出 $\mathrm{V}_{(\mathrm{L})}$ 的一个 L-自同构 f，使得 $c(\sigma)=f^{-1}\circ^{\sigma}f$。证明 w 在由 f 诱导的自同构下的像 $w^{\prime}$ 在 K 上是有理的，并考虑偶 $(\mathrm{V},w^{\prime}).$）

\* c) 例：集合 $\mathrm{H}^1 (\mathrm{G},\mathbf{Sp}_{2n}(\mathrm{L}))$ 只含一个元素。若 Q 是 K 上的一个二次型，则集合 $\mathrm{H}^1 (\mathrm{G},\mathbf{O}(\mathrm{Q}_{(\mathrm{L})}))$ 可与在 L 上等价于 Q 的 K 上二次型的等价类所成之集等同起来。\*

$d$ ) 设 A 是一个 K-代数，M 是 L-代数 $\mathrm{A}_{(\mathrm{L})}$ 的自同构群（赋予上面定义的 G 的作用）。$b$）中的构造定义了一个双射，从偶 $(\mathrm{B},u)$（其中 B 是一个 K-代数，而 $u$ 是从 $\mathrm{B}_{(\mathrm{L})}$ 到 $\mathrm{A}_{(\mathrm{L})}$ 的一个同构）的同构类所成之集到集合 $Z^{1}(\mathrm{G},\mathrm{M})$。逆双射把元素 $c$（属于 $Z^{1}(\mathrm{G},\mathrm{M})$）映为 $\mathrm{A}_{(\mathrm{L})}$ 中由元素 $a$（满足 $c(\sigma)(\sigma(a)) = a$，对每个 $\sigma \in \mathrm{G}$）所成的 K-子代数。

## 解答

a) 标量半线性作用固定两个来自 $K$ 的张量，故 $\sigma(u)$ 仍保张量。于是 $c(\sigma)=u^{-1}\sigma(u)$ 是自同构，且 $c(\sigma)\sigma(c(\tau))=u^{-1}\sigma\tau(u)$。若以 $ua$ 代 $u$，闭链化为 $a^{-1}c(\sigma)\sigma(a)$，属同类。目标的 $K$-同构也不改变类。

b) 给定闭链 $c$，用 $v\mapsto c(\sigma)\sigma(v)$ 扭动 $V_L$ 的半线性作用。Galois 下降给 $K$-向量空间 $V'$ 与 $V'_L\simeq V_L$。$w$ 在扭动作用下不变，故一并下降为 $w'$。有限维时，习题 5(d) 给出 $c(\sigma)=f^{-1}\sigma(f)$，所以 $\sigma(f(w))=f(c(\sigma)(w))=f(w)$，这也给出题示构造。等价闭链的调整元素给出扭动作用的同构，故下降模型同构。反过来，原 $u$ 将目标的标量作用识别为此扭动作用，恢复原模型。一般向量空间也可用有限 Galois 下降（对任意模成立，并与张量积相容）。

c) 非退化交替形式由维数唯一决定，故对应集合只有一个点。对于二次型，以同样方式下降其坐标多项式，正交群恰为保持该型的自同构，故得到所称双射；按多项式下降也适用于特征 $2$。

d) 将标量作用沿指定 $u:B_L\to A_L$ 传送到 $A_L$，记为 $c(\sigma)\sigma$，其中 $c(\sigma)=u\,\sigma(u)^{-1}$。群作用律即闭链律。反之，对 $c$ 取这些半线性代数自同构的不变量。下降给出子代数及其基变换到 $A_L$ 的指定同构。这两个构造互逆；忘掉指定同构才将闭链取共轭类。

---
