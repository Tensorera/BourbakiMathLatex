## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

设 $u$ 与 $v$ 是 E 的具有闭像的自同态。若 $u + v$ 也具有闭像，我们令 $u: v = u \circ (u + v)^{\dagger} \circ v$ ，其中 $(u + v)^{\dagger}$ 是 $u + v$ 的穆尔–彭罗斯伪逆。

**a)** 证明 $u:v$ 是自伴的。

**b)** 我们有 $u:v=v:u$ 且 $\operatorname{Im}(u:v)=\operatorname{Im}(u)\cap\operatorname{Im}(v)$ 。

**c)** 假设 u 与 v 是正交投影算子。证明 2u : v 是以 $\operatorname{Im}(u) \cap \operatorname{Im}(v)$ 为像的正交投影算子。

## 解答

一般闭像算子的断言需要补充正性。a) 取 $u=1,v=i1$，则 $u:v=(1+i)1/2$ 非自伴。b) 若 $u=1,v=-1$，平行和为零，实际像的交却是全空间。交换律本身也可失效：取二维的 $w=\operatorname{diag}(1,0)$、$u$ 为两坐标互换、$v=w-u$，则 $w^\dagger=w$ 且 $u:v-v:u=uw-wu\ne0$。

对正 $u,v$，设 $w=u+v$、$P=P_{\operatorname{ran}w}$。由习题 7，$\operatorname{ran}w=\operatorname{ran}u+\operatorname{ran}v$，且 $uw^\dagger w=uP=u$。所以 $u:v=u-u w^\dagger u$ 自伴，取伴随又给 $u:v=v:u$。其像包含于两像交。若 $y=ua=vb$，则 $(u:v)(a+b)=y-uw^\dagger y+uw^\dagger y=y$，反向也成立。若 $u,v$ 为正交投影，则对交中的 $y$ 有 $wy=2y$、$w^\dagger y=y/2$，从而 $(u:v)y=y/2$。结合自伴性及所给像，$2(u:v)$ 是正交投影。

---
