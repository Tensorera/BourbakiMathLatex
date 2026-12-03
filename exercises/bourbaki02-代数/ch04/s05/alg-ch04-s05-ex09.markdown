## 题面

（多项式律）用 E 和 F 表示交换环 k 上的两个模。所谓从 E 到 F 的多项式律，我们理解为：对每个（结合、交换且含单位元的）k-代数 L，一个映射 $\varphi_{L}$，由 $L \otimes_{k} E$ 到 $L \otimes_{k} F$ 中，满足条件：

若 L 和 R 是两个 k-代数且 f 是 L 到 R 的保单位同态，则

$$
(f \otimes 1) \circ \varphi_ {L} = \varphi_ {R} \circ (f \otimes 1).
$$

a) 设 $\varphi$ 是从 $E$ 到 $F$ 中的一个多项式律，设 $L = k[(T_i)_{i \in I}]$ 为一族未定元 $T_i$ 在 $k$ 上的多项式代数，并令 $(x_i)_{i \in I}$ 是 $E$ 的元素的一个有限支撑族。证明存在唯一的有限支撑族 $(y_\xi)_{\xi \in N^{(I)}}$ （由 $F$ 的元素组成），使得

$$
\varphi_ {L} \left(\sum_ {i} T _ {i} \otimes x _ {i}\right) = \sum_ {\xi \in N ^ {(I)}} T ^ {\xi} \otimes y _ {\xi}.
$$

证明若 $\mathbf{R}$ 是 $k$ 上的代数，则对每个族 $(a_i)_{i \in I}$ （元素取自 $\mathbf{R}$ ），我们有

$$
\varphi_ {R} \left(\sum_ {i} a _ {i} \otimes x _ {i}\right) = \sum_ {\xi \in \mathbf {N} ^ {(I)}} a ^ {\xi} \otimes y _ {\xi}.\tag{1}
$$

b) E 到 F 的多项式律的族 $(\varphi^j)_{j \in \mathbb{J}}$ 称为可和的，如果对 $k$ 上的每个代数 L 以及每个 $u \in \mathrm{L} \otimes \mathrm{E}$，族 $\varphi_L^j(u)$ 具有有限支撑。证明若 $(\varphi^j)_{j \in \mathbb{J}}$ 是 E 到 F 的多项式律的可和族，则存在唯一的从 E 到 F 的多项式律 $\varphi$，使得对每个 $k$ -代数 L 以及每个 $u \in \mathrm{L} \otimes \mathrm{E}$ 我们有 $\sum_j \varphi_L^j(u) = \varphi_L(u)$ 。这个多项式律称为诸律 $\varphi^j$ 的和，记为

$$
\sum_ {j} \varphi^ {j}.
$$

c) 设 E、F、G 为三个 k-模， $\varphi$ 为从 E 到 F 的一个多项式律， $\psi$ 为从 F 到 G 的一个多项式律。证明存在唯一的从 E 到 G 的多项式律 $\eta$，使得对每个 k-代数 L 都有 $\eta_{L} = \psi_{L} \circ \varphi_{L}$ 。律 $\eta$ 称为 $\varphi$ 与 $\psi$ 的复合，记为 $\psi \circ \varphi$ 。

d) 设 $p$ 为整数 $\geqslant 0$。多项式律 $\varphi$ （从 $E$ 到 $F$ 中）称为 $p$ 次齐次的，如果对每个代数 $L$ （在 $k$ 上）我们有 $\varphi_{L}(au) = a^{p}\varphi_{L}(u)$ （对任意 $a \in L$ 和 $u \in L \otimes E$）。证明若 $\varphi$ 是 $p$ 次齐次的，则在公式 (1) 中我们有 $y_{\xi} = 0$ （对 $|\xi| = \sum_{i} \xi(i) \neq p$）。确定所有 0 次和 1 次的齐次多项式律。

e) 使用与 c) 中相同的记号，证明若 $\varphi$ 与 $\psi$ 分别是 $p$ 次和 $q$ 次的齐次律，则 $\psi \circ \varphi$ 是 $pq$ 次的齐次律。

