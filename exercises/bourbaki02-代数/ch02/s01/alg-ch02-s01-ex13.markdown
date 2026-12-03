## 题面

¶ 设 E 是一个 A-模，B 为环 End\_A E。证明对于元素 $u \in B$ ，以下三个条件等价：（1）Bu 是左 B-模 B\_s 的一个直因子；（2）uB 是右 B-模 B\_d 的一个直因子；（3）Ker(u) 和 Im(u) 是 A-模 E 的直因子。（注意，作为 B\_s 的直因子的每个左理想都具有 Bp 的形式，其中 p 是 E 中的一个投影算子；参见 I，§ 8，习题 12，并利用 II，§ 1，第 9 号，命题 15 的推论 1 和 2。）

## 解答

在 $B=\operatorname{End}_A(E)$ 中乘法是复合。若左理想是 $B_s$ 的直因子，相应的 $B$ 线性投影 $\pi$ 满足 $\pi(b)=b\pi(1)$。令 $p=\pi(1)$，由 $\pi^2=\pi$ 得 $p^2=p$，左理想就是 $Bp$。反之，$Bp$ 是投影 $b\mapsto bp$ 的像，所以是直因子。右侧的对应结论是右理想 $pB$。

**(1) 推出 (3)。** 若 $Bu=Bp$，$p^2=p$，则有 $p=au$、$u=bp$，所以 $\ker u=\ker p$，是 $E$ 的直因子。又 $up=u$，故 $ua$ 在 $\operatorname{Im}u$ 上为恒等，且像包含于 $\operatorname{Im}u$。因此 $ua$ 是投向该像的投影。

**(2) 推出 (3)。** 若 $uB=pB$，则有 $p=ua$、$u=pb$，因此 $\operatorname{Im}u=\operatorname{Im}p$ 是直因子。又 $pu=u$，所以 $uau=u$。由此 $(au)^2=au$ 且 $\ker(au)=\ker u$，证明核也是直因子。

**(3) 推出 (1)、(2)。** 取 $\ker u$ 和 $\operatorname{Im}u$ 的互补子模。$u$ 限制在 $\ker u$ 的互补子模上，是到 $\operatorname{Im}u$ 的同构。把其逆延拓为 $v\in B$，在 $\operatorname{Im}u$ 的互补子模上取零，便有 $uvu=u$。$vu,uv$ 都幂等，且 $Bu=B(vu)$、$uB=(uv)B$，因为 $u=u(vu)=(uv)u$。所以二者分别是所需的左、右直因子。

---
