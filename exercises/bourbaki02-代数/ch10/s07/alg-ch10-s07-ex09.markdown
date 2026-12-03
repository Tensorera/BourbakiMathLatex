## 题面

我们假设环 A 是交换的。设 B、C 为两个结合的、含单位元的 A-代数；我们用 $m_{\mathbf{B}}: \mathbf{B} \otimes_{\mathbf{A}} \mathbf{B} \to \mathbf{B}$ 表示 B 的乘法，用 $m_{\mathbf{C}}$ 表示 C 的乘法。

a) 证明同态

$$
\operatorname{Tor} \left(m _ {\mathrm{B}}, m _ {\mathrm{C}}\right) \circ \top : \operatorname{Tor} ^ {\mathrm{A}} (\mathrm{B}, \mathrm{C}) \otimes_ {\mathrm{A}} \operatorname{Tor} ^ {\mathrm{A}} (\mathrm{B}, \mathrm{C}) \rightarrow \operatorname{Tor} ^ {\mathrm{A}} (\mathrm{B}, \mathrm{C})
$$

（参见习题 7）在 Tor $^{A}$ (B, C) 上定义一个分次 A-代数的结构，结合且有单位。b) 设 S 是一个微分分次 A-代数，并且 $p : S_{0} \to B$ 是 A-代数的一个同态，使得 (S, p) 是 B 的一个自由分解（参见 X，第 183 页，习题 18）。证明这个同构

$$
\psi (\mathbf {S}, \mathbf {C}): \operatorname{Tor} ^ {\mathbf {A}} (\mathbf {B}, \mathbf {C}) \rightarrow \mathbf {H} (\mathbf {S} \otimes_ {\mathbf {A}} \mathbf {C})
$$

是 A-代数的同构，如果把 H(S ⊗A C) 赋予由 S ⊗A C 的微分分次代数结构导出的代数结构（X，第 183 页，习题 18，b) 和 c)）。

c) 若 A-代数 B 和 C 是交换的，证明分次代数 Tor $^{A}$ (B, C) 是交错的（参见 X，第 183 页，习题 19）。

## 解答

**a)** 习题 7 的外积与两模变元的映射自然相容，也满足结合律。对三个张量因子先外积再施 $m_B,m_C$，两种括号的差别只在 $B,C$ 两乘法的括号次序，故结合。单位是 $\operatorname{Tor}_0^A(B,C)=B\otimes_A C$ 中的 $1_B\otimes1_C$：外积与单位映射自然相容，并在与 $A$ 的零度单位外积时经 $-\otimes_A A\simeq-$ 还原恒等。次数按同调次数相加，得分次代数。

**b)** 在第一变元用 $S$ 作自由分解。总复形的乘法 $S\otimes S\to S$ 是链映射并提升 $m_B$，由微分分次乘法律的定义可见。第二变元施 $m_C$。因此 a) 的乘积由
$$
(s\otimes c)(s'\otimes c')=ss'\otimes cc'
$$
诱导，恰是所给微分分次代数乘法，故规范同调同构保乘。

**c)** 对交换 $B$，可取第 183 页习题 19 的交错微分分次自由代数分解；它用逐次添自由生成元来杀死增广核及各正次循环，奇次生成元用外代数、偶次生成元用相应自由分次构造。若 $C$ 交换且在零度，则张量后乘法仍按次数带 Koszul 交换符号，且奇次元素平方为零。这些恒等式在同调中保持，再由 b) 得题述交错性。

---
