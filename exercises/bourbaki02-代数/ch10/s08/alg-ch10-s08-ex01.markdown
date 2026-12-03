## 题面

设 $u: \mathbf{A} \to \mathbf{B}$ 是一个环同态，M 是一个 B-模。证明不等式

$$
\mathrm{dp} _ {\mathbf {A}} (\mathbf {M}) \leqslant \mathrm{dp} _ {\mathbf {B}} (\mathbf {M}) + \mathrm{dp} _ {\mathbf {A}} (\mathbf {B} _ {s}).
$$

（通过对 dpB(M) 归纳推理，或利用第 188 页习题 6 的谱序列。）

## 解答

设 $p=\operatorname{dp}_B M$ 和 $d=\operatorname{dp}_A B_s$。右端无穷时不等式成立，故设二者有限。任一投射 $B$-模 $P$ 是某个 $B^{(I)}$ 的直和项。把 $B_s$ 的长 $d$ 投射分解作任意直和，得到 $\operatorname{dp}_A P\le d$。现将 $M$ 的长 $p$ 投射 $B$-分解限制到 $A$。从最左端往右，对各短正合列 $0\to K_{i+1}\to P_i\to K_i\to0$ 使用 Ext 长正合列，得到 $\operatorname{dp}_A K_i\le\max(d,1+\operatorname{dp}_A K_{i+1})$。从 $\operatorname{dp}_A K_p\le d$ 递推即得所求。

---
