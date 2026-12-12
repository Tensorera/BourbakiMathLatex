## 题面

**第 1 题**

设 K 是一个有单位元的交换环，设 E 是一个 A-模，并设 $E^{*}$ 是它的对偶。用 $\varphi$ 表示从 $E \otimes E^{*}$ 到 End(E) 的典范同态。

**a)** $\operatorname{End}(\mathbf{E})$ 中任何形如下式且异于 1 的元素

$$
s _ {x, y ^ {*}} = 1 - \varphi (x \otimes y ^ {*}),
$$

其中 $x \in E$，$y^{*} \in E^{*}$，称为 E 中的一个伪反射。这样的元素 s 称为反射，如果可以选取 x 与 $y^{*}$ 使得 $\langle x, y^{*} \rangle = 2$；证明此时有 $s^{2} = 1$ 且 $s(x) = -x$。

**b)** 设 $x \in \mathbf{E}$，$y^{*} \in \mathbf{E}^{*}$ 满足 $\langle x, y^{*} \rangle = 1$。证明 $\mathbf{E}$ 是子模 $Kx$（由 $x$ 生成）与正交补 $H$（$y^{*}$ 的正交补）的直和。证明 $Kx$ 是以 $x$ 为基的自由模，且 $s = s_{2x,y^*}$ 在 $H$ 上等于 1，在 $Kx$ 上等于 -1。

## 解答

a) 以 \(T(v)=\langle v,y^*\rangle x\) 记秩一算子，则 \(T^2=\langle x,y^*\rangle T\)。当配对为 \(2\) 时，\((1-T)^2=1-2T+T^2=1\)，且 \((1-T)x=(1-2)x=-x\)。

b) 有唯一分解 \(v=\langle v,y^*\rangle x+(v-\langle v,y^*\rangle x)\)，后项属于 \(H=\ker y^*\)。唯一性来自 \(\langle x,y^*\rangle=1\)，它也保证 \(a x=0\Rightarrow a=0\)，故 \(Kx\) 以 \(x\) 为自由基。算子 \(s=1-2T\) 在 \(H\) 恒等，在 \(Kx\) 为负恒等。若 \(2=0\) 于 \(K\)，则它等于恒等，因此按 a) 的定义不称为伪反射，所给作用公式仍成立。

---
