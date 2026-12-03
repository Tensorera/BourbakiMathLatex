## 题面

设 A, B 为两个 k-代数（结合的且含单位元）；设 M 为左 A-模，P 为右 B-模，N 为 (A, B)-双模。考虑同态

$$
\sigma : \operatorname{Hom} _ {\mathrm{B}} (\mathrm{N}, \mathrm{P}) \otimes_ {\mathrm{A}} \mathrm{M} \rightarrow \operatorname{Hom} _ {\mathrm{B}} (\operatorname{Hom} _ {\mathrm{A}} (\mathrm{M}, \mathrm{N}), \mathrm{P})
$$

使得 $\sigma(u \otimes m)(v) = u \circ v(m)$ （对 $u \in \mathrm{Hom}_{\mathbf{B}}(\mathbf{N}, \mathbf{P})$ , $v \in \mathrm{Hom}_{\mathbf{A}}(\mathbf{M}, \mathbf{N})$ , $m \in \mathbf{M}$ ）（II，第 190 页，习题 6）。a) 用投射分解代替 M，借助 $\sigma$ 定义一个 $k$ -同态

$$
\tau : \operatorname{Tor} ^ {\mathbf {A}} \left(\operatorname{Hom} _ {\mathbf {B}} (\mathrm{N}, \mathrm{P}), \mathrm{M}\right)\rightarrow \operatorname{Homgr} _ {\mathbf {B}} \left(\operatorname{Ext} _ {\mathbf {A}} (\mathrm{M}, \mathrm{N}), \mathrm{P}\right).
$$

b) 此后假设 A 是左诺特的，且 A-模 M 是有限生成的。证明若 B-模 P 是内射的， $\tau$ 是一个同构。

c) 证明存在两个谱序列 E 和 'E（X，第 175–177 页，习题 14 至 17），收敛到同一个分次 k-模，使得

$$
E _ {2} ^ {p q} = \operatorname{Tor} _ {- p} ^ {A} \left(\operatorname{Ext} _ {B} ^ {q} (N, P), M\right) \quad^ {\prime} E _ {2} ^ {p q} = \operatorname{Ext} _ {B} ^ {p} \left(\operatorname{Ext} _ {A} ^ {- q} (M, N), P\right).
$$

## 解答

**(a)** 取 $M$ 的投射分解 $L$。对每一项用题给求值得到链映射
$$
\operatorname{Hom}_B(N,P)\otimes_A L\longrightarrow
\operatorname{Hom}_B(\operatorname{Hom}_A(L,N),P),
$$
其中右侧的反变性把上链次数变回链次数。自然性保证与微分相容。闭链给出能杀掉内层上边界的映射，限制到内层上循环后下降到 $\operatorname{Ext}_A(M,N)$，而外层边界的此限制为零。这给出所需 $\tau$，比较映射表明它与分解选择无关。

**(b)** 对 $L_i=A$，求值映射为恒等的自然识别，故对有限自由模也为同构。左诺特条件下可取 $L$ 逐项有限自由，因而上面的链映射是同构。$P$ 内射时，$\operatorname{Hom}_B(-,P)$ 正合，复形同调直接成为题列的 $\operatorname{Homgr}$，故 $\tau$ 为同构。

**(c)** 取 $P$ 的内射余分解 $I$。与 (b) 同样，双复形兼有两种描述：
$$
\operatorname{Hom}_B(N,I^j)\otimes_A L_i
\simeq\operatorname{Hom}_B(\operatorname{Hom}_A(L_i,N),I^j).
$$
两次取同调的不同顺序分别给出所写两张第二页；总上次数是 $j-i$。若 $L$ 或 $I$ 有限长，各总次数的过滤有限，所以收敛到同一个全上同调。

题设在两者均可无界时断言公共极限，有反例。取有限域 $k$、$A=B=k[\varepsilon]/(\varepsilon^2)$、$N=A$、$P=M=k$。左、右模 $A$ 都内射：取 $\varepsilon$ 的系数给出非退化配对 $A\times A\to k$，从而 $A\simeq\operatorname{Hom}_k(A,k)$，后者内射。因 $N$ 右自由且左内射，两张第二页分别只有 $q=0$ 一行，剩下的项分别是 $\operatorname{Tor}_{-p}^A(k,k)$ 和 $\operatorname{Ext}_A^p(k,k)$。用每个正微分为乘以 $\varepsilon$ 的分解计算，它们对合法的所有次数都是 $k$。因此两张谱序列均坍缩，但前者在负总次数非零、后者在这些次数处处为零，不能收敛到同一个分次模。

---
