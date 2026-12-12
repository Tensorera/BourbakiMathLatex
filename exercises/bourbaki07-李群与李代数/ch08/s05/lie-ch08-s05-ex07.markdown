## 题面

**第 7 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

假设 g 是可分裂的。令 $\mathrm{B}(\mathfrak{g})$ 为 g 的典则嘉当子代数的典则基（第3节，注2）。若 $s \in \mathrm{Aut}(\mathfrak{g})$，则 s 在 $\mathrm{B}(\mathfrak{g})$ 上诱导一个置换；以 $\operatorname{sgn}(s)$ 表示该置换的符号。证明 s 在 $\bigwedge^{n} g$（其中 $n = \dim g$）上的作用为

$$
x \mapsto \operatorname{sgn} (s). x.
$$

## 解答

内型自同构的行列式为一。可扩到代数闭包看，因为 $\operatorname{Aut}_0$ 为连通代数群且保持 Killing 型，行列式只能取 $\pm1$，故恒一。因此只须计算保持带标架 Cartan 的图自同构代表。在 Cartan 上，它置换简单余根基，行列式是题给符号。正根空间之和与负根空间之和在 Killing 型下互为对偶，这两个空间均保持，故其行列式互逆、总贡献一。于是全空间上的行列式等于典范简单基置换的符号，正是顶外幂上的伸缩。

---
