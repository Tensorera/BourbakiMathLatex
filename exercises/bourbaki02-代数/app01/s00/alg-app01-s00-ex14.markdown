## 题面

设 A 与 B 是 k-代数；(A,B)-伪双模是一个集合 E，它赋有 A 上的左伪模结构与 B 上的右伪模结构，且使得底 k-模结构一致。这对应于赋予 E 一个 $\widetilde{A}$ 与 $\widetilde{B}$ 这两个代数上的双模结构。E 的一个乘子是一个偶对 (S,D)，其中 S:B→E 是右 B-伪模的同态，D:A→E 是左 A-伪模的同态，满足 $a\mathrm{S}(b)=\mathrm{D}(a)b$（对 $a\in A$、$b\in B$）。用 $\mathcal{M}(\mathrm{E})$ 表示 E 的乘子所成的集合；它容许一个自然的 k-模结构。

$a$ ) 对每个 $x\in \mathrm{E}$，用 $\mathrm{D}_x$（相应地，$\mathrm{S}_x$）表示映射 $a\mapsto ax$（相应地，$b\mapsto xb$）。证明偶对 $m_{x} = (\mathrm{D}_{x},\mathrm{S}_{x})$ 是 E 的一个乘子。

b) 对每个 $m = (\mathrm{S}, \mathrm{D}) \in \mathcal{M}(\mathrm{E})$、$a \in A$ 与 $b \in B$，置 $am = m_{\mathrm{D}(a)}$ 与 $mb = m_{\mathrm{S}(b)}$。证明这在 k-模 $\mathcal{M}(\mathrm{E})$ 上定义了一个 (A, B)-伪双模结构，且映射 $x \mapsto m_x$ 是 (A, B)-伪双模的一个同态。

## 解答

a) 按偶对顺序写 $m_x=(S_x,D_x)$。对 $x\in E$，$S_x(b)=xb$ 是右线性的，$D_x(a)=ax$ 是左线性的，且 $aS_x(b)=D_x(a)b$ 由双模结合律成立。题面 a) 把偶对次序写反，按定义以 $S$ 为第一分量。

b) $m_{ax}=a m_x$、$m_{xb}=m_x b$ 由定义成立，且 $x\mapsto m_x$ 线性。对任意 $m=(S,D)$，$a(a'm)=m_{aD(a')}=m_{D(aa')}=(aa')m$，右侧结合性同理。混合结合性由 $(am)b=m_{D(a)b}=m_{aS(b)}=a(mb)$。故为所称伪双模结构，而前两个公式说明映射是伪双模同态。

---
