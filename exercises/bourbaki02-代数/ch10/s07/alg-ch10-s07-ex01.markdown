## 题面

设 $k$ 是一个交换环，A 是一个带单位的结合 $k$ -代数，M 是一个 (A, A)-双模。A 被 M 的一个扩张是如下数据：一个带单位的结合 $k$ -代数 B 以及一个 $k$ -模的正合列

$$
(\mathcal {E}): 0 \rightarrow \mathrm{M} \stackrel {{i}} {{\rightarrow}} \mathrm{B} \stackrel {{p}} {{\rightarrow}} \mathrm{A} \rightarrow 0,
$$

其中 p 是一个代数同态，并且

$$
i (p (b) m) = b i (m) \quad \text { and } \quad i (m p (b)) = i (m) b \quad \text { for } \quad b \in \mathbf {B}, \quad m \in \mathbf {M}.
$$

两个扩张 $0 \to M \xrightarrow{i} B \xrightarrow{p} A \to 0$ $0 \to M \xrightarrow{i'} B' \xrightarrow{p'} A \to 0$ 如果存在一个代数同态，则称它们是等价的 $u: B \to B'$ 使得 $p' \circ u = p$ $u \circ i = i'$ ；同态 $u$ 则它是双射的。

a) 我们假设一个 $k$ -模的正合列 $0 \to \mathbf{M} \xrightarrow{i} \mathbf{B} \xrightarrow{p} \mathbf{A} \to 0$ 是分裂的；令 $s: \mathbf{A} \to \mathbf{B}$ 为一个 $k$ -线性映射，它是 $p$ 的一个截面。证明存在一个元素 $f \in \mathbf{C}^2(\mathbf{A}, \mathbf{M})$ （X，第 195 页，习题 26，b））使得 $s(a) s(a') - s(aa') = i(f(a, a'))$ （当 $a, a' \in \mathbf{A}$ 时）。证明 $f$ 是一个 2-上循环，且其类在 $\mathbf{H}^2(\mathbf{A}, \mathbf{M})$ 中与 $s$ 的选择无关；我们将其记为 $c(\mathcal{E})$ 。

b) 设 $\mathrm{Ex}_{k}(\mathbf{A},\mathbf{M})$ 为 A 被 M 的扩张的等价类组成的集合，这些扩张作为 k-模的扩张是平凡的。证明 c 定义了从 $\mathrm{Ex}_{k}(\mathbf{A},\mathbf{M})$ 到 $\mathrm{H}^{2}(\mathbf{A},\mathbf{M})$ 上的一个双射。

c) 设 $\mathcal{E}:0\to\mathbf{M}\stackrel{i}{\to}\mathbf{B}\stackrel{p}{\to}\mathbf{A}\to0$ 与 $\mathcal{E}':0\to\mathbf{M}\stackrel{i'}{\to}\mathbf{B}\stackrel{p'}{\to}\mathbf{A}\to0$ 为 A 被 M 的两个扩张。我们用 C 表示 $\mathbf{B}\times\mathbf{B}'$ 的由元素 $(b,b')$ 组成的子代数，这些元素满足 $p(b)=p'(b')$ ；用 c 表示 C 的由元素 $(i(m),-i'(m))$ （$m\in\mathbf{M}$）组成的理想，用 $\mathbf{B}''$ 表示代数 C/c，用 $\pi:\mathbf{C}\to\mathbf{B}''$ 表示商同态。设 $i'':\mathbf{M}\to\mathbf{B}''$ 与 $p'':\mathbf{B}''\to\mathbf{A}$ 为满足 $i''(m)=\pi((m,0))$ （$m\in\mathbf{M}$）与 $p''\pi((b,b'))=p(b)$ （$b\in\mathbf{B},b'\in\mathbf{B}'$）的同态。证明序列 $0\to\mathbf{M}\to\mathbf{B}''\to\mathbf{A}\to0$ 是 A 被 M 的一个扩张，称为 ( $\mathcal{E}$ ) 与 ( $\mathcal{E}'$ ) 的和扩张，并且这在 A 被 M 的扩张的等价类集合上定义了一个交换群法则。特别地，集合 $\mathrm{Ex}_{k}(\mathbf{A},\mathbf{M})$ 由此被赋予一个群结构，且映射 $c$ 是一个群同构。

## 解答

**a)** 因 $p$ 是代数同态，$s(a)s(b)-s(ab)$ 落入 $\ker p=i(M)$，且双线性，故唯一确定 $f(a,b)$。由扩张的两条相容关系，$i(M)^2=0$，而用 $s(a)$ 左、右乘 $i(M)$ 即是两给定作用。在乘积 $s(a)s(b)s(c)$ 的两种括号次序中代入 $f$，得到
$$
a f(b,c)-f(ab,c)+f(a,bc)-f(a,b)c=0.
$$
这就是 Hochschild 上循环条件。若 $s$ 换为 $s+i t$，新上循环是 $f+d t$，其中 $d t(a,b)=a t(b)-t(ab)+t(a)b$，故类不变。等价扩张通过同构运送截面也不改变类。

**b)** 对任意上循环 $f$，在 $A\oplus M$ 上定义
$$
(a,m)(b,n)=(ab,\; an+mb+f(a,b)).
$$
上循环条件正保证结合性。可先由 $k$-线性调整使 $f(1,a)=f(a,1)=0$，或者直接用循环等式 $f(1,a)=f(1,1)a$、$f(a,1)=a f(1,1)$ 验证单位为 $(1,-f(1,1))$。包含与投影给出题述扩张，典范截面 $(a,0)$ 的上循环是 $f$。任一分裂扩张通过 $s(a)+i(m)$ 取得此模型。若 $f'=f+d t$，映射 $(a,m)\mapsto(a,m-t(a))$ 给出从 $f$ 到 $f'$ 的等价；反过来任何等价的坐标差是这类 $t$。故为双射。

**c)** 在纤维积中，所给反对角子模是双边理想，因为两坐标中的作用只取决于公共的 $A$ 像。$p''$ 的核是 $(M\oplus M)/\{(m,-m)\}$，由和映射同构于 $M$，而 $i''(m)$ 应读为 $(i(m),0)$ 的类。由纤维积的作用公式，所得正合列为扩张。交换两因子给交换律。三重纤维积按核坐标总和为零的子模取商给出两种括号的同一个模型，得到结合律。零元是平凡平方零扩张，因它与任一扩张相加可在纤维积中用原坐标和核差恢复原扩张。逆元由将 $i$ 换为 $-i$ 得到：两相同商元素取同一提升作对角，商掉对角核后给出代数截面，故和为平凡扩张。若两扩张均有 $k$-线性截面，它们的对给和扩张一个截面，乘法差在求和后恰为 $f+f'$。因此 $\mathrm{Ex}_k$ 为子群，且 $c$ 保加法。

---
