## 题面

**第 6 题** ¶

设 A 是一个整环，K 是它的分式域，M 是一个 A-模。证明下列性质等价：

$(\alpha)$ M 是一个投射 A-模，且 $[\mathbf{M} \otimes_{\mathbf{A}} \mathbf{K} : \mathbf{K}]$ 是有限的。

(β) M 是有限生成投射 A-模。

$(\gamma)$ M 是有限生成的，并且对 A 的每个极大理想 m，$\mathbf{A}_{m}$ -模 $\mathbf{M}_{m}$ 是自由的。

（为证明 $(\alpha)$ 蕴含 $(\beta)$ ，利用《代数》第 II 章 § 5 第 5 节命题 9。为证明 $(\gamma)$ 蕴含 $(\alpha)$ ，首先注意 M 是无扭的，然后断言：对 A 的每个素理想 $p$ ，$M_{p}$ 是有常数秩的自由 $A_{p}$ -模。）

## 解答

**$(\alpha)\Rightarrow(\beta)$。** 将 $M$ 作为自由模 $F$ 的直因子。有限维空间 $M\otimes K$ 的基在 $F\otimes K$ 的坐标支撑之并有限，故 $M\otimes K$ 包含在一个有限秩坐标直因子 $F_0\otimes K$ 中。由于 $A$ 整且 $F$ 无挠，$M\subseteq F_0$。把 $F\to M$ 的投射限制到 $F_0$，它仍满射，所以 $M$ 有限生成。

**$(\beta)\Rightarrow(\gamma)$。** 有限生成投射模在局部环上自由。

**$(\gamma)\Rightarrow(\alpha)$。** 令 $r=\dim_K(M\otimes K)$，它有限。每个 $M_\mathfrak m$ 自由，其秩必为 $r$，因为再张量 $K$ 就得同一泛纤维。任一素理想包含于某个极大理想，进一步局部化得到 $M_\mathfrak p$ 也自由秩 $r$。固定 $\mathfrak p$，从 $M$ 选 $r$ 个元素在该处成为基；如第 5 题，有限生成性保证在某个 $D(s)$ 上有满射 $A_s^r\to M_s$。对这个开的任一点局部化，都是同秩自由模之间的满射，故为同构。于是原箭头的核为零。$M$ 在基本开覆盖上自由且常秩，故有限生成投射，从而满足 $(\alpha)$。

---
