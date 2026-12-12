## 题面

**第 22 题**

设 H 是 G 的一个秩为 1 的主子群；设 $\Gamma$ 是 $\operatorname{Aut}(G)$ 中由满足 $u(\mathrm{H}) = \mathrm{H}$ 的自同构 u 组成的子群。证明 $\operatorname{Aut}(G) = \Gamma.\operatorname{Int}(G)$。

## 解答

自同构保持秩、正则性和净性，从而把秩一主子群送到秩一主子群。若 $G$ 的半单部分非零，由习题 21 b)，对任意 $u\in\operatorname{Aut}(G)$ 可取 $g\in G$ 使 $u(H)=gHg^{-1}$。因此 $u^{-1}\operatorname{Int}(g)u$ 是内自同构，且 $\operatorname{Int}(g^{-1})u\in\Gamma$。内自同构群正规，遂 $u\in\Gamma\operatorname{Int}(G)$；反向包含成立，因为二者均为自同构。若 $G$ 为交换群，秩一子环面在任意自同构下不必保持，原式也未必成立；例如二维环面的交换两坐标的自同构不保持第一因子，而内自同构群平凡。

---
