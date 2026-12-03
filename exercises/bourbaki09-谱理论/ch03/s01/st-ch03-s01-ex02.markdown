## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

设 E 和 F 是 K 上的巴拿赫空间。我们称 $u \in \mathcal{L}(\mathrm{E};\mathrm{F})$ 是完全连续的，如果它属于 $\mathcal{L}(\mathrm{E};\mathrm{F})$ 中由有限秩线性映射组成的空间 $\mathcal{L}^{\mathrm{f}}(\mathrm{E};\mathrm{F})$ 的闭包。我们用 $\mathcal{L}^{\mathrm{c}}(\mathrm{E};\mathrm{F})$ 表示从 E 到 F 的完全连续线性映射组成的空间，并令 $\mathcal{L}^{\mathrm{c}}(\mathrm{E}) = \mathcal{L}^{\mathrm{c}}(\mathrm{E};\mathrm{E})$ 。 a) 空间 $\mathcal{L}^{\mathrm{c}}(\mathrm{E})$ 是 $\mathcal{L}(\mathrm{E})$ 的一个闭双边理想。设 $u \in \mathcal{L}(\mathrm{E};\mathrm{F})$ 。映射 $\ell \mapsto \ell \circ u$ 是从 $F'$ 到 $E'$ 的连续线性映射，记为 ${}^{t}u$ 。若 $u \in \mathcal{L}^{\mathrm{c}}(\mathrm{E};\mathrm{F})$ ，则 ${}^{t}u \in \mathcal{L}^{\mathrm{c}}(\mathrm{F}'; \mathrm{E}')$ 。

**b)** 设 J 是一个集合，$\mathrm{F} = \mathcal{C}_{0}(\mathrm{J})$ 。设 $u \in \mathcal{L}(\mathrm{E};\mathrm{F})$ 。对每个 $j \in J$，映射 $\ell_{j} \colon x \mapsto u(x)(j)$ 是 $E'$ 的一个元素。我们有 $\|u\| = \sup_{j \in J} \| \ell_{j} \|$，并且映射 $u \mapsto (\ell_{j})_{j \in J}$ 通过过渡到子空间诱导一个从 $\mathcal{L}^{\mathrm{c}}(\mathrm{E};\mathrm{F})$ 到巴拿赫空间 $\mathcal{C}_{0}(\mathrm{J};\mathrm{E}')$ 的同构。

**c)** 若 K 是局部紧的，则 $u \in \mathcal{L}(\mathrm{E}; \mathrm{F})$ 是完全连续的，当且仅当 E 的每个有界子集在 u 下的像在 F 中是相对紧的。（可将此结果与 III, p. 16 的命题 11 相比较。）

## 解答

**a)** 有限秩算子在左、右复合任意连续线性算子后仍有限秩，因此取算子范数闭包得到闭双边理想。转置满足 $\|{}^tu\|\le\|u\|$。若 $u$ 有限秩，转置的每个值只依赖于泛函在有限维 $\operatorname{ran}u$ 上的限制，故转置也有限秩；取范数极限即得断言。

**b)** 坐标泛函连续，交换两个上确界得 $\|u\|=\sup_j\|\ell_j\|$。若 $u$ 有限秩，令 $Y=\operatorname{ran}u$，选其一组基 $f_1,\ldots,f_m\in C_0(J)$。有限维赋范空间上线性坐标连续，因而 $u(x)=\sum_k a_k(x) f_k$，其中 $a_k\in E'$。于是
$$
\|\ell_j\|\le\max_k\|a_k\|\,|f_k(j)|,
$$
在有限集外趋零。取范数极限，完全连续算子仍有此性质。反之若 $\|\ell_j\|\to0$，用有限坐标投影截断 $u$，所得有限秩算子与 $u$ 的范数差为其余坐标泛函范数的上确界，可任意小。最后任一族 $(\ell_j)\in C_0(J,E')$ 都以 $x\mapsto(\ell_j(x))_j$ 给出相应算子，故所给映射为等距同构。

**c)** 若 $K$ 局部紧，有限维子空间中有界集相对紧，故有限秩算子把有界集送到相对紧集。算子范数极限仍有此性质：从有限秩近似像的有限 $\varepsilon$ 网得到极限像的有限 $2\varepsilon$ 网，再利用 $F$ 的完备性。反过来，可用习题 1 的圆范数，且局部紧非阿基米德域的值群离散，故可令 $F\simeq C_0(J)$。设单位球之像相对紧；给定 $\varepsilon>0$，取其有限 $\varepsilon$ 网。网的各点在同一有限坐标集合之外皆小于 $\varepsilon$，由超度量不等式，该像在那里也一致小于或等于 $\varepsilon$。因此有限坐标投影截断 $u$ 在算子范数下逼近 $u$，即完全连续。

---
