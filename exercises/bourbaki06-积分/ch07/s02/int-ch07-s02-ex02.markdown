## 题面

设 X 和 $X'$ 是两个局部紧空间，局部紧群 H 在其中连续且适当地右作用。令 $\theta$ 为从 X 到 $X'$ 的适当连续映射，它与 H 的恒等映射相容（GT, III, §2, No. 4），并令 $\theta': X/H \to X'/H$ 为由 $\theta$ 通过取商得到的映射。设 $f'$ 是 $X'$ 上的连续函数，其支集与每个紧集的饱和集的交都是紧的。则 $f = f' \circ \theta$ 在 X 中具有相同性质，并且

$$
f ^ {b} = f ^ {\prime b} = \theta^ {\prime}
$$

（映射 $f \mapsto f^b$、$f' \mapsto f'^b$ 均相对于在 H 上选定的同一个 Haar 测度。）

## 解答

令 $S'=\operatorname{supp}f'$。$f=f'\circ\theta$ 连续且 $\operatorname{supp}f\subseteq\theta^{-1}(S')$。若 $K\subset X$ 紧，由等变性 $\theta(KH)=\theta(K)H$，故
\[
\operatorname{supp}f\cap KH
\subseteq \theta^{-1}\bigl(S'\cap\theta(K)H\bigr).
\]
右侧因 $\theta$ 真而紧；左侧闭，因为真作用的商 Hausdorff，$KH$ 是紧像 $\pi(K)$ 的逆像。因此左侧紧，得到支集条件。

对 $x\in X$，以同一个左 Haar 测度 $\beta$ 在轨道上取平均，得到
\[
f^b(\pi(x))=\int_Hf'(\theta(x)\xi)\,d\beta(\xi)
=f'^{\,b}(\pi'(\theta(x)))=(f'^{\,b}\circ\theta')(\pi(x)).
\]
所以末式应读作复合 $f^b=f'^{\,b}\circ\theta'$。

---
