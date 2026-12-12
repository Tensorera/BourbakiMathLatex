## 题面

**第 8 题**

证明若赋值环 A 是强 Lasker 环（第四章 § 2 习题 28），则 A 是域或离散赋值环（使用第四章 § 2 习题 29）。

## 解答

设 $A$ 非域，其极大理想 $\mathfrak m\ne0$。由第 IV 章 §2 练习 29(d)，强 Lasker 环中 $\bigcap_n\mathfrak m^n$ 由满足 $x\in x\mathfrak m$ 的元素组成。在局部整环中该条件只可能给 $x=0$，因为 $x=xy$、$y\in\mathfrak m$ 时 $1-y$ 可逆。因此 $\bigcap_n\mathfrak m^n=0$。若值群没有最小正元，则对任一正值 $\alpha$ 可取 $0<\beta<\alpha$，把相应的 $x$ 分为两个正值因子，得 $\mathfrak m^2=\mathfrak m$，与零交矛盾。故有最小正元 $\gamma$，其代表 $t$ 生成 $\mathfrak m$。若有正值 $\alpha$ 大于等于所有 $n\gamma$，有此值的非零元就在所有 $\mathfrak m^n$ 中，又矛盾。因此每个非负值 $\alpha$ 介于某两个相邻倍数 $n\gamma,(n+1)\gamma$ 间；由最小正元性，$\alpha=n\gamma$。于是值群为 $\mathbb Z\gamma$，$A$ 是离散赋值环。

---
