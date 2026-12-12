## 题面

**第 4 题**

第 4 节的约定除非另有说明均有效。

令 g 为幂零李代数。

**(a)** $\mathfrak{g}$的每个子代数都是次不变的。（使用命题 3。）

**(b)** 令$\mathfrak{b}$为$\mathfrak{g}$的向量子空间，满足$\mathfrak{b} + \mathcal{D}\mathfrak{g} = \mathfrak{g}$。证明$\mathfrak{g}$的子代数由$\mathfrak{b}$生成，且等于$\mathfrak{g}$。（对该子代数应用 (a)，从而将问题化为$\mathfrak{b}$是$\mathfrak{g}$的理想的情形，并使用 § 1 的命题 4。）推出$\mathfrak{g}$的最少生成元数为$\dim \mathfrak{g}/\mathcal{D}\mathfrak{g}$。

## 解答

**(a)** 对真子代数 $\mathfrak b$，取使得 $\mathcal C_i\mathfrak g\not\subseteq\mathfrak b$ 的最小 $i$。存在这样的 $i$ 因为上中心列终于 $\mathfrak g$。取 $x\in\mathcal C_i\mathfrak g\setminus\mathfrak b$，有 $[x,\mathfrak b]\subseteq\mathcal C_{i-1}\mathfrak g\subseteq\mathfrak b$，故 $\mathfrak b$ 是真包含它的子代数 $\mathfrak b+Kx$ 的理想。重复即可得到整条次不变链。

**(b)** 令 $\mathfrak h$ 为 $\mathfrak b$ 生成的子代数。若它真包含于 $\mathfrak g$，由（a）有真理想 $\mathfrak m$ 包含 $\mathfrak h$，例如次不变链删去重复项后紧接 $\mathfrak g$ 的下一项。于是 $\mathfrak g/\mathfrak m$ 等于自己的导出代数，且作为幂零代数的商仍幂零，故必为零，矛盾。因此 $\mathfrak b$ 生成 $\mathfrak g$。任一生成集的像张成交换化，给出生成元数下界；取交换化一组基的任意提升，根据所证结论即达此下界。

---