f) 设 $p$ 为整数 $\geqslant 0$ 。对每个交换 $k$ -代数 $L$，我们用 $\varepsilon_L$ 表示单射 $a \mapsto aT$ （从 $L$ 到多项式代数 $L[T]$ 中），并用 $\beta_L^p$ 表示 $L$ -模 $L[T]$ 到 $L$ 中的同态，它把每个元素 $\sum_k a_k T^k \in L[T]$ 对应到系数 $a_p$ 。设 $\varphi$ 是从 $E$ 到 $F$ 中的一个多项式律。证明

映射 $\varphi_{L}^{p} = (\beta_{L}^{p}\otimes \mathrm{Id}_{F})\circ \varphi_{L[T]}\circ (\varepsilon_{L}\otimes \mathrm{Id}_{E})$ 构成从 E 到 F 的一个多项式律，它是 $p$ 次齐次的。这个多项式律称为 $p$ 次齐次分量，对应于律 $\varphi$ 。证明 $\varphi$ 的齐次分量构成一个可和族，其和为 $\varphi$ 。

## 解答

**(a)** 多项式代数 $L$ 作为 $k$-模，以单项式 $T^\xi$ 为基。因此 $L\otimes_k F=\bigoplus_\xi T^\xi\otimes F$，给定的像唯一展开成有限和 $\sum_\xi T^\xi\otimes y_\xi$。对任意 $k$-代数 $R$ 和族 $(a_i)$，代入 $T_i\mapsto a_i$ 给出含幺同态 $L\to R$。用自然性作用于上述展开，便得到 (1)。

**(b)** 给定可和族，对每个 $L,u$ 定义 $\varphi_L(u)=\sum_j\varphi_L^j(u)$，这是有限和。若 $L\to R$ 为基变换，同态所诱导的线性映射与这个有限和交换，且每个分量有自然性，所以 $\varphi$ 也有自然性。所需等式逐点决定全部映射，故唯一。

**(c)** 逐点取 $\eta_L=\psi_L\circ\varphi_L$，两个自然性等式相继应用即得复合的自然性，且定义唯一。

**(d)** 在 $k[(T_i),U]$ 中，把 $\varphi(\sum_i UT_i\otimes x_i)$ 用 (a) 展开，其 $T^\xi$ 项带因子 $U^{|\xi|}$。另一方面，齐次性使同一项带因子 $U^p$。由于这些单项式在扩张后的自由模上可以逐项比较，当 $|\xi|\ne p$ 时必有 $y_\xi=0$。

若 $p=0$，取缩放因子为 $0$ 即得 $\varphi_L(u)=\varphi_L(0)$，这里零次幂始终取 $1$。由自然性，$\varphi_L(0)=1\otimes\varphi_k(0)$。故零次律就是由 $F$ 中一个元素决定的常值律。若 $p=1$，展开中只剩各 $T_i$ 的一次项。将某一 $T_i$ 取 $1$、其余取 $0$，见其系数为 $\varphi_k(x_i)$。因此

$$
\varphi_L\!\left(\sum_i a_i\otimes x_i\right)=\sum_i a_i\otimes\varphi_k(x_i).
$$

先取 $L=k$、两个系数为 $1$ 可得 $\varphi_k$ 可加，标量相容来自一次齐次性。于是一次律恰是线性映射的所有标量扩张。

**(e)** 对 $a\in L$，由两次齐次性有 $\psi_L(\varphi_L(au))=\psi_L(a^p\varphi_L(u))=a^{pq}\psi_L(\varphi_L(u))$，故复合是 $pq$ 次。

**(f)** 所定义的 $\varphi_L^p(u)$ 是 $\varphi_{L[T]}(Tu)$ 的 $T^p$ 系数。对 $L\to R$，扩张为保留变量 $T$ 的同态，各次系数提取与变换相容，所以这些映射满足自然性。对 $a\in L$，代换 $T\mapsto aT$ 是一个 $L$-代数同态。由自然性，$\varphi_{L[T]}(T(au))$ 由 $\varphi_{L[T]}(Tu)$ 作此代换得到，其 $T^p$ 系数乘以 $a^p$，故 $\varphi^p$ 为 $p$ 次齐次。对固定 $L,u$，$\varphi_{L[T]}(Tu)$ 是有限多项式，所以各次系数是可和的。代入 $T=1$，自然性给出这些系数之和为 $\varphi_L(u)$。

---
