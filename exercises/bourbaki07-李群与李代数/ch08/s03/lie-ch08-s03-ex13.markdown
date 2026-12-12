## 题面

**第 13 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

设 p 和 q 是半单李代数 a 的两个抛物子代数，且 n 是 p 的幂零根基。证明 $\mathfrak{m} = (\mathfrak{p} \cap \mathfrak{q}) + \mathfrak{n}$ 是 a 的抛物子代数。（归约到 a 分裂且 q 为 Borel 子代数的情形；选择包含于 $p \cap q$ 中的嘉当子代数 h，并确定相应根系的子集 P，使 $m = h + g^{P}$。）

## 解答

标量扩到代数闭域，交与幂零根基保持。可将 $\mathfrak q$ 换成其中一个 Borel；所得较小子代数若抛物，原 $\mathfrak m$ 也抛物。由习题 5(b) 或命题 10，取 $\mathfrak p$ 与这 Borel 的公共 Cartan。设 Borel 的正根系为 $R_+$，$\mathfrak p$ 的根集为 $P$，Levi 根为 $L=P\cap(-P)$，幂零根集为 $U=P\setminus(-P)$。于是 $\mathfrak m$ 的根集为
$$
(L\cap R_+)\ \cup\ U .
$$
这是闭集，因为 $\mathfrak p\cap\mathfrak q+\mathfrak n$ 是子代数（$\mathfrak n$ 是 $\mathfrak p$ 的理想）。对每对相反根，它恰取一个：Levi 内由 $R_+$ 决定，外部由 $U$ 决定。故这是正根系，所得为 Borel；原代数至少含之，故抛物。由定义，结论下降到 $k$。

---
