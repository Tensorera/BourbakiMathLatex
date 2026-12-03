## 题面

设 A 与 A' 是两个群，且 G 是 A × A' 的一个子群。我们记：

$$
\mathrm{N} = \mathrm{G} \cap (\mathrm{A} \times \{e \}), \quad \mathrm{H} = \operatorname{pr} _ {1} (\mathrm{G})
$$

$$
\mathrm{N} ^ {\prime} = \mathrm{G} \cap (\{e \} \times \mathrm{A} ^ {\prime}), \quad \mathrm{H} ^ {\prime} = \operatorname{pr} _ {2} (\mathrm{G}).
$$

(a) 证明 N 在 H 中正规，且 N' 在 H' 中正规；定义同构

$$
\mathrm{H} / \mathrm{N} \rightarrow \mathrm{G} / (\mathrm{N} \times \mathrm{N} ^ {\prime}) \rightarrow \mathrm{H} ^ {\prime} / \mathrm{N} ^ {\prime}.
$$

(b) 假设 H = A， $H' = A'$ ，群 A 与 $A'$ 具有有限长度，且 A 的若尔当–赫尔德序列的任一商群都不同构于 $A'$ 的若尔当–赫尔德序列的任一商群。证明 $G = A \times A'$ 。

## 解答

**(a)** 在第一坐标中把 $N$ 认作 $\{a:(a,1)\in G\}$，在第二坐标中类似理解 $N'$。对 $h\in H$，选 $(h,h')\in G$，以它共轭 $(n,1)$ 得 $(hnh^{-1},1)\in G$，所以 $N\lhd H$。同理 $N'\lhd H'$。

映射 $G\to H/N$ 取第一坐标模 $N$，为满射。若 $(h,h')$ 在核中，则 $(h,1)\in G$，所以 $(1,h')=(h,1)^{-1}(h,h')\in G$，即 $h'\in N'$。反向包含直接成立，故核是 $N\times N'$。取得同构 $G/(N\times N')\to H/N$，将其取逆便是题中第一个箭头。第二个箭头由第二坐标模 $N'$ 诱导，对称地也是同构。合成具体为 $hN\mapsto h'N'$，其中 $(h,h')\in G$。

**(b)** 记公共商群为 $Q$。若 $Q\ne1$，有限长度保证其合成列至少有一个因子。将 $Q$ 的合成列逆像到 $A$ 并在下方接上 $N$ 的合成列，得到 $A$ 的合成列，其中含有这个因子。对 $A'$ 与 $N'$ 作同样的事，违反题设及若尔当–赫尔德定理。故 $Q=1$，此时 $N=A,\ N'=A'$，而 $G$ 同时包含两个坐标因子，所以等于全乘积。

---
