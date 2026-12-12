## 题面

**第 4 题**

设 A 为 Dedekind 整环，K 为其分式域。若 L 是 K 的子域，且 A 对 $A \cap L$ 为整，则 $A \cap L$ 是 Dedekind 整环（先证明 $A \cap L$ 是 Krull 整环，然后使用第五章 §2 第 1 节定理 1 证明 $A \cap L$ 中每个素理想都是极大理想）。

## 解答

令 $B=A\cap L$。Krull 环与分式域的子域取交仍是 Krull 环，故 $B$ 是 Krull 环。若 $\mathfrak p\subset B$ 为非零素理想，由 $A/B$ 整可取位于其上的素理想 $\mathfrak q\subset A$。它非零，故在 Dedekind 环 $A$ 中极大。整扩张的极大理想收缩为极大理想，故 $\mathfrak p$ 极大。因此 $B$ 是维数至多一的 Krull 环，亦即 Dedekind 环（域情形也包括）。

---
