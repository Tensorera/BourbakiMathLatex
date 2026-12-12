## 题面

**第 12 题**

第 6 节的约定除非另有说明均有效。

设 g 为李代数，r 为其根基，D 为 g 的一个导子。

**(a)** 若 $\mathrm{D}(\mathfrak{r}) = \{0\} $，则 D 是内导子。（设 c 为 r 在 g 中的中心化子。g 的伴随表示定义了 $x^{*} \mapsto \rho(x^{*})$，即 $g^{*} = g/r$ 在 c 上的一个表示。另一方面，$[\mathrm{D}(\mathfrak{g}), \mathfrak{r}] \subset \mathrm{D}([\mathfrak{g}, \mathfrak{r}]) + [\mathfrak{g}, \mathrm{D}(\mathfrak{r})] = \{0\}$，因而 $\mathrm{D}(\mathfrak{g}) \subset c$，于是 D 定义了一个线性映射 $D^{*}: g^{*} \to c$。证明

$$
\mathrm{D} ^ {*} ([ x ^ {*}, y ^ {*} ]) = \rho (x ^ {*}) \mathrm{D} ^ {*} y ^ {*} - \rho (y ^ {*}) \mathrm{D} ^ {*} x ^ {*}
$$

对一切 $x^{*}, y^{*}$ ∈ $\mathfrak{g}^{*}$ 成立。由此推出存在 $a \in \mathfrak{c}$，使得 $D^{*}x^{*} = \rho(x^{*})a$ 对一切 $x^{*} \in \mathfrak{g}^{*}$ 成立（参见~第 2 号，注 2），从而 $Dx = [x, a]$ 对一切 $x \in \mathfrak{g}$ 成立。）

**(b)** 若 D 在 r 上与 g 的某个内导子重合，则 D 是内导子。（应用 (a)。）

## 解答

**(a)** 令 $C=Z_{\mathfrak g}(\mathfrak r)$。它在伴随作用下稳定，且 $\mathfrak r$ 在它上面的作用为零，所以成为半单代数 $\mathfrak q=\mathfrak g/\mathfrak r$ 的模。若 $D|_{\mathfrak r}=0$，则对 $w\in\mathfrak r$，$[Dx,w]=D[x,w]-[x,Dw]=0$，故 $Dx\in C$。于是 $D$ 下降为 $D^*:\mathfrak q\to C$。导子条件给
$$
D^*([\bar x,\bar y])=\bar x\cdot D^*(\bar y)-\bar y\cdot D^*(\bar x).
$$
由第 1 题（b），该一次上循环为余边界，存在 $a\in C$ 使 $D^*(\bar x)=\bar x\cdot a=[x,a]$。因此 $D=-\operatorname{ad}a$。

**(b)** 从 $D$ 减去在 $\mathfrak r$ 上与它重合的内导子，对差应用（a）。

---
