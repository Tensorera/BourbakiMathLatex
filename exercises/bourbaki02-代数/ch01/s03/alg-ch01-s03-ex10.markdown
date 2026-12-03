## 题面

设 E 是一个交换幺半群，其律以加法记法书写，其单位元记为 0。设 $\top$ 是 E 上的一个关于加法分配的内律，且满足 $0 \top x = x \top 0 = 0$ （对所有 $x \in \mathbb{E}$ ）。设 S 是 E 的一个在加法下及在由 $\top$ 导出的每个外律下都稳定的子集；令 $\overline{\mathbb{E}}$ 表示 E 关于 S 的加法差幺半群， $\varepsilon$ 为 E 到 $\overline{\mathbb{E}}$ 中的典范同态。则在 $\overline{\mathbb{E}}$ 上存在一种且仅一种律 $\overline{\top}$ ，它关于加法是分配的，且使得 $\varepsilon$ 对律 $\top$ 与 $\overline{\top}$ 是同态。若律 $\top$ 是结合的（相应地，交换的），则律 $\overline{\top}$ 亦然。

## 解答

记 $\overline E$ 的运算仍为加法，令 $S'=S\cup\{0\}$，这是 $S$ 生成的加法子幺半群。差幺半群的每个元素都可写成 $\varepsilon(a)-\varepsilon(s)$，其中 $a\in E,s\in S'$；减号表示对加法可逆元的相加。使用差幺半群的泛性质：从 $E$ 出发的加法幺半群同态，若将 $S'$ 送到加法可逆元，则唯一地经 $\varepsilon$ 延拓到 $\overline E$。

先固定 $b\in E$。映射 $a\mapsto\varepsilon(a\top b)$ 保持加法和零元。因为 $S'$ 在各个外律下稳定，它把 $S'$ 送到 $\varepsilon(S')$，故唯一延拓为加法幺半群同态 $F_b\colon\overline E\to\overline E$。对 $b,b'\in E$，$F_{b+b'}$ 与 $F_b+F_{b'}$ 在所有 $\varepsilon(a)$ 上一致，由唯一性知二者相等。同理 $F_0$ 是零映射。因此对每个 $\alpha\in\overline E$，映射 $b\mapsto F_b(\alpha)$ 保持加法和零元。若 $b\in S'$ 且 $\alpha=\varepsilon(a)-\varepsilon(s)$，则
$$
F_b(\alpha)=\varepsilon(a\top b)-\varepsilon(s\top b).
$$
这里 $a\top b,s\top b\in S'$，所以该差在加法下可逆。再次应用泛性质，将 $b\mapsto F_b(\alpha)$ 唯一延拓到 $\overline E$，记其在 $\beta$ 处的值为 $\alpha\mathbin{\overline\top}\beta$。

构造保证了第二变元的加性与零值。对固定的 $\alpha,\alpha'$，两个关于 $\beta$ 的加法幺半群同态
$$
\beta\longmapsto(\alpha+\alpha')\mathbin{\overline\top}\beta,\qquad
\beta\longmapsto(\alpha\mathbin{\overline\top}\beta)+(\alpha'\mathbin{\overline\top}\beta)
$$
在 $\beta=\varepsilon(b)$ 处一致，因为 $F_b$ 是加法同态。由唯一性，它们处处一致。同样，$0\mathbin{\overline\top}\beta=0$。在两个变元都取 $\varepsilon$ 的像时，运算恰为 $\varepsilon(a\top b)$，所以 $\varepsilon$ 是所需同态。

反过来，任一所求运算即使只假定分配律，也必吸收零。若 $\alpha+\varepsilon(s)=\varepsilon(a)$，在等式两边用该运算右乘零。由于 $\alpha+\varepsilon(s)$ 和 $\varepsilon(s)$ 都是 $\varepsilon$ 的像，分配律给出 $\alpha\mathbin{\overline\top}0+0=0$，即 $\alpha\mathbin{\overline\top}0=0$。左乘零同理。因此每个偏映射都是加法幺半群同态。由泛性质逐个延拓第一、第二变元就能唯一确定它，证明了唯一性。

交换律的两边都是分别保持加法和零元的二元映射。结合律的两边都是分别保持加法和零元的三元映射。若 $E$ 满足相应的律，则两边在每个变元都属于 $\varepsilon(E)$ 时相等；逐个变元应用延拓唯一性，就得到它们在整个 $\overline E$ 上相等。

---
