## 题面

**第 5 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

假设 g 是半单的。令 a 为 g 的一个子代数，它在 g 中约化、与 g 同秩，且含有 g 的一个主 $sl_{2}$ 三元组。证明 $a = g$。

## 解答

设 $(x,h,y)$ 为所含主三元组。$h$ 在 $\mathfrak g$ 中正则半单，而在约化的 $\mathfrak a$ 中也半单。可在 $\mathfrak a$ 中取 Cartan 子代数包含 $h$（第 VII 章 §2 命题 10 应用于 $kh$），它中心化 $h$，且维数为 $\operatorname{rk}\mathfrak a=\operatorname{rk}\mathfrak g$。因此它就是 $h$ 在 $\mathfrak g$ 中的整个中心化子 $\mathfrak h$。故 $\mathfrak a\supseteq\mathfrak h$。

扩到代数闭包，取相对于 $\mathfrak h$ 的简单根基使 $h$ 位于正室闭包中。由主性及本节命题 5、7，每个简单根 $\alpha$ 有 $\alpha(h)=2$。命题 8 表明 $x$ 在各正简单根空间上的分量均非零，$y$ 在各负简单根空间上的分量也均非零（由 $[x,y]=-h$ 同时可见）。而 $\mathfrak a$ 受 $\mathfrak h$ 作用稳定，故含各个分量，因而含全部正负简单根空间。它们生成 $\mathfrak g$，所以扩域后相等，下降即得 $\mathfrak a=\mathfrak g$。

---
