## 题面

**第 11 题** ¶

令 A 为整环，K 为其分式域。令 $(0) \subset \mathfrak{p}_1 \subset \ldots \subset \mathfrak{p}_h$ 为 A 的一条素理想链。证明存在 K 的赋值环 V 以及 V 的一条素理想链 $(0) \subset \mathfrak{q}_1 \subset \ldots \subset \mathfrak{q}_h$，使得 $\mathfrak{q}_i \cap A = \mathfrak{p}_i$。（对 $h$ 作归纳，化归到 A 为局部环的情形；当 $h = 1$ 时使用 VI, § 1 的习题 7。）

## 解答

对链长 $h$ 归纳。$h=0$ 时可取 $V=K$。$h\ge1$ 时，取一个支配 $A_{\mathfrak p_1}$ 的 $K$ 的赋值环 $W$（第 VI 章 §1 的支配赋值环定理）。记其剩余域为 $L$，则 $\mathfrak m_W\cap A=\mathfrak p_1$，并且 $L$ 包含 $\operatorname{Frac}(A/\mathfrak p_1)$。对 $A/\mathfrak p_1$ 应用归纳假设，得其分式域上的一个赋值环 $U_0$，其素链实现 $\mathfrak p_1/\mathfrak p_1,\ldots,\mathfrak p_h/\mathfrak p_1$。将这个赋值延拓到 $L$，记赋值环为 $U$。$U$ 忠实平坦于 $U_0$：赋值环上无挠模平坦，而从 $U_0$ 到 $U$ 的包含是局部同态。故由平坦态射的躺上和降链，归纳所得素链可提升到 $U$ 中，且各项仍严格（零项可取 $0$）。

将两个赋值复合，即取
$$
V=\{x\in W:\bar x\in U\}.
$$
这是 $K$ 的赋值环：$x$ 若不在 $W$，则 $x^{-1}\in\mathfrak m_W\subset V$；若在 $W^\times$，则在剩余域中由 $U$ 对它或其逆作出选择。$A$ 的像模 $\mathfrak m_W$ 属于 $A/\mathfrak p_1\subset U$，故 $A\subset V$。在 $V$ 中，$\mathfrak m_W$ 是非零素理想，$V/\mathfrak m_W=U$。先取 $(0)\subsetneq\mathfrak m_W$，再取 $U$ 中已选素链的逆像，便得到所需链。

---
