## 题面

**第 10 题**

**(a)** 给出一个 Z-模 M 的例子，使 $\operatorname{Ass}(\operatorname{Hom}_{\mathbf{Z}}(\mathbf{M}, \mathbf{M}))$ 不含于 $\operatorname{Supp}(\mathbf{M})$ （参见第 II 章，§ 4，习题 24 (c)）。

**(b)** 给出 Z-模 E、F 的例子，使得

$$
\operatorname{Ass} \left(\operatorname{Hom} _ {\mathbf {Z}} (\mathrm{E}, \mathrm{F})\right) = \varnothing ,
$$

但 $\operatorname{Ass}(\mathbf{F}) \cap \operatorname{Supp}(\mathbf{E}) \neq \varnothing$ （取 $\mathbf{F} = \mathbf{Z}$ ）。

## 解答

**(a)** 取 $M=\bigoplus_{\ell\ \mathrm{素数}}\mathbb Z/\ell\mathbb Z$。$M$ 为挠模，故 $M_{(0)}=0$；但其恒等同态在 $\operatorname{Hom}_{\mathbb Z}(M,M)$ 中的零化子为 $0$，因为没有非零整数被所有素数整除。因此 $0$ 是 Hom 的伴随素理想，却不在 $M$ 的支撑中。

**(b)** 取 $E=\mathbb Q,F=\mathbb Z$。任一 $\mathbb Q\to\mathbb Z$ 的同态像中的元素都能被任意正整数整除，故像为零，Hom 的伴随素理想集合为空。但 $0$ 是 $\mathbb Z$ 的伴随素理想，且 $\mathbb Q_{(0)}\ne0$。

---
