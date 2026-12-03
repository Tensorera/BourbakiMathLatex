## 题面

**第 17 题**

(*) 设 A 是一个环（不必交换），$\mathcal{F}$ 是 A 的左理想的一个拓扑化集（习题 16）。

**(a)** （左）A-模 M 称为 F-可忽略的，如果 M 的每个元素的零化子都属于 F。若 M 是 F-可忽略的，则它的每个子模和每个商模也是 F-可忽略的。若 M 与 N 是两个 F-可忽略的 A-模，则 $M \oplus N$ 是 F-可忽略的。为使 $A_{s}/m$ 是 F-可忽略的，充分必要条件是 $m \in F$ 。若 $(0) \in F$ ，则每个 A-模都是 F-可忽略的；若 F 只由单个左理想 $A_{s}$ 组成，则每个 F-可忽略的 A-模都化为 0。

**(b)** 对每个 A-模 M，存在 M 的一个最大的 F-可忽略子模，记作 FM。对每个 A-模同态 $u: M \to N$ ，有 $u(\mathcal{F}M) \subset \mathcal{F}N$ ；用 Fu 表示从 FM 到 FN 的、图象与 $u|FM$ 的图象重合的那个映射。若

$$
0 \longrightarrow \mathrm{M} \stackrel {u} {\longrightarrow} \mathrm{N} \stackrel {v} {\longrightarrow} \mathrm{P}
$$

是 A-模的一个正合列，则序列

$$
0 \longrightarrow \mathcal {F} M \stackrel {\mathcal {F} _ {u}} {\longrightarrow} \mathcal {F} N \stackrel {\mathcal {F} _ {v}} {\longrightarrow} \mathcal {F} P
$$

是正合的。证明 $FA_{s}$ 是 A 的一个双边理想。

**(c)** 设 $\mathfrak{m}$ 、$\mathfrak{n}$ 是 $\mathcal{F}$ 的两个元素且 $\mathfrak{m} \subset \mathfrak{n}$ ；对每个左 A-模 $\mathbf{M}$ ，典范单射 $j \colon \mathfrak{m} \to \mathfrak{n}$ 定义一个交换群同态

$$
u _ {m, n} = \operatorname{Hom} _ {A} (j, 1 _ {M}): \operatorname{Hom} _ {A} (n, M) \rightarrow \operatorname{Hom} _ {A} (m, M).
$$

若 $\mathcal{F}$ 按关系 $\supset$ 排序，则诸 $u_{m,n}$ 定义一个交换群的正向系，其正向极限记作 $\mathrm{M}_{(\mathcal{F})}$ 。诸映射 $u_{m,A_s}$ 构成一个正向系，其正向极限是一个从 $\mathrm{M} = \mathrm{Hom}_{\mathrm{A}}(\mathrm{A}_s,\mathrm{M})$ 到 $\mathrm{M}_{(\mathcal{F})}$ 的映射（称为典范映射）。类似地，若 $v: \mathrm{M} \to \mathrm{N}$ 是一个左 A-模同态，则诸 $v_m = \mathrm{Hom}_{\mathrm{A}}(1,v): \mathrm{Hom}_{\mathrm{A}}(\mathfrak{m},\mathrm{M}) \to \mathrm{Hom}_{\mathrm{A}}(\mathfrak{m},\mathrm{N})$ 构成一个正向系，其正向极限是一个交换群同态

$$
v _ {(\mathcal {F})} \colon \mathrm{M} _ {(\mathcal {F})} \rightarrow \mathrm{N} _ {(\mathcal {F})}.
$$

若 $0 \to \mathbf{M} \xrightarrow{v} \mathbf{N} \xrightarrow{w} \mathbf{P}$ 是 A-模的一个正合列，则序列

$$
0 \longrightarrow \mathrm{M} _ {(\mathcal {F})} \stackrel {v (\mathcal {F})} {\longrightarrow} \mathrm{N} _ {(\mathcal {F})} \stackrel {w (\mathcal {F})} {\longrightarrow} \mathrm{P} _ {(\mathcal {F})}
$$

是正合的。

## 解答

---
