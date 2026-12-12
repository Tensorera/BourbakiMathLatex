## 题面

**第 7 题**

设 A 是 Noether 环，M 是有限生成 A-模，$\mathfrak{a} = \text{Ann}(M)$ 。

**(a)** 证明：若 $\mathfrak{a}$ 是素的，则 $\mathfrak{a}$ 是 $\operatorname{Ass}(\mathbf{M})$ 的最小元。（注意 $\mathfrak{a} = \bigcap_{\mathfrak{p} \in \operatorname{Ass}(\mathbf{M})} \mathfrak{p}$ 。）

**(b)** 证明伴随于 A/a 的每个素理想都伴随于 M。（注意若 p 是 A 的素理想，且是元素 $\alpha \in A$ 在 A/a 中的类的零化子，则 $\mathfrak{p} = \operatorname{Ann}(\alpha\mathbf{M})$ ，然后用 (a)。）

**(c)** 设 $p, q$ 是 $A$ 的两个不同的素理想，满足 $p \subset q$ 。证明：若 $M = (A/p) \oplus (A/q)$ ，则 $\operatorname{Ass}(A/a) \neq \operatorname{Ass}(M)$ 。

## 解答

**(a)** 任一 $\operatorname{Ass}(M)$ 中的素理想包含 $\operatorname{Ann}(M)=\mathfrak a$。又有限生成性给 $\operatorname{Supp}M=V(\mathfrak a)$，其中 $\mathfrak a$ 本身为最小点；按第 3 目命题 7 的推论，该点也属于 $\operatorname{Ass}(M)$，故是其最小元。

**(b)** 若 $\mathfrak p=\operatorname{Ann}(\alpha+\mathfrak a)$，则 $\mathfrak p=\{r:r\alpha M=0\}=\operatorname{Ann}(\alpha M)$。对有限生成子模 $\alpha M$ 用 (a)，它的伴随素理想 $\mathfrak p$ 也伴随于 $M$。

**(c)** 此时 $\operatorname{Ann}(M)=\mathfrak p\cap\mathfrak q=\mathfrak p$，故 $\operatorname{Ass}(A/\mathfrak a)=\{\mathfrak p\}$；直和 $M$ 的伴随素理想为 $\{\mathfrak p,\mathfrak q\}$，两者不同。

---
