## 题面

在 Hausdorff 局部凸空间 $\mathbf{E}$ 中，设 $\mathbf{A}$ 是完备凸集，$\mathbf{B}$ 是预紧闭凸集，满足 $\mathbf{A} \cap \mathbf{B} = \varnothing$。证明：存在一个把 A 与 B 分离的闭超平面（在完备化 $\hat{\mathbf{E}}$ 中论证）。考察 A 为有限维的情形。

## 解答

把 $E$ 嵌入 Hausdorff 局部凸完备化 $\widehat E$。$A$ 作为完备子集在其中闭；$B$ 的闭包 $\widehat B$ 因预紧而紧且凸。二者不交，因为 $A\subset E$ 且 $\widehat B\cap E=B$（$B$ 在 $E$ 中闭）。和集 $A-\widehat B$ 闭且凸：闭集加紧集仍闭；它不含零。将零与其作严格分离，得连续线性型使其在差集上有严格正下界。限制回 $E$ 即得严格分离 $A,B$ 的闭超平面，限制不为零因为两集合的函数值之间有正间隙。若 $A$ 位于有限维仿射流形中，$A$ 的相对闭性已保证完备，故同样适用。

---
