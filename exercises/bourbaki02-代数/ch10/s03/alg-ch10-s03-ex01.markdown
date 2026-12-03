## 题面

设 $a, b$ 为 A 的两个元素，使得 $a$ （相应地， $b$ ）的左零化子是理想 $Ab$ （相应地， $Aa$ ）。证明序列

$$
\dots \longrightarrow \mathrm{A} _ {s} \xrightarrow {\delta_ {a}} \mathrm{A} _ {s} \xrightarrow {\delta_ {b}} \mathrm{A} _ {s} \xrightarrow {\delta_ {a}} \mathrm{A} _ {s} \longrightarrow \dots \longrightarrow \mathrm{A} _ {s} \xrightarrow {\delta_ {a}} \mathrm{A} _ {s} \longrightarrow \mathrm{A} / \mathrm{A} a \longrightarrow 0,
$$

其中 $\delta_{a}$ （相应地， $\delta_{b}$ ）表示右乘 $a$ （相应地， $b$ ），定义了 A-模 A/Aa 的一个自由分解。证明此构造适用于以下两种情形：

$\alpha)$ 设 $\mathbf{A}_0$ 为一个环；我们取 $\mathrm{A} = \mathrm{A}_0(\varepsilon)$ （X，第 27 页）， $a = b = \varepsilon$ 。

β）设G为有限循环群，σ为G的一个生成元，k为交换环。我们取

$$
\mathbf {A} = k ^ {(\mathbf {G})}, \quad a = 1 - e _ {\sigma}, \quad b = \sum_ {g \in \mathbf {G}} e _ {g}.
$$

## 解答

$\delta_a$ 的像、核分别为 $Aa,Ab$，$\delta_b$ 的像、核分别为 $Ab,Aa$。与商映射拼接，各处都正合，各项都是秩一自由模。

α) 在 $A_0\oplus A_0\varepsilon$ 中，$(x+y\varepsilon)\varepsilon=x\varepsilon$，故像与核同为 $A_0\varepsilon$。

β) 右乘 $1-e_\sigma$ 的核由在循环平移下不变的系数组成，恰为所有 $kb$。又任意群基向量右乘 $b$ 都得 $b$，故右乘 $b$ 的像为 $kb$，核为系数和为零的元素。后者由 $e_{\sigma^j}-1$ 张成，而 $1-e_{\sigma^j}=(1+\cdots+e_{\sigma^{j-1}})(1-e_\sigma)$，所以正是 $Aa$。

---
