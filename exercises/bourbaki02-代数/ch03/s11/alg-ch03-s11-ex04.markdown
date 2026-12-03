## 题面

设 $\mathbf{E}$ 是 $\mathbf{A}$ 上的一个交换双代数， $m$ 是乘积 $\mathbf{E} \otimes \mathbf{E} \to \mathbf{E}$ ， $c$ 是余积 $\mathbf{E} \to \mathbf{E} \otimes \mathbf{E}$ ， $e$ 是单位元，而 $\gamma$ 是 $\mathbf{E}$ 的余单位。

(a) 证明：对于每一个交换A-代数B，该合成法则将每一个有序对

$$
(u, v) \in \operatorname{Hom} _ {\mathbf {A} - \mathrm{alg.}} (\mathbf {E}, \mathbf {B}) \times \operatorname{Hom} _ {\mathbf {A} - \mathrm{alg.}} (\mathbf {E}, \mathbf {B})
$$

对应到 A-代数同态

$$
\mathrm{E} \xrightarrow {c} \mathrm{E} \otimes \mathrm{E} \xrightarrow {u \otimes v} \mathrm{B} \otimes \mathrm{B} \xrightarrow {m _ {\mathrm{B}}} \mathrm{B}
$$

（其中 $m_{\mathbf{B}}$ 是 B 中的乘积）在 $\operatorname{Hom}_{\mathbf{A}\text{-alg.}}(\mathbf{E}, \mathbf{B})$ 上定义了一个幺半群结构。（b）为使对每个交换 A-代数 B， $\operatorname{Hom}_{\mathbf{A}\text{-alg.}}(\mathbf{E}, \mathbf{B})$ 都是一个群，必要且充分的是存在一个 A-代数同态 $i: \mathbf{E} \to \mathbf{E}$ ，使得 $i(e) = e$ ，且复合映射 $m \circ (1_{\mathbf{E}} \otimes i) \circ c$ 与 $m \circ (i \otimes 1_{\mathbf{E}}) \circ c$ 都等于映射 $x \mapsto \gamma(x)e$ 。这时称 $i$ 为 E 中的一个逆；它是从 E 到相反双代数 $E^0$ 上的一个同构。

## 解答

**(a)** 记所给运算为 $u*v$。由于 $B$ 交换，$m_B$ 保持代数结构，所以 $u*v$ 仍是代数同态。结合律由 $c$ 余结合、$m_B$ 结合得到。若 $j_B:A\to B$ 为结构映射，余单位律使 $j_B\gamma$ 成为双侧单位。

**(b)** 若这些幺半群都是群，取 $B=E$，令 $i$ 为 $\mathrm{id}_E$ 的卷积逆，便得到题述等式。反向若已有 $i$，对等式后复合任何 $u:E\to B$ 可见 $ui$ 是 $u$ 的双侧逆。两次取逆为恒等，故 $i^2=\mathrm{id}$。$\gamma$ 是它所在卷积群的单位，故 $\gamma i=\gamma$。再在 $B=E\otimes E$ 中令 $j_1(x)=x\otimes e,\ j_2(x)=e\otimes x$，则 $j_1*j_2=c$。取逆得到 $ci=(j_2i)*(j_1i)=\tau(i\otimes i)c$。所以 $i$ 反转余积并保持余单位，且 $E$ 交换使它也是到反代数的代数同构，故为所称相反双代数同构。

---
