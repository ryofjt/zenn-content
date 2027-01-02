---
title: "math16"
---

# ${}_AI$

$A$: 体 $k$ 上の有限次元代数
$e \in A$: 原始的冪等元

${}_AP \coloneqq Ae$
${}_AS \coloneqq \mathrm{top}({}_AP) = Ae / Je$

$P_A \coloneqq eA$
$S_A \coloneqq \mathrm{top}(P_A) = eA / eJ$

${}_AI \coloneqq D(P_A) = \mathrm{Hom}_k(P_A, k)$

$D(S_A) \subset {}_AI$ だが、以下が成り立つ

(1) $\mathrm{soc}({}_AI) = D(S_A)$
(2) $D(S_A) \simeq {}_AS$

(1)
$D$ は単純加群を保つから、$D(S_A) \subset \mathrm{soc}({}_AI)$。逆を示す。$M \subset {}_AI$ を単純部分加群とする。$D$ を適用すると、$D(M)$ は単純で、全射 $P_A \twoheadrightarrow D(M)$ がある。よって、$S_A \simeq D(M)$。再び $D$ を適用して、$D(S_A) \simeq M$

(2)
まず、$S_A \otimes_A {}_AS \simeq (eA / eJ) \otimes_A (Ae / Je) \simeq eAe / eJe \ne 0$。よって

$$
\mathrm{Hom}_A({}_AS, D(S_A)) \simeq D(S_A \otimes_A {}_AS) \simeq D(eAe / eJe) \ne 0
$$

から従う

# 中山同型 $\alpha_{P, P}(\varphi)$

$A$: 体 $k$ 上の有限次元代数
$e \in A$: 原始的冪等元

$P \coloneqq eA$
$\nu(P) = D(\mathrm{Hom}_A(P, A)) = D(Ae)$

$\mathrm{Hom}_A(P, P) = eAe$
$(eAe, eJ(A)e)$ は局所環

$0 \ne \varphi \in D(eAe / eJ(A)e) \subset D(eAe)$
$w \coloneqq \alpha_{P, P}(\varphi): P \to \nu(P) = D(Ae)$ は

$$
w(p)(q) = \varphi(pq) \quad (p \in P, q \in Ae)
$$

を満たす

$\mathrm{Ker}w = \mathrm{rad}(P)$

$\subset$ は $w \ne 0$ から従う。$\supset$ は $\mathrm{rad}(P) = eJ(A)$ から従う

$\mathrm{Im}w = \mathrm{soc}(\nu(P))$

$\mathrm{Im}w$ が単純なことから従う

# $Q \subset P \subset E$

$A$: Abel 圏

$A$ 内で

$$
Q \subset P \subset E
$$

とする

完全列 $0 \to P \to E \to P / E \to 0$, $0 \to Q \to E \to Q / E \to 0$ と射 $P \to E / Q$ から $D(A)$ の特三角たち

(A) $P \xrightarrow{i} E \to E / P \xrightarrow{\xi} P[1]$
(B) $Q \xrightarrow{j} E \to E / Q \xrightarrow{\eta} Q[1]$
(C) $P \to E / Q \to W \to P[1]$

ができる。(B) を回転すると

(B') $E \to E / Q \to Q[1] \xrightarrow{-j[1]} E[1]$

(A), (B'), (C) に八面体公理を適用すると、$D(A)$ の特三角

$$
E / P \to W \to Q[1] \xrightarrow{0} (E / P)[1]
$$

ができる。この特三角は分裂するから、$D(A)$ 内で $W \simeq (E / P) \oplus Q[1]$。八面体公理の可換図式は

$$
\begin{array}{ccccccc}
  P &\to& E &\to& E / P &\to& P[1] \\
  \parallel && \downarrow && \downarrow && \parallel \\
  P &\to& E / Q &\xrightarrow{\alpha}& (E / P) \oplus Q[1] &\xrightarrow{\beta}& P[1] \\
  \downarrow && \parallel && \downarrow && \downarrow{\scriptsize{i[1]}} \\
  E &\to& E / Q &\to& Q[1] &\xrightarrow{-j[1]}& E[1]
\end{array}
$$

$A \to D(A)$ の忠実性から、$p: E / Q \to E / P$, $k: Q \to P$ とすると、$\alpha = \begin{pmatrix} p \\ \eta \end{pmatrix}, \beta = (\xi, -k[1])$。よって

$$
P \to E / Q \xrightarrow{\begin{pmatrix}
  p \\
  \eta
\end{pmatrix}} (E / P) \oplus Q[1] \xrightarrow{(\xi, -k[1])} P[1]
$$

は特三角

# $P(a)$ に対応する AR 三角

$k$: 体
$Q$: サイクルを持たない有限な quiver

基本的に有限右 $kQ$ 加群を考える

$kQ$ の直既約な射影加群 (= PIM) は $P(a) \coloneqq a(kQ) \ (a \in Q_0)$。$Q$ の表現としては、各点 $x \in Q_0$ に対して、$P(a)_x$ を $a$ から $x$ へのパスたちが自由生成する $k$ 線形空間とし、arrow $x \xrightarrow{\alpha} y$ に対して、$k$ 線形写像 $P(a)_x \ni p \mapsto p\alpha \in P(a)_y$ を対応させたもの

$(kQ)^\mathrm{op} \simeq k(Q^\mathrm{op})$ だから、直既約かつ射影的な左 $kQ$ 加群 $\tilde{P}(a) \ (a \in Q_0)$ は、各点 $x \in Q_0$ に対して、$\tilde{P}(a)_x$ を $x$ から $a$ へのパスたちが自由生成する $k$ 線形空間とし、arrow $x \xrightarrow{\alpha} y$ に対して、$k$ 線形写像 $\tilde{P}(a)_y \ni p \mapsto \alpha p \in \tilde{P}(a)_x$ を対応させたもの

直既約な単射加群は $I(a) \coloneqq D(\tilde{P}(a)) \ (a \in Q_0)$。$D(\tilde{P}(a)_x) \simeq \tilde{P}(a)_x$ だから、$I(a)$ は、各点 $x \in Q_0$ に対して、$I(a)_x$ を $x$ から $a$ へのパスたちが自由生成する $k$ 線形空間とし、arrow $x \xrightarrow{\alpha} y$ に対して、$I(a)_x \to I(a)_y$ を

$$
p \mapsto \begin{cases}
  q &\quad (p = \alpha q \text{ と表せる}) \\
  0 &\quad (\text{その他})
\end{cases}
$$

で定めたものになる

$kQ$ 加群 $E(a) \ (a \in Q_0)$ を次のように定義する。各点 $x \in Q_0$ に対して、$E(a)_x$ を ($a$ から $x$ へのパス or $x$ から $a$ へのパス) が自由生成する $k$ 線形空間とし、arrow $x \xrightarrow{\alpha} y$ に対して、$E(a)_x \to E(a)_y$ を

$$
p \mapsto \begin{cases}
  p\alpha &\quad (p \text{ が } a \text{ から } x \text{ へのパス}) \\
  q &\quad (p \text{ が } x \text{ から } a \text{ へのパスかつ } p = \alpha q \text{ と表せる}) \\
  0 &\quad (\text{その他})
\end{cases}
$$

で定義する。$E(a)$ は、$a$ から $x$ へのパス上では $P(a)$ の定義を、長さ $0$ のパス $a$ 以外の $x$ から $a$ へのパス上では $I(a)$ の定義を採用した $Q$ の表現

$$
\begin{aligned}
  i_a&: P(a) \to E(a) \\
  p_a&: E(a)\to I(a)
\end{aligned}
$$

があり、完全列

$$
0 \to P(a) \to E(a) \to I(a) / \mathrm{soc}(I(a)) \to 0
$$

$$
0 \to \mathrm{rad}(P(a)) \to E(a) \to I(a) \to 0
$$

ができる。よって、$D^b(\mathrm{mod}\text{--}kQ)$ の特三角

$$
I(a)[-1] \to (I(a) / \mathrm{soc}(I(a)))[-1] \oplus \mathrm{rad}(P(a)) \to P(a) \xrightarrow{p_a \circ i_a} I(a)
$$

ができる。これが AR 三角なことを示す

$$
\mathrm{End}_{D^b(\mathrm{mod}\text{--}kQ)}(P(a)) \simeq \mathrm{End}_{kQ}(P(a)) = k
$$

$\varphi_0 \in D(\mathrm{End}_{kQ}(P(a))) \setminus \{0\}$ を $\varphi_0(\mathrm{id}_{P(a)}) = 1$ で定義する。中山同型 $\alpha_{P(a), P(a)}(\varphi_0): P(a) \to \nu(P(a)) \simeq D(\tilde{P}(a)) = I(a)$ が $p_a \circ i_a$ と整合的なことから従う

$D^b(\mathrm{mod}\text{--}kQ)$ 内の AR 三角

$$
I(a)[-1] \to C \to P(a) \xrightarrow{w} I(a)
$$

の $C \in D^b(\mathrm{mod}\text{--}kQ)$ を計算するだけなら、以下のようにもできる。$kQ$ は右遺伝的だから、$C \in D^b(\mathrm{mod}\text{--}kQ)$ 内で

$$
\begin{aligned}
  C &\simeq H^\cdot(C) \\
  &\simeq \mathrm{Ker}w \oplus (\mathrm{Coker}w)[-1] \\
  &\simeq \mathrm{rad}(P(a)) \oplus (I(a) / \mathrm{soc}(I(a)))[-1]
\end{aligned}
$$

# 具体例

$k$: 体

有限加群の圏で考える

$$
Q \coloneqq (1 \to 2 \to \cdots \to n)
$$

$kQ$ は $n \times n$ の上三角行列と同型

右 $kQ$ 加群は $k$ 線形空間 $V_1, \dots, V_n$ と $k$ 線型写像の列 $V_1 \xrightarrow{f_1} V_2 \xrightarrow{f_2} \cdots \xrightarrow{f_{n - 1}} V_n$ で与えられる

$1 \le i \le j \le n$ に対して、右 $kQ$ 加群 $M(i, j)$ を

$$
0 \to \cdots \to 0 \to \overset{i}{k} \xrightarrow{1} k \xrightarrow{1} \cdots \xrightarrow{1} \overset{j}{k} \to 0 \to \cdots \to 0
$$

で定義する。$\mathrm{End}_{kQ}(M(i, j)) = k$ だから、$M(i, j)$ は直既約。また、任意の右 $kQ$ 加群は $M(i, j)$ の有限直和と同型。これは端から削っていけばわかる

$M(i, j)$ が射影的 (つまり PIM) $\Leftrightarrow$ $j = n$
$M(i, j)$ が単射的 $\Leftrightarrow$ $i = 1$
$M(i, j)$ が単純 $\Leftrightarrow$ $i = j$

$$
\mathrm{Hom}_Q(M(i, j), M(i', j')) = \begin{cases}
  k &\quad (i' \le i \le j' \le j) \\
  0 &\quad (\text{その他})
\end{cases}
$$

つまり、「左端を伸ばす or 右端を削る」

左端を 1 つ伸ばす $\iota_{ij}: M(i, j) \hookrightarrow M(i - 1, j) \ (i > 1)$ と右端を 1 つ削る $\pi_{ij}: M(i, j) \twoheadrightarrow M(i, j - 1) \ (i < j)$ がある

$\iota_{ij}, \pi_{ij}$ は既約

$\pi_{ij}$ のみ示す。逆向きの射は $0$ のみだから、$\pi_{ij}$ は section でも retraction でもない。$f: M(i, j) \to M$ と $g: M \to M(i, j - 1)$ が存在して、$\pi_{ij} = g \circ f$ だとする。$M = \bigoplus_l M(i_l, j_l)$ と直既約分解する。ある $l$ が存在して、$f_l \ne 0$ かつ $g_l \ne 0$。$i_l = i$ かつ ($j_l = j - 1$ or $j_l = j$)。$j_l = j$ の場合は $f$ が section で、$j_l = j - 1$ の場合は $g$ が retraction

直既約加群間の既約射は $\pi_{ij}, \iota_{ij}$ の $k^\times$ 倍しかない

$\Gamma(\mathrm{mod}\text{--}kQ)$ を、頂点を直既約 $kQ$ 加群とし、$X$ から $Y$ に $\mathrm{dim}_k \mathrm{Irr}_{kQ}(X, Y)$ 本の arrow を生やした quiver とする。$\Gamma(\mathrm{mod}\text{--}kQ)$ は $\{ (i, j) \mid 1 \le i \le j \le n \}$ を頂点とし、$(i, j)$ からは $(i - 1, j)$ と $(i, j - 1)$ のうち頂点として有効なものたちに $1$ 本ずつ arrow がある。$n = 3$ の場合、$\Gamma(\mathrm{mod}\text{--}kQ)$ は以下のようになる

$$
\begin{array}{ccccccccc}
  &&&& M(1, 3) &&&& \\
  &&& \nearrow && \searrow &&& \\
  && M(2, 3) &&&& M(1, 2) && \\
  & \nearrow && \searrow && \nearrow && \searrow & \\
  M(3, 3) &&&& M(2, 2) &&&& M(1, 1)
\end{array}
$$

$j \ne n$ ならば、$M(i, j)$ で終わる AR 列が存在することを示す。まず、$i < j$ ならば、$M(i, j + 1) \oplus M(i + 1, j) \xrightarrow{(\pi_{i, j + 1}, \iota_{i + 1, j})} M(i, j)$ は sink morphism なことが定義からわかる

$$
0 \to M(i + 1, j + 1) \xrightarrow{\begin{pmatrix} \iota_{i + 1, j + 1} & -\pi_{i + 1, j + 1} \end{pmatrix}} M(i, j + 1) \oplus M(i + 1, j) \xrightarrow{(\pi_{i, j + 1}, \iota_{i + 1, j})} M(i, j) \to 0
$$

は AR 列。$i = j$ の場合も

$$
0 \to M(i + 1, j + 1) \xrightarrow{\iota_{i + 1, j + 1}} M(i, j + 1) \xrightarrow{\pi_{i, j + 1}} M(i, j) \to 0
$$

が AR 列になる。$kQ$ は右遺伝的だから、これらの AR 列は $D^b(\mathrm{mod}\text{--}kQ)$ の AR 三角を誘導する。$M(i, n)$ で終わる AR 三角は、$1 < i < n$ ならば

$$
M(1, i)[-1] \to M(i + 1, n) \oplus M(1, i - 1)[-1] \to M(i, n) \to M(1, i)
$$

であり、それ以外の場合は、成立しない項を $0$ にしたものになる。よって、$\Gamma(D^b(\mathrm{mod}\text{--}kQ))$ は

$$
\begin{array}{ccccccccccccccccc}
  M(2, 2)[-1] &&&& M(1, 1)[-1] &&&& M(1, 3) &&&& M(3, 3)[1] &&&& M(2, 2)[1] \\
  & \searrow && \nearrow && \searrow && \nearrow && \searrow && \nearrow && \searrow && \nearrow & \\
  && M(1, 2)[-1] &&&& M(2, 3) &&&& M(1, 2) &&&& M(2, 3)[1] && \\
  & \nearrow && \searrow && \nearrow && \searrow && \nearrow && \searrow && \nearrow && \searrow & \\
  M(1, 3)[-1] &&&& M(3, 3) &&&& M(2, 2) &&&& M(1, 1) &&&& M(1, 3)[1]
\end{array}
$$

Translation は同じ行の直前のものを対応させる写像になる

# t-構造

三角圏 $\mathcal{D}$ の t-構造とは、同型で閉じた充満部分圏 $\mathcal{D}^{\le 0}, \mathcal{D}^{\ge 0} \subset \mathcal{D}$ の組で、$\mathcal{D}^{\le n} \coloneqq \mathcal{D}^{\le 0}[-n], \mathcal{D}^{\ge n} \coloneqq \mathcal{D}^{\ge 0}[-n]$ とすると、以下の (1) 〜 (3) を満たすもののことをいう

(1) $X \in \mathcal{D}^{\le 0}$ と $Y \in \mathcal{D}^{\ge 1}$ に対して、$\mathrm{Hom}_{\mathcal{D}}(X, Y) = 0$
(2) $\mathcal{D}^{\le 0} \subset \mathcal{D}^{\le 1}$, $\mathcal{D}^{\ge 1} \subset \mathcal{D}^{\ge 0}$
(3) 任意の $Y \in \mathcal{D}$ に対して、$X \in \mathcal{D}^{\le 0}$, $Z \in \mathcal{D}^{\ge 1}$ と特三角 $X \to Y \to Z \to X[1]$ が存在する

$\mathcal{D}^{\le 0}, \mathcal{D}^{\ge 0} \subset \mathcal{D}$ が部分加法圏になることは少し下の補題から従う

$\mathcal{H} \coloneqq \mathcal{D}^{\le 0} \cap \mathcal{D}^{\ge 0}$

$A$: Abel 圏
$\mathcal{D}^{\le 0} \subset D^\star(A)$ を、正の次数のコホモロジーが消える複体のなす充満部分圏とする。$\mathcal{D}^{\ge 0} \subset D^\star(A)$ も同様に定義する。(2) は明らか。(3) は特三角

$$
\mathrm{smt}^{\le 0}(Y) \to Y \to \mathrm{smt}^{\ge 1}(Y) \to \mathrm{smt}^{\le 0}(Y)[1]
$$

があることから従う。(1) を示す。$\mathrm{smt}^{\ge 1}(Y)$ を考えれば、$Y^i = 0 \ (i < 1)$ として良い。擬同型 $X \leftarrow M$ と $K^\star(A)$ の射 $f: M \to Y$ があるとする。擬同型 $\mathrm{smt}^{\le 0}(M) \to M$ を考えれば、$M^i = 0 \ (i > 0)$ として良い。よって、$f = 0$

$\mathcal{H} \simeq A$

# Torsion pair

$A$: 加法圏
$T, F \subset A$: 充満部分圏
$(T, F)$ が $A$ 上の torsion pair とは

(i) 任意の $X \in T$, $Y \in F$ に対して、$\mathrm{Hom}_A(X, Y) = 0$
(ii) $X \in A$ が $\mathrm{Hom}_A(X, Y) = 0 \ (\forall Y \in F)$ を満たせば、$X \in T$
(iii) $Y \in A$ が $\mathrm{Hom}_A(X, Y) = 0 \ (\forall X \in T)$ を満たせば、$Y \in F$

を満たすことをいう

$T, F$ は同型で閉じた部分加法圏

[Lem]
$\mathcal{D}$: t-構造を持つ三角圏
$(\mathcal{D}^{\le 0}, \mathcal{D}^{\ge 1})$ は torsion pair

(i) 明らか

(ii) $X \in \mathcal{D}$ は $\mathrm{Hom}_{\mathcal{D}}(X, Y) = 0 \ (Y \in \mathcal{D}^{\ge 1})$ を満たすとする。特三角 $A \to X \to B \to A[1]$ で $A \in \mathcal{D}^{\le 0}, B \in \mathcal{D}^{\ge 1}$ を満たすものを取る。$\mathrm{Hom}_{\mathcal{D}}(-, B)$ を取れば、$0 = \mathrm{Hom}_{\mathcal{D}}(X, B) \to \mathrm{Hom}_{\mathcal{D}}(B, B) \to \mathrm{Hom}_{\mathcal{D}}(A[1], B) = 0$ は完全。$\mathrm{Hom}_{\mathcal{D}}(B, B) = 0$ だから $B = 0$。よって、$X \simeq A \in \mathcal{D}^{\le 0}$

(iii) $Y \in \mathcal{D}$ は $\mathrm{Hom}_{\mathcal{D}}(X, Y) = 0 \ (X \in \mathcal{D}^{\le 0})$ を満たすとする。特三角 $A \to Y \to B \to A[1]$ で $A \in \mathcal{D}^{\le 0}, B \in \mathcal{D}^{\ge 1}$ を満たすものを取る。$\mathrm{Hom}_{\mathcal{D}}(A, -)$ を取れば、$0 = \mathrm{Hom}_{\mathcal{D}}(A, Y) \to \mathrm{Hom}_{\mathcal{D}}(A, A) \to \mathrm{Hom}_{\mathcal{D}}(A, B[-1]) = 0$ は完全。$\mathrm{Hom}_{\mathcal{D}}(A, A) = 0$ だから $A = 0$。よって、$Y \simeq B \in \mathcal{D}^{\ge 1}$

# Repetitive algebra

$A$: 体 $k$ 上の有限次元代数

$Q \coloneqq D(A)$ は両側 $A$ 加群

単位的とは限らない $k$ 代数 $\hat{A}$ を、$k$ 線形空間としては $\hat{A} \coloneqq \bigoplus_{i \in \mathbb{Z}} A \oplus \bigoplus_{i \in \mathbb{Z}} Q$ とし、積を

$$
(a_i, \varphi_i) \cdot (b_i, \psi_i) \coloneqq (a_i b_i, a_{i + 1}\psi_i + \varphi_i b_i)
$$

で定義する。$(a_i, \varphi_i)$ を $\sum_i a_i E_{ii} + \sum_i \varphi_i E_{i + 1, i}$ と思うと見やすい

$\hat{A}$ 加群 $M$ には条件 $\hat{A}M = M$ を課す

$\hat{A}$ 加群と、$A$ 加群の族 $M_i \ (i \in \mathbb{Z})$ と $A$ 加群の射の族 $f'_i: Q \otimes_A M_i \to M_{i + 1}$ で $f'_{i + 1}(1 \otimes f'_i) = 0$ を満たすものは 1 対 1 対応する

$M$ を $\hat{A}$ 加群とする。$M_i \coloneqq E_{ii}M$ とし、$A \times M_i \ni (a, x_i) \mapsto (aE_{ii})x_i = E_{ii}(aE_{ii})x_i \in M_i$ で $A$ 加群とみなす。$f'_i(q \otimes x_i) \coloneqq (qE_{i + 1, i})x_i = E_{i + 1, i + 1}(qE_{i + 1, i})x_i \in M_{i + 1}$

逆に、$\cdots M_i \overset{f'_i}{\sim} M_{i + 1} \cdots$ とする。$M \coloneqq \bigoplus_i M_i$ とし、$\hat{A} \times M \ni (\sum_i a_i E_{ii} + \sum_i q_i E_{i + 1, i}, \sum_i x_i) \mapsto \sum_i a_i x_i + \sum_i f'_i(q_i \otimes x_i) \in M$ で $\hat{A}$ 加群とみなせば良い

$M, N$ を $\hat{A}$ 加群とする。$\hat{A}$ 加群の射 $h: M \to N$ は、$A$ 加群の射の族 $h_i: M_i \to N_i$ で

$$
\begin{array}{ccc}
  Q \otimes_A M_i &\xrightarrow{f'_i}& M_{i + 1} \\
  \downarrow{\scriptsize{1 \otimes h_i}} && \downarrow{\scriptsize{h_{i + 1}}} \\
  Q \otimes_A N_i &\xrightarrow{g'_i}& N_{i + 1}
\end{array}
$$

を満たすものと 1 対 1 対応する

$f'_i: Q \otimes_A M_i \to M_{i + 1}$ は $A$ 加群の射 $f_i: M_i \to \mathrm{Hom}_A(Q, M_{i + 1})$ を誘導し、$f_{i + 1, *} \circ f_i = 0$ を満たす

$h_i$ に対する条件は

$$
\begin{array}{ccc}
  M_i &\xrightarrow{f_i}& \mathrm{Hom}_A(Q, M_{i + 1}) \\
  \downarrow{\scriptsize{h_i}} && \downarrow{\scriptsize{h_{i + 1, *}}} \\
  N_i &\xrightarrow{g_i}& \mathrm{Hom}_A(Q, N_{i + 1})
\end{array}
$$

# $\hat{A}\text{--}\mathrm{mod}$ が Frobenius 圏になること

$\hat{A}\text{--}\mathrm{mod}$ は Frobenius 圏

[充分射影加群を持つこと]
$A$ 加群 $X$ に対して、$\hat{A}$ 加群 $L_n(X)$ を $L_n(X) \coloneqq (\cdots 0 \sim \overset{n}{X} \sim \overset{n + 1}{Q \otimes_A X} \sim 0 \cdots)$ で定義する。$\hat{A}$ 加群 $Y$ に対して

$$
\mathrm{Hom}_{\hat{A}}(L_n(X), Y) \simeq \mathrm{Hom}_A(X, Y_n)
$$

よって、$A$ 加群 $P$ が射影的ならば、$\hat{A}$ 加群 $L_n(P)$ も射影的。$M$ を有限 $\hat{A}$ 加群とする。射影的な有限 $A$ 加群 $P_n$ からの全射 $P_n \twoheadrightarrow M_n$ を取る。$M_n = 0$ ならば $P_n = 0$ とする。$\bigoplus_n L(P_n) \to M$ は射影的な有限 $\hat{A}$ 加群からの全射

[充分単射加群を持つこと]
$A$ 加群 $Y$ に対して、$\hat{A}$ 加群 $R_n(Y)$ を $R_n(Y) \coloneqq (\cdots 0 \sim \overset{n - 1}{\mathrm{Hom}_A(Q, Y)} \sim \overset{n}{Y} \sim 0 \cdots)$ で定義する。$\hat{A}$ 加群 $X$ に対して

$$
\mathrm{Hom}_{\hat{A}}(X, R_n(Y)) \simeq \mathrm{Hom}_A(X_n, Y)
$$

よって、$A$ 加群 $I$ が単射的ならば、$\hat{A}$ 加群 $R_n(I)$ も単射的。$M$ を有限 $\hat{A}$ 加群とする。単射的な有限 $A$ 加群 $I_n$ への単射 $M_n \hookrightarrow I_n$ を取る。$M_n = 0$ ならば $I_n = 0$ とする。$M \to \bigoplus_n R(I_n)$ は単射的な有限 $\hat{A}$ 加群への単射

[射影加群 $\Rightarrow$ 単射加群]
射影的な有限 $A$ 加群 $P$ に対して、$\mathrm{Hom}_A(Q, Q \otimes_A P) \simeq \nu^{-1}(\nu(P)) \simeq P$。よって

$$
L_n(P) \simeq R_{n + 1}(Q \otimes_A P) \simeq R_{n + 1}(\nu(P))
$$

[単射加群 $\Rightarrow$ 射影加群]
単射的な有限 $A$ 加群 $I$ に対して、$Q \otimes_A \mathrm{Hom}_A(Q, I) \simeq \nu(\nu^{-1}(I)) \simeq I$。よって

$$
R_n(I) \simeq L_{n - 1}(\mathrm{Hom}(Q, I)) = L_{n - 1}(\nu^{-1}(I))
$$

$A\text{--}\underline{\mathrm{mod}}$ は三角圏

加法的関手 $F: A\text{--}\mathrm{mod} \to \hat{A}\text{--}\mathrm{mod} \to \hat{A}\text{--}\underline{\mathrm{mod}}$ は忠実充満

充満なことは明らか。忠実なことを示す。$M, N \in A\text{--}\mathrm{mod}$ とする。$f: M \to N$ を $A$ 加群の射とする。$\underline{f} = 0$ ならば $f = 0$ を示せば良い。単射的な有限 $\hat{A}$ 加群 $J$ が存在して、$f$ は $M \to J \to N$ と分解する。単射的な有限 $A$ 加群 $I$ と単射 $M \hookrightarrow I$ を取る。$\hat{A}$ 加群の単射 $M \hookrightarrow R_0(I) = (\cdots 0 \sim \overset{-1}{\mathrm{Hom}_A(Q, I)} \to \overset{0}{I} \sim 0 \cdots)$ がある

$$
\begin{array}{ccc}
  M &\hookrightarrow& R_0(I) \\
  & \searrow & \downarrow \\
  && J
\end{array}
$$

と分解するから、$f$ は $M \hookrightarrow R_0(I) \xrightarrow{g} N$ と分解するとして良い。$g_0: I \to N$ は $\nu^{-1}(g_0): \nu^{-1}(I) \to \nu^{-1}(N)$ が消える。よって、$g_0 = 0$ だから $f = g_0 \circ (M \hookrightarrow I) = 0$

[Lem]
$M, N \in A\text{--}\mathrm{mod}$

$$
\underline{\mathrm{Hom}}_{\hat{A}}(M, N[i]) \simeq \mathrm{Ext}_A^i(M, N)
$$

$\hat{A}$ 加群 $N$ の単射分解 $0 \to N \to I^0 \to I^1 \to \cdots$ と射影分解 $\cdots \to P^{-2} \to P^{-1} \to N \to 0$ を取る。$E \coloneqq (\cdots \to P^{-2} \to P^{-1} \to I^0 \to I^1 \to \cdots) \in K(\hat{A}\text{--}\mathrm{mod})$ は acyclic。$Z^i \coloneqq \mathrm{Ker} d^i_E = \mathrm{Im} d^{i - 1}_E$ とすると、$N[i] \simeq Z^i$。$\mathrm{Hom}_{\hat{A}}(M, Z^i) \simeq \mathrm{Hom}_{C(\hat{A}\text{--}\mathrm{mod})}(M, E[i])$ だが

$$
\underline{\mathrm{Hom}}_{\hat{A}}(M, Z^i) \simeq \mathrm{Hom}_{K(\hat{A}\text{--}\mathrm{mod})}(M, E[i])
$$

もわかる。よって

$$
\begin{aligned}
  \underline{\mathrm{Hom}}_{\hat{A}}(M, N[i]) &\simeq \underline{\mathrm{Hom}}_{\hat{A}}(M, Z^i) \\
  &\simeq \mathrm{Hom}_{K(\hat{A}\text{--}\mathrm{mod})}(M, E[i]) \\
  &\simeq H^i(\mathrm{Hom}^\cdot_{\hat{A}}(M, E))
\end{aligned}
$$

$N$ の射影分解を特別なものに取り替える。射影的 $A$ 加群 $P_{n, i} \ (n < 0, i \ge 0)$ で $P^n = \bigoplus_{i \ge 0} L_i(P_{n, i}) \ (n < 0)$ と表せるとして良い

$$
\begin{aligned}
  \mathrm{Hom}_{\hat{A}}(M, P^n) &= \bigoplus_{i \ge 0} \mathrm{Hom}_{\hat{A}}(M, L_i(P_{n, i})) \\
  &= \bigoplus_{i \ge 0} \mathrm{Hom}_{\hat{A}}(M, R_{i + 1}(\nu(P_{n, i}))) \\
  &= \bigoplus_{i \ge 0} \mathrm{Hom}_A(M_{i + 1}, \nu(P_{n, i})) \\
  &= 0
\end{aligned}
$$

だから

$$
\begin{aligned}
  \underline{\mathrm{Hom}}_{\hat{A}}(M, N[i]) &\simeq H^i(\mathrm{Hom}^\cdot_{\hat{A}}(M, E)) \\
  &\simeq H^i(\mathrm{Hom}^\cdot_{\hat{A}}(M, I)) \\
  &(\simeq \mathrm{Ext}_{\hat{A}}^i(M, N))
\end{aligned}
$$

ただし、$I \coloneqq (0 \to I^0 \to I^1 \to \cdots)$。さらに、$N$ の単射分解を特別なものに取り替える。単射的 $A$ 加群 $I_{n, i} \ (n \ge 0, i \le 0)$ で $I^n = \bigoplus_{i \le 0} R_i(I_{n, i}) \ (n \ge 0)$ と表せるとして良い

$$
\begin{aligned}
  \mathrm{Hom}_{\hat{A}}(M, I^n) &= \bigoplus_{i \le 0} \mathrm{Hom}_{\hat{A}}(M, R_i(I_{n, i})) \\
  &= \bigoplus_{i \le 0} \mathrm{Hom}_A(M_i, I_{n, i}) \\
  &= \mathrm{Hom}_A(M, I_{n, 0})
\end{aligned}
$$

$0 \to M \to I_{0, 0} \to I_{1, 0} \to \cdots$ は $A$ 加群 $N$ の単射分解だから

$$
\begin{aligned}
  \underline{\mathrm{Hom}}_{\hat{A}}(M, N[i]) &\simeq H^i(\mathrm{Hom}^\cdot_{\hat{A}}(M, I)) \\
  &\simeq H^i(\mathrm{Hom}^\cdot_A(M, I_{\cdot, 0})) \\
  &\simeq \mathrm{Ext}_A^i(M, N) \\
\end{aligned}
$$

# $T(A)$ との関係

$A$: 体 $k$ 上の有限次元代数

$T(A)$ は $k$ 線形空間 $T(A) \coloneqq A \oplus Q$ に

$$
(a, \varphi) \cdot (b, \psi) \coloneqq (ab, a\psi + \varphi b)
$$

で積を入れた単位的 $k$ 代数。$T(A)$ は $0$ 次を $A$ とし、$1$ 次を $Q$ とすると、$\mathbb{Z}$ 次数付き $k$ 代数になる。$\mathbb{Z}$ 次数付き有限 $T(A)$ 加群の圏を $T(A)\text{--}\mathrm{mod}^\mathbb{Z}$ で表す

$\hat{A}\text{--}\mathrm{mod} \simeq T(A)\text{--}\mathrm{mod}^\mathbb{Z}$

# one-point extension, one-point coextension

$k$: 体
$A$: 有限次元 $k$ 代数
$S$: 有限次元単純 $k$ 代数
$M$: 有限次元 $A$-$S$ 両側加群

$$
A[M] \coloneqq \left\{ \begin{pmatrix}
  a & m \\
  0 & s
\end{pmatrix} \middle| a \in A, m \in M, s \in S \right\}
$$

は $k$ 代数になる

$A_n$ を $k$ 上の $n \times n$ 上三角行列たちとすると、$k^n$ は $A_n$-$k$ 両側加群であり、$A_n[k^n] \simeq A_{n + 1}$

[Lem]
有限次元 $k$ 代数 $B$ に対して、$B$ が $A[M]$ と表せることと、$B$ が単純な単射加群を持つことは同値

[$\Rightarrow$]
$k$ 上の斜体 $D$ が存在して、$S \simeq M_n(D)$。横ベクトル $P \coloneqq D^n$ を右 $A[M]$ 加群とみなす。$P$ は単純かつ射影的な右 $A[M]$ 加群。よって、$D(P)$ は単純かつ射影的な左 $A[M]$ 加群

[$\Leftarrow$]
$P \coloneqq D(I)$ は単純かつ射影的な右 $B$ 加群。$B_B$ の PIM への分解を固定し、$P$ と同型な PIM の直和を $Q \subset B_B$ とする。$Q$ に対応する冪等元を $e \in B$ とし、$f \coloneqq 1 - e \in B$ とする。$eBf = 0$ を示す。$0 \ne x \in eBf$ とすると、$t: fB \xrightarrow{x \cdot} eB = Q$ は $0$ でない。よって、$\pi: Q \to P$ が存在して、$\pi \circ t: fB \to P$ は $0$ でない。$P$ は単純だから、$\pi \circ t$ は全射。$P$ は射影的だから、$P$ が $fB$ の直和因子になって矛盾する

$$
S \coloneqq eBe = \mathrm{End}_B(Q) \simeq M_r(\mathrm{End}_B(P))
$$

は単純 $k$ 代数。よって、$A \coloneqq fBf$, $M \coloneqq fBe$ とすれば良い

$D(M)$ は $S$-$A$ 両側加群だが

$$
[M]A \coloneqq \left\{ \begin{pmatrix}
  s & \varphi \\
  0 & a
\end{pmatrix} \middle| s \in S, \varphi \in D(M), a \in A \right\}
$$

も $k$ 代数になる

$$
([M]A)^\mathrm{op} \simeq A^\mathrm{op}[D(M)]
$$

[Lem]
有限次元 $k$ 代数 $B$ に対して、$B$ が $[M]A$ と表せることと、$B$ が単純な射影加群を持つことは同値

# 安定圏での同型

https://zenn.dev/ryoaq/books/mathematical-notes/viewer/math14#%E5%AE%8C%E5%85%A8%E9%96%A2%E6%89%8B

$(B, S)$: Frobenius 圏

$\underline{E}$ 内で $X \simeq Y$ $\Leftrightarrow$ ある $S$-単射的対象 $I, J$ が存在して、$E$ 内で $X \oplus I \simeq Y \oplus J$

$\Rightarrow$ を示す。$\underline{f}: X \to Y$, $\underline{g}: Y \to X$ は互いに逆写像だとする。$S$-射影的対象 $P$ からの $S$-全射 $p: P \to Y$ がある

$$
(f, p): X \oplus P \to Y
$$

は $S$-全射。よって、$S$-完全列 $K \to X \oplus P \to Y$ がある。この $S$-完全列が分裂することを示す。$S$-単射的対象 $I$ と $v: Y \to I$, $u: I \to Y$ が存在して、$fg = 1 - uv$。$I$ は $S$-射影的だから、$w: I \to P$ が存在して

$$
\begin{array}{ccc}
  P &\xrightarrow{p}& Y \\
  \uparrow{\scriptsize{w}} & \nearrow{\scriptsize{u}} & \\
  I &&
\end{array}
$$

$s \coloneqq \begin{pmatrix} g \\ wv \end{pmatrix}: Y \to X \oplus P$ とおくと、$(f, p)s = fg + pwv = fg + uv = 1$。よって、$S$-完全列 $K \to X \oplus P \to Y$ は右分裂し、$X \oplus P \simeq Y \oplus K$。あとは、$K$ が $S$-単射的なことを示せば良い。$t: X \to K$ とおくと、$\begin{pmatrix} \underline{f} \\ \underline{t} \end{pmatrix}: X \to Y \oplus K$ は $\underline{E}$ 内の同型だから、逆射 $(\underline{a}, \underline{b}): Y \oplus K \to X$ が存在する。$\underline{f}$ は可逆だから、$\underline{b} = 0$ であり、$\underline{\mathrm{id}}_K = \underline{t}\underline{b} = 0$。よって、ある $S$-単射的対象 $J$ が存在して

$$
\begin{array}{ccc}
  K &=& K \\
  & \searrow & \uparrow \\
  && J
\end{array}
$$

簡単な議論で、$K$ も $S$-単射的なことがわかる

# Generating subcategory

$C$: 三角圏
$a \subset C$: 充満部分圏

充満部分圏 $a(i) \subset C \ (i \ge 0)$ を帰納的に定義する。まず、$a \subset a(0) \subset C$ を零対象を含み同型と整数シフトで閉じた最小の充満部分圏とする。$a(i)$ まで定義できたとする。$a(i + 1) \subset C$ を、$C$ の特三角 $X \to Y \to Z \to X[1]$ が $X, Y \in a(i)$ を満たせば $Z \in a(i + 1)$ となる最小の充満部分圏と定義する

$a(i)$ は零対象を含み同型と整数シフトで閉じている

$$
a(0) \subset a(1) \subset a(2) \subset \cdots
$$

$a(\infty) \coloneqq \bigcup_{i \ge 0} a(i) \subset C$ は

(0) $a$ を含む
(1) 零対象を含み同型と整数シフトで閉じている
(2) $\mathrm{cone}$ で閉じている

を満たす最小の充満部分圏

$a(\infty) = C$ のとき、$a$ を $C$ の generating subcategory という

$a$: Abel 圏
$a \subset D^b(a)$ は generating subcategory

$X = (\cdots \to 0 \to X^p \to \cdots \to X^q \to 0 \to \cdots) \in D^b(a)$ に対して、$X \in a(\infty)$ を示す。$q - p$ に関する帰納法を使う。$p = q$ の場合は明らか。$p < q$ とする。短完全列

$$
0 \to X^q[-q] \to X \to X^{\le q - 1} \to 0
$$

から特三角 $X^{\le q - 1}[-1] \to X^q[-q] \to X \to X^{\le q - 1}$ が誘導されることから従う

$R$: $\mathrm{gl. dim} R < \infty$ の環
$\mathcal{P} \subset R\text{--}\mathrm{Mod}$: 射影加群たちがなす充満部分圏
$\mathcal{P} \subset D^b(R\text{--}\mathrm{Mod})$ は generating subcategory

射影加群からなる複体 $P \coloneqq (0 \to P^a \to \cdots \to P^b \to 0) \in D^b(R\text{--}\mathrm{Mod})$ が $\mathcal{P}(\infty)$ に入ることを示せば良い。$b - a$ に関する帰納法で従う

$A$: 体 $k$ 上の有限次元代数
$\mathrm{gl. dim} A < \infty$ ならば、$A\text{--}\mathrm{mod} \subset \hat{A}\text{--}\underline{\mathrm{mod}}$ は generating subcategory

$X \in A\text{--}\mathrm{mod}$ に対して、$i_k(X) \coloneqq (0 \sim \overset{k}{X} \sim 0) \in \hat{A}\text{--}\mathrm{mod}$ とおく。単射的な $I \in A\text{--}\mathrm{mod}$ に対して、$\hat{A}$ 加群の完全列

$$
0 \to i_k(I) \to R_k(I) \to i_{k - 1}(\nu^{-1}(I)) \to 0
$$

があるが、$R_k(I)$ は単射的だから、$i_k(I)[1] = i_{k - 1}(\nu^{-1}(I))$

$C \coloneqq (A\text{--}\mathrm{mod})(\infty) \subset \hat{A}\text{--}\underline{\mathrm{mod}}$ とする。まず、$X \in A\text{--}\mathrm{mod}$ に対して、$i_k(X) \in C$ を示す。$k = 0$ の場合は明らか。$k \ge 0$ まで示せたとする。単射分解 $0 \to X \to I^0 \to \cdots \to I^n \to 0$ を取る。$n$ に関する帰納法を使う。$n = 0$ なら $X$ は単射的で $i_{k + 1}(X) = i_k(\nu^{-1}(X))[-1] \in C$。$n \ge 1$ とする。完全列 $0 \to X \to I^0 \to C \to 0$, $0 \to C \to I^1 \to \cdots \to I^n \to 0$ に分解する。$\hat{A}$ 加群の完全列 $0 \to i_{k + 1}(X) \to i_{k + 1}(I^0) \to i_{k + 1}(C) \to 0$ から特三角

$$
i_{k + 1}(I^0)[-1] \to i_{k + 1}(C)[-1] \to i_{k + 1}(X) \to i_{k + 1}(I^0)
$$

が誘導される。よって、$i_{k + 1}(X) \in C$。次に、$k \le 0$ まで示せたとする。射影分解 $0 \to P_n \to \cdots \to P_0 \to X \to 0$ を取る。$n$ に関する帰納法を使う。$n = 0$ なら $X$ は射影的で $i_{k - 1}(X) = i_k(\nu(X))[1] \in C$。$n \ge 1$ とする。完全列 $0 \to K \to P_0 \to X \to 0$, $0 \to P_n \to \cdots \to P_1 \to K \to 0$ に分解する。$\hat{A}$ 加群の完全列 $0 \to i_{k - 1}(K) \to i_{k - 1}(P_0) \to i_{k - 1}(X) \to 0$ から特三角

$$
i_{k - 1}(K) \to i_{k - 1}(P_0) \to i_{k - 1}(X) \to i_{k - 1}(K)[1]
$$

が誘導される。よって、$i_{k - 1}(X) \in C$

$M = (0 \sim M_a \sim \cdots \sim M_b \sim 0) \in \hat{A}\text{--}\mathrm{mod}$ に対して、$M \in C$ を示す。$b - a$ に関する帰納法を使う。$a = b$ の場合は示した。$\hat{A}$ 加群の完全列 $0 \to M_{\ge a + 1} \to M \to i_a(M) \to 0$ から特三角

$$
i_a(M)[-1] \to M_{\ge a + 1} \to M \to i_a(M)
$$

が誘導される。よって、$M \in C$

# Generating subcategory の性質

$F: C \to C'$: 三角圏間の三角関手
$a \subset C$: generating subcategory

(1) 任意の $X, Y \in a$ と $i \in \mathbb{Z}$ に対して、$\mathrm{Hom}_C(X, Y[i]) \to \mathrm{Hom}_{C'}(F(X), F(Y)[i])$ が同型ならば、$F$ は忠実充満
(2) さらに $F(a) \subset C'$ が generating subcategory ならば、$F$ は三角圏の同値

(1)
$X \in a(r)$, $Y \in a(s)$ に対して、$\mathrm{Hom}_C(X, Y) \to \mathrm{Hom}_{C'}(F(X), F(Y))$ が全単射を示す。まず、$r = 0$ の場合を示す。$s$ に関する帰納法を使う。$s = 0$ の場合は明らか。$s > 0$ とする。$P, Q \in a(s - 1)$ と特三角 $P \to Q \to Y \to P[1]$ が存在する。$F(P) \to F(Q) \to F(Y) \to F(P)[1]$ も特三角だから、コホモロジー関手 $\mathrm{Hom}_C(X, -)$, $\mathrm{Hom}_{C'}(F(X), -)$ を適用して

$$
\begin{array}{ccccccccc}
  \mathrm{Hom}_C(X, P) &\to& \mathrm{Hom}_C(X, Q) &\to& \mathrm{Hom}_C(X, Y) &\to& \mathrm{Hom}_C(X, P[1]) &\to& \mathrm{Hom}_C(X, Q[1]) \\
  \downarrow{\scriptsize{\sim}} && \downarrow{\scriptsize{\sim}} && \downarrow && \downarrow{\scriptsize{\sim}} && \downarrow{\scriptsize{\sim}} \\
  \mathrm{Hom}_{C'}(F(X), F(P)) &\to& \mathrm{Hom}_{C'}(F(X), F(Q)) &\to& \mathrm{Hom}_{C'}(F(X), F(Y)) &\to& \mathrm{Hom}_{C'}(F(X), F(P)[1]) &\to& \mathrm{Hom}_{C'}(F(X), F(Q)[1])
\end{array}
$$

5 lemma から中央の射も全単射。$r > 0$ とする。$U, V \in a(r - 1)$ と特三角 $U \to V \to X \to U[1]$ が存在する。$F(U) \to F(V) \to F(X) \to F(U)[1]$ も特三角だから、コホモロジー関手 $\mathrm{Hom}_C(-, Y)$, $\mathrm{Hom}_{C'}(-, F(Y))$ を適用して

$$
\begin{array}{ccccccccc}
  \mathrm{Hom}_C(V[1], Y) &\to& \mathrm{Hom}_C(U[1], Y) &\to& \mathrm{Hom}_C(X, Y) &\to& \mathrm{Hom}_C(V, Y) &\to& \mathrm{Hom}_C(U, Y) \\
  \downarrow{\scriptsize{\sim}} && \downarrow{\scriptsize{\sim}} && \downarrow && \downarrow{\scriptsize{\sim}} && \downarrow{\scriptsize{\sim}} \\
  \mathrm{Hom}_{C'}(F(V)[1], F(Y)) &\to& \mathrm{Hom}_{C'}(F(U)[1], F(Y)) &\to& \mathrm{Hom}_{C'}(F(X), F(Y)) &\to& \mathrm{Hom}_{C'}(F(V), F(Y)) &\to& \mathrm{Hom}_{C'}(F(U), F(Y))
\end{array}
$$

5 lemma から中央の射も全単射

(2)
$F$ が本質的全射なことを示せば良い。$X \in F(a)(r)$ とする。$r$ に関する帰納法を使う。$r = 0$ の場合は明らか。$r > 0$ とする。$P, Q \in F(a)(r - 1)$ と特三角 $P \to Q \to X \to P[1]$ が存在する。$\tilde{P}, \tilde{Q} \in C$ が存在して、$P \simeq F(\tilde{P}), Q \simeq F(\tilde{Q})$。$F$ は充満関手だから $P \to Q$ に対応する $\tilde{P} \to \tilde{Q}$ がある。特三角 $\tilde{P} \to \tilde{Q} \to \tilde{X} \to \tilde{P}[1]$ に延長する。$P \to Q \to F(\tilde{X}) \to P[1]$ は特三角だから、$X \simeq F(\tilde{X})$

# 加法圏の局所化

https://zenn.dev/link/comments/8906eaea7a523b

$C$: 加法圏
積閉集合 $S \subset \mathrm{mor}(C)$ は right denominator set だとする。$C_S$ は加法圏で、$Q: C \to C_S$ は加法的関手

$$
Q(a_1)Q(s)^{-1} + Q(a_2)Q(s)^{-1} \coloneqq Q(a_1 + a_2)Q^{-1}(s)
$$

と定義する。Well-defined なことを確かめる。$Q(a_i)Q(s)^{-1} = Q(a_i')Q(s')^{-1}$ とする。$Q(s)^{-1}Q(s') = Q(b)Q(t)^{-1}$ と表せる。$Q(sb) = Q(s't)$ だから、$b, t$ を取り替えれば、$sb = s't$ として良い。$u \coloneqq sb = s't \in S$ とおく。$Q(s)Q(b)Q(u)^{-1} = 1$ だから、$Q(a_i)Q(s)^{-1} = Q(a_ib)Q(u)^{-1}$。また、$Q(a_i')Q(s')^{-1} = Q(a_i't)Q(u)^{-1}$。よって、$Q(a_ib) = Q(a_i't)$ だから、$v_i \in S$ が存在して、$a_ibv_i = a_i'tv_i$。$Q(v_1)^{-1}Q(v_2) = Q(c)Q(v)^{-1}$ と表せる。$w \coloneqq v_1c = v_2v \in S$ として良い

$$
\begin{aligned}
  Q(a_1 + a_2)Q^{-1}(s) &= Q(a_1b + a_2b)Q^{-1}(u) \\
  &= Q(a_1bv_1c + a_2bv_2v)Q^{-1}(uw) \\
  &= Q(a_1'tv_1c + a_2'tv_2v)Q^{-1}(s'tw) \\
  &= Q(a_1' + a_2')Q^{-1}(s')
\end{aligned}
$$

# 三角圏の局所化

https://stacks.math.columbia.edu/tag/05RA

$C$: 三角圏
$\mathcal{N} \subset C$: 零対象を含み同型と整数シフトと $\mathrm{cone}$ で閉じた充満部分圏

$S_\mathcal{N} \coloneqq \{ f: X \to Y \mid \mathrm{cone}(f) \in \mathcal{N} \}$

八面体公理から、$S_\mathcal{N}$ は積閉

$S_\mathcal{N}$ は left and right denominator set

Right denominator set になることのみ示す

(D1)
射 $a: X \to Z$ と $S_\mathcal{N}$ の射 $s: Y \to Z$ を考える。$N \in \mathcal{N}$ と特三角 $Y \xrightarrow{s} Z \xrightarrow{p} N \to Y[1]$ が存在する。特三角 $K \xrightarrow{t} X \xrightarrow{pa} N \to K[1]$ をとる。$t \in S_\mathcal{N}$ かつ $p(at) = 0$。$Y \xrightarrow{s} Z \xrightarrow{p} N \to Y[1]$ に $\mathrm{Hom}(K, -)$ を適用すると

$$
\mathrm{Hom}_C(K, Y) \xrightarrow{s_*} \mathrm{Hom}_C(K, Z) \xrightarrow{p_*} \mathrm{Hom}_C(K, N)
$$

は完全。よって、$b: K \to Y$ が存在して、$at = sb$

(D2)
射 $a: X \to Y$ と $S_\mathcal{N}$ の射 $s: Y \to Z$ は $sa = 0$ を満たすとする。$N \in \mathcal{N}$ と特三角 $Y \xrightarrow{s} Z \to N \xrightarrow{c} Y[1]$ が存在する。$\mathrm{Hom}_C(X, -)$ を適用すると

$$
\mathrm{Hom}_C(X, N[-1]) \xrightarrow{c[-1]_*} \mathrm{Hom}_C(X, Y) \xrightarrow{s_*} \mathrm{Hom}_C(X, Z)
$$

は完全。よって、$p: X \to N[-1]$ が存在して、$a = c[-1]p$。$K \xrightarrow{t} X \xrightarrow{p} N[-1] \to K[1]$ と延長すると、$t \in S_\mathcal{N}$ かつ $at = c[-1]pt = 0$

加法圏 $C / \mathcal{N} \coloneqq C_{S_\mathcal{N}}$ と加法的関手 $Q: C \to C / \mathcal{N}$ ができる

$C / \mathcal{N}$ は三角圏で、$Q: C \to C / \mathcal{N}$ は三角関手

$\mathcal{N}$ は整数シフトで閉じているから、加法圏の圏同型 $T_{C / \mathcal{N}}: C / \mathcal{N} \to C / \mathcal{N}$ が誘導される。$C / \mathcal{N}$ の特三角を、$C$ の特三角の $Q$ による像と同型な三角と定義する

(TR1)
$S_\mathcal{N}$ の射 $s: Z \to X$ と射 $a: Z \to Y$ を考える。$C$ 内の特三角 $Z \xrightarrow{a} Y \xrightarrow{b} W \xrightarrow{c} Z[1]$ から $C / \mathcal{N}$ 内の図式

$$
\begin{array}{ccccccc}
  Z &\xrightarrow{Q(a)}& Y &\xrightarrow{Q(b)}& W &\xrightarrow{Q(c)}& Z[1] \\
  \downarrow{\scriptsize{Q(s)}} && \parallel && \parallel && \downarrow{\scriptsize{Q(s)[1]}} \\
  X &\xrightarrow{Q(a)Q(s)^{-1}}& Y &\xrightarrow{Q(b)}& W &\xrightarrow{Q(s)[1] \circ Q(c)}& X[1]
\end{array}
$$

ができる

(TR2) 明らか

(TR3)
$C / \mathcal{N}$ の可換図式

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \uparrow{\scriptsize{s}} && \uparrow{\scriptsize{t}} &&&& \\
  X'' && Y'' &&&& \\
  \downarrow{\scriptsize{a}} && \downarrow{\scriptsize{b}} &&&& \\
  X' &\to& Y' &\to& Z' &\to& X'[1]
\end{array}
$$

を考える。$s, a$ を取り替えると、左上は $C$ 内で可換な図式

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \uparrow{\scriptsize{s}} && \uparrow{\scriptsize{t}} &&&& \\
  X'' &\xrightarrow{c}& Y'' &&&& \\
  \downarrow{\scriptsize{a}} && \downarrow{\scriptsize{b}} &&&& \\
  X' &\to& Y' &\to& Z' &\to& X'[1]
\end{array}
$$

ができる。さらに、$s, c, a$ を取り替えれば、左下も $C$ 内で可換として良い。$C$ 内で延長すれば

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \uparrow{\scriptsize{s}} && \uparrow{\scriptsize{t}} && \uparrow{\scriptsize{f}} && \uparrow{\scriptsize{s[1]}} \\
  X'' &\xrightarrow{c}& Y'' &\to& Z'' &\to& X''[1] \\
  \downarrow{\scriptsize{a}} && \downarrow{\scriptsize{b}} && \downarrow{\scriptsize{g}} && \downarrow{\scriptsize{a[1]}} \\
  X' &\to& Y' &\to& Z' &\to& X'[1]
\end{array}
$$

ができる。任意の $E \in C$ に対して、$\mathrm{Hom}_{C / \mathcal{N}}(E, -): C \to \mathsf{Ab}$ がコホモロジー的なことを示せば、5 lemma と米田の補題から $f$ が $C / \mathcal{N}$ の同型になることがわかる。$L \xrightarrow{l} M \xrightarrow{m} N \to L[1]$ は $C$ の特三角だとする。$Q(p)Q(u)^{-1}: E \to M$ は $Q(m)Q(p)Q(u)^{-1} = 0$ を満たすとする。$Q(mp) = 0$ だから、$v \in S_\mathcal{N}$ が存在して $m(pv) = 0$。よって、$q$ が存在して $pv = lq$

$$
Q(p)Q(u)^{-1} = Q(pv)Q(uv)^{-1} = Q(lq)Q(uv)^{-1} = Q(l)(Q(q)Q(uv)^{-1})
$$

(MV)
$X \xrightarrow{x} Y \xrightarrow{y} Z' \xrightarrow{z} X[1]$ を $C$ の特三角とし、射 $a: Y \to W$ と $S_\mathcal{N}$ の射 $s: Z \to W$ を考える。行が特三角の $C$ 内の図式

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z' &\to& X[1] \\
  \parallel && \downarrow{\scriptsize{a}} && \downarrow{\scriptsize{g}} && \parallel \\
  X &\xrightarrow{ax}& W &\xrightarrow{y'}& Y' &\xrightarrow{z'}& X[1]
\end{array}
$$

が存在して、$Y \to W \oplus Z' \xrightarrow{(y', -g)} Y' \xrightarrow{x[1] \circ z'} Y[1]$ は特三角。$C / \mathcal{N}$ 内で

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z' &\to& X[1] \\
  \parallel && \downarrow && \downarrow && \parallel \\
  X &\xrightarrow{Q(ax)}& W &\to& Y' &\to& X[1] \\
  \parallel && \uparrow && \parallel && \parallel \\
  X &\xrightarrow{Q(s)^{-1}Q(a)Q(x)}& Z &\xrightarrow{Q(y's)}& Y' &\to& X[1]
\end{array}
$$

$$
\begin{array}{ccccccc}
  Y &\to& W \oplus Z' &\xrightarrow{(Q(y'), -Q(g))}& Y' &\xrightarrow{Q(x[1] \circ z')}& Y[1] \\
  \parallel && \uparrow{\scriptsize{\begin{pmatrix}
    Q(s) & 0 \\
    0 & 1
  \end{pmatrix}}} && \parallel && \parallel \\
  Y &\xrightarrow{\begin{pmatrix}
    Q(s)^{-1}Q(a) \\
    Q(y)
  \end{pmatrix}}& Z \oplus Z' &\xrightarrow{(Q(y's), -Q(g))}& Y' &\xrightarrow{Q(x[1] \circ z')}& Y[1]
\end{array}
$$

$X \in C$ に対して、$C / \mathcal{N}$ 内で $X \simeq 0$ $\Leftrightarrow$ ある $N \in \mathcal{N}$ が存在して、$X$ は $N$ の直和因子

$\Rightarrow$ を示す。$Q(\mathrm{id}_X) = 0$ だから、ある $W$ が存在して、$0: W \to X$ は $S_\mathcal{N}$ の射。$N \in \mathcal{N}$ と特三角 $W \xrightarrow{0} X \to N \to W[1]$ が存在する。よって、$N \simeq X \oplus W[1]$

三角関手 $F: C \to E$ が任意の $N \in \mathcal{N}$ に対して $F(N) \simeq 0$ を満たせば、三角関手 $C / \mathcal{N} \to E$ が一意的に存在して

$$
\begin{array}{ccc}
  C &\xrightarrow{Q}& C / \mathcal{N} \\
  & \searrow{\scriptsize{F}} & \downarrow \\
  && E
\end{array}
$$

$F: C \to A$ をコホモロジー関手とする。$N_F \coloneqq \{ X \in C \mid F(X[i]) = 0 \ (i \in \mathbb{Z}) \} \subset C$ は零対象を含み同型と整数シフトと $\mathrm{cone}$ で閉じた充満部分圏

# Rickard 同値

$A$: Frobenius Abel 圏
$\mathcal{I} \subset A$: 単射的対象がなす充満部分圏

$$
\Phi: \underline{A} \to D^b(A) / K^b(\mathcal{I})
$$

は三角圏の同値

[$\Phi$ が三角関手になること]
$\Phi$ が加法的関手として定まることは容易。$X \in A$ とする。$A$ の短完全列 $0 \to X \to I_X \to T_{\underline{A}}X \to 0$ から $D^b(A)$ の特三角 $X \to I_X \to T_{\underline{A}}X \xrightarrow{\alpha_X} X[1]$ が誘導される。$D^b(A) / K^b(\mathcal{I})$ 内では $I_X \simeq 0$ だから、$D^b(A) / K^b(\mathcal{I})$ 内で $-\alpha_X: T_{\underline{A}}X \xrightarrow{\sim} X[1]$。次に、$\Phi$ が特三角を保つことを示す。$f: X \to Y$ とする。押し出しによる図式

$$
\begin{array}{ccccccccc}
  0 &\to& X &\to& I_X &\to& T_{\underline{A}}X &\to& 0 \\
  && \downarrow{\scriptsize{f}} && \downarrow && \parallel && \\
  0 &\to& Y &\to& C_f &\xrightarrow{p}& T_{\underline{A}}X &\to& 0
\end{array}
$$

で $\underline{A}$ の特三角 $X \xrightarrow{f} Y \to C_f \xrightarrow{p} T_{\underline{A}}X$ を定義した。$X \xrightarrow{f} Y \to C_f \xrightarrow{-\alpha_X \circ p} X[1]$ が $D^b(A) / K^b(\mathcal{I})$ の特三角になることを示せば良い。まず、$D^b(A)$ 内で

$$
\begin{array}{ccccccc}
  X &\to& I_X &\to& T_{\underline{A}}X &\xrightarrow{\alpha_X}& X[1] \\
  \downarrow{\scriptsize{f}} && \downarrow && \parallel && \downarrow{\scriptsize{f[1]}} \\
  Y &\to& C_f &\xrightarrow{p}& T_{\underline{A}}X &\to& Y[1]
\end{array}
$$

回転した $Y \to C_f \xrightarrow{-\alpha_X \circ p} X[1] \xrightarrow{-f[1]} Y[1]$ が $D^b(A) / K^b(\mathcal{I})$ の特三角になることを示せば良い

$$
\begin{array}{ccccccc}
  Y &\to& C_f &\xrightarrow{-\alpha_X \circ p}& X[1] &\xrightarrow{-f[1]}& Y[1] \\
  \parallel && \parallel && \uparrow{\scriptsize{-\alpha_X}} && \parallel \\
  Y &\to& C_f &\xrightarrow{p}& T_{\underline{A}}X &\to& Y[1]
\end{array}
$$

において、下の三角は $D^b(A)$ の特三角

[$\Phi$ の忠実性]
$A$ の射 $f: X \to Y$ は、$D^b(A) / K^b(\mathcal{I})$ で $0$ だとする。$W \in D^b(A)$ と $S_{K^b(\mathcal{I})}$ の射 $s: W \to X$ が存在して、$fs = 0$。$I \in K^b(\mathcal{I})$ と特三角 $W \xrightarrow{s} X \to I \to W[1]$ が存在する。$\mathrm{Hom}_{D^b(A)}(-, Y)$ を考えれば、$f$ は $D^b(A)$ 内で $I$ を経由することがわかる。$I$ は単射的かつ射影的な対象からなるから、$f$ は $K^b(A)$ 内で $I$ を経由する。よって、$f$ は $A$ 内で $I^0$ を経由する

[$\Phi$ の充満性]
$X, Y \in A$ とする。$Z \in D^b(A)$ と $S_{K^b(\mathcal{I})}$ の射 $s: Z \to X$ と射 $a: Z \to Y$ を考える。$I \in K^b(\mathcal{I})$ と特三角 $Z \xrightarrow{s} X \xrightarrow{p} I \to Z[1]$ が存在する。まず、$I^n = 0 \ (n < 0)$ として良いことを示す。$I$ は単射的対象からなるから、$p$ は $K^b(A)$ の射として良い。$K^b(A)$ 内で

$$
\begin{array}{ccc}
  X && \\
  \downarrow{\scriptsize{p'}} & \searrow{\scriptsize{p}} & \\
  I^{\ge 0} &\to& I
\end{array}
$$

と分解する。よって、$D^b(A)$ 内で

$$
\begin{array}{ccccccc}
  I[-1] &\to& Z &\xrightarrow{s}& X &\xrightarrow{p}& I \\
  \uparrow && \uparrow{\scriptsize{f}} && \parallel && \uparrow \\
  I^{\ge 0}[-1] &\to& Z' &\xrightarrow{s'}& X &\xrightarrow{p'}& I^{\ge 0}
\end{array}
$$

$s'$ は $D^b(A) / K^b(\mathcal{I})$ 内で可逆だから、$Q(s)^{-1} = Q(f)Q(s')^{-1}$。よって、$I^n = 0 \ (n < 0)$ として良い。$Z \xrightarrow{s} X \to I \to Z[1]$ に $\mathrm{Hom}_{D^b(A)}(-, Y)$ を適用すると、$I$ は射影的対象からなるから

$$
\mathrm{Hom}_A(X, Y) \xrightarrow{s^*} \mathrm{Hom}_{D^b(A)}(Z, Y) \to \mathrm{Hom}_{D^b(A)}(I[-1], Y) = \mathrm{Hom}_{K^b(A)}(I[-1], Y) = 0
$$

よって、$A$ の射 $\tilde{a}: X \to Y$ が存在して、$\tilde{a}s = a$ であり、$Q(a)Q(s)^{-1} = Q(\tilde{a})$

[$\Phi$ が本質的全射なこと]
$A \subset D^b(A)$ が generating subcategory なことから従う

# 主定理

$A$: 体 $k$ 上の有限次元代数
三角関手

$$
F: D^b(A\text{--}\mathrm{mod}) \to D^b(\hat{A}\text{--}\mathrm{mod}) \to D^b(\hat{A}\text{--}\mathrm{mod}) / K^b({}_{\hat{A}}\mathcal{I}) \xleftarrow{\sim} \hat{A}\text{--}\underline{\mathrm{mod}}
$$

は忠実充満。$\mathrm{gl. dim} A < \infty$ ならば、$F$ は三角圏の同値

[$F$ の忠実充満性]
$A\text{--}\mathrm{mod} \subset D^b(A\text{--}\mathrm{mod})$ は generating subcategory だから、任意の $X, Y \in A\text{--}\mathrm{mod}$ と $i \in \mathbb{Z}$ に対して、$\mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(X, Y[i]) \to \underline{\mathrm{Hom}}_{\hat{A}}(X, T_{\hat{A}}^iY)$ が同型になることを示せば良い。$i < 0$ の場合は、両辺とも $0$ なことから従う。残りは帰納法で示す。$i = 0$ の場合は、$A\text{--}\mathrm{mod} \to \hat{A}\text{--}\underline{\mathrm{mod}}$ が忠実充満なことから従う。$i \ge 1$ とする。$A\text{--}\mathrm{mod}$ の完全列 $0 \to Y \to I \to C \to 0$ で $I$ が単射的なものを取る。$D^b(A\text{--}\mathrm{mod})$ の特三角 $Y \to I \to C \to Y[1]$ に $\mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(X, -)$ を、$\hat{A}\text{--}\underline{\mathrm{mod}}$ の特三角 $Y \to I \to C \to T_{\hat{A}}Y$ に $\underline{\mathrm{Hom}}_{\hat{A}}(X, -)$ を適用すると

$$
\begin{array}{ccccccc}
  \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(X, I[i - 1]) &\to& \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(X, C[i - 1]) &\to& \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(X, Y[i]) &\to& \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(X, I[i]) = 0 \\
  \downarrow{\scriptsize{\sim}} && \downarrow{\scriptsize{\sim}} && \downarrow && \downarrow \\
  \underline{\mathrm{Hom}}_{\hat{A}}(X, T_{\hat{A}}^{i - 1}I) &\to& \underline{\mathrm{Hom}}_{\hat{A}}(X, T_{\hat{A}}^{i - 1}C) &\to& \underline{\mathrm{Hom}}_{\hat{A}}(X, T_{\hat{A}}^iY) &\to& \underline{\mathrm{Hom}}_{\hat{A}}(X, T_{\hat{A}}^iI) = 0
\end{array}
$$

よって、5 lemma から従う

[$\mathrm{gl. dim} A < \infty$ ならば、$F$ が本質的全射なこと]
$\mathrm{gl. dim} A < \infty$ だから、$A\text{--}\mathrm{mod} \subset \hat{A}\text{--}\underline{\mathrm{mod}}$ は generating subcategory

# Grothendieck 群

$a$: Abel 圏
$a$ の同型類で生成される自由 Abel 群を関係式たち $[X] - [Y] + [Z]$ ($0 \to X \to Y \to Z \to 0$ は短完全列) で割った Abel 群を $K_0(a)$ で表す

$C$: 三角圏
$C$ の同型類で生成される自由 Abel 群を関係式たち $[X] - [Y] + [Z]$ ($X \to Y \to Z \to X[1]$ は特三角) で割った Abel 群を $K_0(C)$ で表す

$[X] - [Y] + [Z] = 0$, $[Y] - [Z] + [X[1]] = 0$ だから、$[X[1]] = -[X]$

[Lem]
$a$: Abel 圏

$$
K_0(a) \xrightarrow{\sim} K_0(D^b(a))
$$

逆写像が $K_0(D^b(a)) \ni [X] \mapsto \sum_i (-1)^i[X^i] = \sum_i (-1)^i[H^i(X)] \in K_0(a)$ で与えられることを示す。$X = (0 \to X^p \to \cdots \to X^q \to 0) \in D^b(a)$ に対して、$[X] = \sum_i (-1)^i[X^i]$ が成り立つことを示す。$p = q$ の場合は明らか。$q > p$ とする。短完全列 $0 \to X^q[-q] \to X \to X^{\le q - 1} \to 0$ があることから従う

$A$: 体 $k$ 上の有限次元代数
$P(i) = Ae_i \ (1 \le i \le n)$: $A$ の PIM の完全代表系
対応する単純加群を $S(i)$ とし、$I(i) \coloneqq D(e_iA)$ とする

$$
K_0(A\text{--}\mathrm{mod}) \simeq \bigoplus_{i = 1}^n \mathbb{Z}[S(i)]
$$

$d_i \coloneqq \mathrm{dim}_k \mathrm{End}_A(S(i))$ とし、$c_{ij} \coloneqq [P(j) : S(i)] = d_i^{-1} \mathrm{dim}_k \mathrm{Hom}_A(P(i), P(j)) = d_i^{-1} \mathrm{dim}_k e_iAe_j$

$$
\begin{aligned}
  [I(i) : S(j)] &= [e_iA : \mathrm{top}(e_jA)] \\
  &= d_j^{-1} \mathrm{dim}_k \mathrm{Hom}_A(e_jA, e_iA) \\
  &= d_j^{-1} \mathrm{dim}_k e_iAe_j \\
  &= d_i c_{ij} d_j^{-1}
\end{aligned}
$$

[Lem]
$\mathrm{gl. dim} A < \infty$ ならば、$(c_{ij}) \in GL_n(\mathbb{Z})$

射影分解を考えれば、$K_0(A\text{--}\mathrm{mod})$ は $P(i) \ (1 \le i \le n)$ で生成されることがわかる

$\mathrm{gl. dim} A < \infty$ のとき

$$
\langle [X], [Y] \rangle \coloneqq \sum_i (-1)^i \mathrm{dim}_k \mathrm{Ext}_A^i(X, Y) \quad (X, Y \in A\text{--}\mathrm{mod})
$$

と定義する

$$
\langle [S(i)], [S(j)] \rangle = [S(i) : P(j)] d_j = (c^{-1})_{ji} d_j
$$

$\langle [X], [Y] \rangle = \sum_l d_l [X : P(l)][Y : S(l)]$ を示せば良い。よって、$\langle [P(i)], [S(j)] \rangle = \delta_{ij} d_i$ を示せば良いが

$$
\langle [P(i)], [S(j)] \rangle = \mathrm{dim}_k \mathrm{Hom}_A(P(i), S(j)) = \delta_{ij} d_i
$$

から従う

また、$K_0(A\text{--}\mathrm{mod}) \simeq K_0(D^b(A\text{--}\mathrm{mod}))$ で

$$
\sum_i (-1)^i \mathrm{dim}_k \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(X, Y[i]) \quad (X, Y \in D^b(A\text{--}\mathrm{mod}))
$$

とも整合的

# 導来同値

https://zenn.dev/link/comments/11750859e44014

[Lem]
$R$: 環
$n \ge 0$

(1) $\mathrm{gl. dim} R \le n$
(2) 任意の有限 $R$ 加群 $M$ に対して、$\mathrm{proj. dim} M \le n$
(3) 任意の有限 $R$ 加群 $M$ に対して、$\mathrm{inj. dim} M \le n$
(4) 任意の有限 $R$ 加群 $M, N$ に対して、$\mathrm{Ext}^{n + 1}(M, N) = 0$

(1) $\Leftrightarrow$ (2), (3) $\Leftrightarrow$ (4), (2) $\Rightarrow$ (4) が成り立つ。$R$ が左 Noether 環ならば、(4) $\Rightarrow$ (2) も成り立つ

(1) $\Leftrightarrow$ (2) は示した。(3) $\Rightarrow$ (4), (2) $\Rightarrow$ (4) は明らか

[(4) $\Rightarrow$ (3)]
$0 \to M \to I^0 \xrightarrow{d^0} I^1 \to \cdots$ を単射的分解とする。$C \coloneqq \mathrm{Im} d_{n - 1} = \mathrm{Ker} d_n$ とする。任意のイデアル $I \subset R$ に対して、$\mathrm{Ext}^1_R(R / I, C) = \mathrm{Ext}^{n + 1}_R(R / I, M) = 0$。よって、$C$ は単射的

[$R$ が左 Noether 環ならば、(4) $\Rightarrow$ (2)]
射影分解 $\cdots \to P^{-1} \to P^0 \xrightarrow{d^0} M \to 0$ で、$P^i$ が有限生成なものが存在する。$K \coloneqq \mathrm{Ker} d_{-n + 1} = \mathrm{Im} d_{-n}$ とする。任意の有限 $R$ 加群 $N$ に対して、$\mathrm{Ext}^1_R(K, N) = \mathrm{Ext}^{n + 1}_R(M, N) = 0$。短完全列 $0 \to L \to Q \xrightarrow{s} K \to 0$ で、$Q$ が有限射影的なものを取る。$\mathrm{Hom}_A(K, -)$ を考えれば、$\mathrm{Hom}_A(K, Q) \xrightarrow{s_*} \mathrm{Hom}_A(K, K) \to \mathrm{Ext}_A^1(K, L) = 0$。よって、短完全列 $0 \to L \to Q \to K \to 0$ は分裂し、$K$ は射影的

$k$: 体
$A, B$: 有限次元 $k$ 代数
$k$ 線形三角圏として

$$
D^b(A\text{--}\mathrm{mod}) \simeq D^b(B\text{--}\mathrm{mod})
$$

とする

[Lem]
$\mathrm{gl. dim} A < \infty$ ならば、$\mathrm{gl. dim} B < \infty$

任意の単純 $B$ 加群 $S, T$ に対して、ある $n_{ST} \ge 0$ が存在して、$\mathrm{Ext}^{n + 1}(S, T) = 0 \ (n \ge n_{ST})$ が成り立つことを示せば良い。$G: D^b(B\text{--}\mathrm{mod}) \xrightarrow{\sim} D^b(A\text{--}\mathrm{mod})$ とおく。任意の $X, Y \in D^b(A\text{--}\mathrm{mod})$ に対して、ある $n_{XY} \ge 0$ が存在して、$\mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(X, Y[n + 1]) = 0 \ (n \ge n_{XY})$ が成り立つ。よって、$n \ge G(S)G(T)$ ならば

$$
\begin{aligned}
  \mathrm{Ext}_B^{n + 1}(S, T) &\simeq \mathrm{Hom}_{D^b(B\text{--}\mathrm{mod})}(S, T[n + 1]) \\
  &\simeq \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(G(S), G(T)[n + 1]) \\
  &\simeq 0
\end{aligned}
$$

[Lem]
$\mathrm{gl. dim} A < \infty$ ならば、pairing も含めて

$$
K_0(A\text{--}\mathrm{mod}) \simeq K_0(B\text{--}\mathrm{mod})
$$

特に、単純 $A$ 加群の同型類の個数と単純 $B$ 加群の同型類の個数は一致する

# $\varphi_M$

$A$: 体 $k$ 上の有限次元代数
$M \in A\text{--}\mathrm{mod}$
$\mathrm{add}M \subset A\text{--}\mathrm{mod}$ で $M^n$ の直和因子たちがなす充満部分圏とする

$$
\varphi_M: K^b(\mathrm{add}M) \to D^b(A\text{--}\mathrm{mod})
$$

[Lem]
$\mathrm{Ext}_A^i(M, M) = 0 \ (i > 0)$ ならば、$\varphi_M$ は忠実充満

$M = (0 \to M^a \to \cdots \to M^b \to 0), M' = (0 \to M'^c \to \cdots \to M'^d \to 0) \in K^b(\mathrm{add}M)$ とする。$\varphi_M: \mathrm{Hom}_{K^b(\mathrm{add}M)}(M, M') \to \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(M, M')$ が全単射を示せば良い。まず、$c = d$ とする。$b - a$ に関する帰納法を使う。まず、$b = a$ とする。$a = c$ ならば両辺ともに $\mathrm{Hom}_A(M^a, M'^a)$ に同型で、$a \ne c$ ならば両辺ともに $0$。次に、$b > a$ とする。項別に分裂する短完全列 $0 \to M^b[-b] \to M \to M^{\le b - 1} \to 0$ から誘導される $K^b(\mathrm{add}M)$ の特三角

$$
M^b[-b] \to M \to M^{\le b - 1} \to M^b[-b + 1]
$$

にコホモロジー関手 $\mathrm{Hom}_{K^b(\mathrm{add}M)}(-, M')$, $\mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(-, M')$ を適用すると

$$
\begin{array}{ccccccccc}
  \mathrm{Hom}_{K^b(\mathrm{add}M)}(M^b[-b + 1], M') &\to& \mathrm{Hom}_{K^b(\mathrm{add}M)}(M^{\le b - 1}, M') &\to& \mathrm{Hom}_{K^b(\mathrm{add}M)}(M, M') &\to& \mathrm{Hom}_{K^b(\mathrm{add}M)}(M^b[-b], M') &\to& \mathrm{Hom}_{K^b(\mathrm{add}M)}(M^{\le b - 1}[-1], M') \\
  \downarrow{\scriptsize{\sim}} && \downarrow{\scriptsize{\sim}} && \downarrow && \downarrow{\scriptsize{\sim}} && \downarrow{\scriptsize{\sim}} \\
  \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(M^b[-b + 1], M') &\to& \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(M^{\le b - 1}, M') &\to& \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(M, M') &\to& \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(M^b[-b], M') &\to& \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(M^{\le b - 1}[-1], M')
\end{array}
$$

よって、中央の射も同型。$c < d$ の場合も同様

$X \in A\text{--}\mathrm{mod}$ に対して、$M\text{--}\mathrm{codim}(X) \le s$ とは、完全列

$$
0 \to X \to M^0 \to M^1 \to \cdots \to M^s \to 0
$$

で、$M^i \in \mathrm{add}M$ なものが存在することをいう

[Lem]
$\mathrm{Ext}^i_A(M, M) = 0 \ (i > 0)$ とする。$X \in A\text{--}\mathrm{mod}$ が $M\text{--}\mathrm{codim}(X) < \infty$ を満たすとすると

$$
M\text{--}\mathrm{codim}(X) \le \mathrm{proj. dim} M
$$

$0 \to X \to M^0 \to M^1 \to \cdots \to M^s \to 0$ を $\mathrm{add}M$ による分解とする。$\mathrm{Hom}_A(M, -)$ を考えれば、$\mathrm{Ext}_A^j(M, Z^{i + 1}) \simeq \mathrm{Ext}_A^{j + 1}(M, Z^i) \ (j \ge 1)$。$s > \mathrm{proj. dim} M$ ならば

$$
\mathrm{Ext}_A^1(M, Z^{s - 1}) \simeq \mathrm{Ext}_A^s(M, Z^0) = \mathrm{Ext}_A^s(M, X) = 0
$$

$\mathrm{Ext}_A^1(M^s, Z^{s - 1}) = 0$ だから、$0 \to Z^{s - 1} \to M^{s - 1} \to M^s \to 0$ は分裂し、$M\text{--}\mathrm{codim}(X) \le s - 1$ がわかる

[Lem]
$\mathrm{Ext}^i_A(M, M) = 0 \ (i > 0)$ かつ $M\text{--}\mathrm{codim}({}_AA) < \infty$ とする。$P \in {}_A\mathcal{P}$ に対して

$$
M\text{--}\mathrm{codim}(P) \le M\text{--}\mathrm{codim}({}_AA)
$$

まず、$B \coloneqq \mathrm{End}_A(M)$ とする。$M$ は $A \otimes_k B$ 加群

$$
\begin{aligned}
  \tilde{F} &\coloneqq \mathrm{Hom}_A(-, M): (A\text{--}\mathrm{mod})^\mathrm{op} \to B\text{--}\mathrm{mod} \\
  \tilde{G} &\coloneqq \mathrm{Hom}_B(-, {}_BM): (B\text{--}\mathrm{mod})^\mathrm{op} \to A\text{--}\mathrm{mod}
\end{aligned}
$$

${}_A\mathcal{P} = \mathrm{add}{}_AA$, ${}_B\mathcal{P} = \mathrm{add}{}_BB$ だが、以下が成り立つ

(1) $\tilde{F}, \tilde{G}$ によって、$\mathrm{add}M$ と ${}_B\mathcal{P}$ は反変圏同値
(2) $\tilde{F}, \tilde{G}$ によって、${}_A\mathcal{P}$ と $\mathrm{add}{}_BM$ は反変圏同値
(3) $X \in A\text{--}\mathrm{mod}$ の $\mathrm{add}M$ による分解 $0 \to X \to M^0 \to \cdots \to M^s \to 0$ に $\tilde{F}$ を適用すると、$\tilde{F}(X)$ の射影分解

$$
0 \to \tilde{F}(M^s) \to \cdots \to \tilde{F}(M^0) \to \tilde{F}(X) \to 0
$$

ができる
(4) $Y \in B\text{--}\mathrm{mod}$ の射影分解 $0 \to Q_t \to \cdots \to Q_0 \to Y \to 0$ に対して、$\mathrm{Ext}_B^i(Y, {}_BM) = 0 \ (i > 0)$ ならば、$\tilde{G}$ を適用すると、$\tilde{G}(Y)$ の $\mathrm{add}M$ による分解

$$
0 \to \tilde{G}(Y) \to \tilde{G}(Q_0) \to \cdots \to \tilde{G}(Q_t) \to 0
$$

ができる

(1) $\tilde{F}(M) \simeq {}_BB$, $\tilde{G}({}_BB) \simeq M$ から従う
(4) 容易
(3) $\tilde{F}$ を適用すると、$\mathrm{Ext}_A^j(Z^i, M) \simeq \mathrm{Ext}_A^{j + 1}(Z^{i + 1}, M) \ (j \ge 1)$。よって、$\mathrm{Ext}_A^1(Z^i, M) = 0$
(2) $\tilde{F}({}_AA) \simeq {}_BM$。$\tilde{G}({}_BM) \simeq {}_AA$ を示す。まず、自然変換 $\eta_N: N \to \tilde{G}(\tilde{F}(N)) = \mathrm{Hom}_B(\mathrm{Hom}_A(N, M), {}_BM)$ を $\eta_N(n) \coloneqq (\varphi \mapsto \varphi(n))$ で定義する。${}_AA$ の $\mathrm{add}M$ による分解 $0 \to {}_AA \to M^0 \to \cdots \to M^s \to 0$ を取る。(3) から

$$
0 \to \tilde{F}(M^s) \to \cdots \to \tilde{F}(M^0) \to {}_BM \to 0
$$

は射影分解。$\tilde{G}$ は左完全だから

$$
0 \to \tilde{G}({}_BM) \to M^0 \to M^1
$$

は完全

$$
\begin{array}{ccccccc}
  0 &\to& {}_AA &\to& M^0 &\to& M^1 \\
  && \downarrow && \parallel && \parallel \\
  0 &\to& \tilde{G}({}_BM) &\to& M^0 &\to& M^1
\end{array}
$$

から ${}_AA \xrightarrow{\sim} \tilde{G}({}_BM)$

$\tilde{F}({}_AA) = {}_BM$ だから、(3) から

$$
\mathrm{proj. dim} {}_BM \le M\text{--}\mathrm{codim}({}_AA) < \infty
$$

${}_AA$ の $\mathrm{add}M$ による分解から得られる ${}_BM$ の射影分解に $\tilde{G}$ を適用すると、元の ${}_AA$ の $\mathrm{add}M$ による分解に戻るから、$\mathrm{Ext}_B^i({}_BM, {}_BM) = 0 \ (i > 0)$。$\tilde{F}(P) \in \mathrm{add}{}_BM$ だから、$\mathrm{Ext}_B^i(\tilde{F}(P), {}_BM) = 0 \ (i > 0)$ かつ

$$
\mathrm{proj. dim} \tilde{F}(P) \le \mathrm{proj. dim} {}_BM
$$

最後に、(4) から $M\text{--}\mathrm{codim}(P) \le \mathrm{proj. dim} \tilde{F}(P)$

[Lem]
$\mathrm{Ext}_A^i(M, M) = 0 \ (i > 0)$ かつ $M\text{--}\mathrm{codim}({}_AA) < \infty$ とする。$B \coloneqq \mathrm{End}_A(M)$ とすると

$$
\mathrm{proj. dim} {}_BM \le M\text{--}\mathrm{codim}({}_AA) \le \mathrm{proj. dim} M
$$

[Lem]
$\mathrm{gl. dim} A < \infty$ かつ $\mathrm{Ext}_A^i(M, M) = 0 \ (i > 0)$ かつ $M\text{--}\mathrm{codim}({}_AA) < \infty$ とする

$$
\varphi_M: K^b(\mathrm{add}M) \to D^b(A\text{--}\mathrm{mod})
$$

は三角圏の同値

$\varphi_M$ が本質的全射なことを示せば良い。$\mathrm{gl. dim} A < \infty$ だから、${}_A\mathcal{P} \subset D^b(A\text{--}\mathrm{mod})$ は generating subcategory。$P \in {}_A\mathcal{P}$ とする。$M\text{--}\mathrm{codim}(P) < \infty$ だから、$P$ の $\mathrm{add}M$ による分解

$$
0 \to P \to M^0 \to \cdots \to M^s \to 0
$$

が存在する。よって、$P \to (0 \to M^0 \to \cdots \to M^s \to 0)$ は擬同型

# $K^-(\mathrm{add}M)$

[Lem]
$\mathrm{proj. dim} M < \infty$ かつ $\mathrm{Ext}_A^i(M, M) = 0 \ (i > 0)$ とする。$N \in K^-(\mathrm{add}M)$ が acyclic ならば、$K^-(\mathrm{add}M)$ 内で $N \simeq 0$

全ての $0 \to Z^i \to N^i \to Z^{i + 1} \to 0$ が分裂することを示せば良い。$\mathrm{Hom}_A(M, -)$ を適用すると、$\mathrm{Ext}_A^j(M, Z^{i + 1}) \simeq \mathrm{Ext}_A^{j + 1}(M, Z^i) \ (j \ge 1)$。$\mathrm{proj. dim} M < \infty$ だから、$\mathrm{Ext}^1(M, Z^i) = 0$。$i$ が十分大きい場合に分裂することは明らか。$i$ まで示せたとする。$Z^i \in \mathrm{add}M$ だから、$\mathrm{Ext}^1(Z^i, Z^{i - 1}) = 0$。よって、$0 \to Z^{i - 1} \to M^i \to Z^i \to 0$ も分裂する

[Lem]
$\mathrm{gl. dim} A < \infty$ かつ $\mathrm{Ext}_A^i(M, M) = 0 \ (i > 0)$ とする。任意の $X \in K^{-, b}(\mathrm{add}M)$ に対して、$X' \in K^b(\mathrm{add}M)$ が存在して、$K^-(\mathrm{add}M)$ 内で $X \simeq X'$

$H^i(X) = 0 \ (i < a)$ とする。$i < a$ に対して、$Z^i = B^i$。$i < a - 1$ に対して、$0 \to Z^i \to X^i \to Z^{i + 1} \to 0$ は完全。$\mathrm{Hom}_A(M, -)$ を適用すると

$$
\mathrm{Ext}_A^j(M, Z^{i + 1}) \simeq \mathrm{Ext}_A^{j + 1}(M, Z^i) \quad (i < a - 1, j \ge 1)
$$

$\mathrm{gl. dim} A < \infty$ だから、$\mathrm{Ext}_A^j(M, Z^i) = 0 \ (i < a, j \ge 1)$。$i < a - 1$ に対して、$0 \to Z^i \to X^i \to Z^{i + 1} \to 0$ は完全だったが、$\mathrm{Hom}_A(-, Z^t) \ (t < a)$ を適用すると

$$
\mathrm{Ext}_A^j(Z^i, Z^t) \simeq \mathrm{Ext}_A^{j + 1}(Z^{i + 1}, Z^t) \quad (t < a, i < a - 1, j \ge 1)
$$

$d \coloneqq \mathrm{gl. dim} A < \infty$ だから、$\mathrm{Ext}_A^1(Z^i, Z^t) = 0 \ (t < a, i < a - d)$。特に、$\mathrm{Ext}^1(Z^{i + 1}, Z^i) = 0 \ (i \le c \coloneqq a - d - 2)$ だから、$0 \to Z^i \to X^i \to Z^{i + 1} \to 0 \ (i \le c)$ は分裂する。よって

$$
\begin{aligned}
  X' &\coloneqq &(0& \to &\overset{c}{Z^{c + 1}}& \to \overset{c + 1}{X^{c + 1}} \to \cdots) \\
  N &\coloneqq (\cdots \to &\overset{c - 1}{X^{c - 1}}& \to &\overset{c}{Z^c}& \to 0)
\end{aligned}
$$

とすれば、$K^-(\mathrm{add}M)$ 内で $X \simeq X' \oplus N$ かつ $N \simeq 0$

# $D^b(A\text{--}\mathrm{mod}) \simeq D^b(\mathrm{mod}\text{--}B)$

$A$: 体 $k$ 上の有限次元代数
$M$: 有限 $A$ 加群
$B \coloneqq \mathrm{End}_A(M)$
$M$ は $A \otimes_k B$ 加群

$$
\begin{aligned}
  F &\coloneqq \mathrm{Hom}_A(M, -): A\text{--}\mathrm{mod} \to \mathrm{mod}\text{--}B \\
  G &\coloneqq - \otimes_B M: \mathrm{mod}\text{--}B \to A\text{--}\mathrm{mod}
\end{aligned}
$$

$F, G$ によって、$\mathrm{add}M$ と $\mathcal{P}_B$ は圏同値

[Lem]
$\mathrm{proj. dim} M < \infty$ かつ $\mathrm{Ext}_A^i(M, M) = 0 \ (i > 0)$ かつ $M\text{--}\mathrm{codim}({}_AA) < \infty$ とする。$F, G$ によって $K^{-, b}(\mathrm{add}M)$ と $K^{-, b}(\mathcal{P}_B)$ は三角圏として同値

まず、$X \in K^{-, b}(\mathrm{add}M)$ とする。$H^i(X) = 0 \ (i < a)$ とする

$$
\cdots \to X^{a - 2} \to X^{a - 1} \to B_X^a \to 0
$$

は $B_X^a$ の $\mathrm{add}M$ による分解。$i < a$ に対して、$0 \to B_X^i \to X^i \to B_X^{i + 1} \to 0$ は完全だから、$\mathrm{Hom}_A(M, -)$ を適用すると、$\mathrm{Ext}^j(M, B_X^{i + 1}) \simeq \mathrm{Ext}^{j + 1}(M, B_X^i) \ (i < a, j \ge 1)$。$\mathrm{proj. dim} M < \infty$ だから、$\mathrm{Ext}_A^1(M, B_X^i) = 0 \ (i \le a)$。短完全列に分解して考えれば

$$
\cdots \to F(X^{a - 2}) \to F(X^{a - 1}) \to F(B_X^a) \to 0
$$

は完全だから、$F(X) \in K^{-, b}(\mathcal{P}_B)$。次に、$P \in K^{-, b}(\mathcal{P}_B)$ とする。$H^i(P) = 0 \ (i < a')$ とすると

$$
\cdots \to P^{a' - 1} \to P^{a'} \to P^{a'} / B_P^{a'} \to 0
$$

は $P^{a'} / B_P^{a'}$ の射影分解。$H^i(G(P)) = \mathrm{Tor}^B_{a' - i}(P^{a'} / B_P^{a'}, {}_BM) \ (i < a')$ だから $\mathrm{proj. dim} {}_BM \le M\text{--}\mathrm{codim}({}_AA) < \infty$ から $G(P) \in K^{-, b}(\mathrm{add}M)$ がわかる

[Lem]
$\mathrm{gl. dim} A < \infty$ かつ $\mathrm{Ext}^i(M, M) = 0 \ (i > 0)$ かつ $M\text{--}\mathrm{codim}({}_AA) < \infty$ とすると

$$
\mathrm{r. gl. dim} B < \infty
$$

単純右 $B$ 加群 $S$ に対して、$\mathrm{proj. dim} S < \infty$ を示せば良い。射影分解

$$
\cdots \to P^{-1} \to P^0 \to S \to 0
$$

を取る。$P \coloneqq (\cdots \to P^{-1} \to P^0 \to 0) \in K^{-, b}(\mathcal{P}_B)$ とする。$G(P) \in K^{-, b}(\mathrm{add}M)$ だから、$X \in K^b(\mathrm{add}M)$ が存在して、$K^-(\mathrm{add}M)$ 内で $G(P) \simeq X$。さらに $F$ で送れば、$K^-(\mathcal{P}_B)$ 内で $P \simeq F(X)$。$X^i = 0 \ (i < a)$ とすると、任意の右 $B$ 加群 $N$ に対して

$$
\mathrm{Ext}_B^i(S, N) \simeq H^i(\mathrm{Hom}_B^\cdot(P, N)) \simeq H^i(\mathrm{Hom}_B^\cdot(F(X), N))
$$

は $i > -a$ で消える

[Thm]
$\mathrm{gl. dim} A < \infty$ かつ $\mathrm{Ext}^i(M, M) = 0 \ (i > 0)$ かつ $M\text{--}\mathrm{codim}({}_AA) < \infty$ とすると

$$
D^b(A\text{--}\mathrm{mod}) \simeq D^b(\mathrm{mod}\text{--}B)
$$

$D^b(A\text{--}\mathrm{mod}) \simeq K^b(\mathrm{add}M) \simeq K^b(\mathcal{P}_B) \simeq D^b(\mathrm{mod}\text{--}B)$

[Lem]
上の射は $\mathbf{R}\mathrm{Hom}_A(M, -): D^b(A\text{--}\mathrm{mod}) \to D^b(\mathrm{mod}\text{--}B)$ と一致する

$X \in K^b(\mathrm{add}M)$ とする。$I \in K^b({}_A\mathcal{I})$ と擬同型 $X \to I$ を取る。$F(X) \to F(I)$ が擬同型を示せば良い

$$
\begin{aligned}
  H^i(F(X)) &\simeq H^i(\mathrm{Hom}_A^\cdot(M, X)) \simeq \mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(M, X[i]) \\
  H^i(F(I)) &\simeq H^i(\mathrm{Hom}_A^\cdot(M, I)) \simeq \mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(M, I[i])
\end{aligned}
$$

だから、$\mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(M, X[i]) \to \mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(M, I[i])$ が同型を示せば良い

$$
\begin{array}{ccc}
  \mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(M, X[i]) &\to& \mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(M, I[i]) \\
  \downarrow{\scriptsize{\sim}} && \downarrow{\scriptsize{\sim}} \\
  \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(M, X[i]) &\xrightarrow{\sim}& \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(M, I[i])
\end{array}
$$

左側が同型なことは、$K^b(\mathrm{add}M) \to D^b(A\text{--}\mathrm{mod})$ が忠実充満なことから従う

逆は、$\otimes^\mathbf{L}_B M: D^b(\mathrm{mod}\text{--}B) \to D^b(A\text{--}\mathrm{mod})$ と一致する

# $D^b(A)$

https://zenn.dev/link/comments/23965a6810b335

$A$: Abel 圏

[Lem]
$D^b(A) \xrightarrow{\sim} D^{-, b}(A)$

本質的全射を示せば良い。$X \in D^{-, b}(A)$ とし、$H^i(X) = 0 \ (i < a)$ とする。$X \to \mathrm{smt}^{\ge a}X$ は擬同型

[Lem]
$D^b(A) \xrightarrow{\sim} D^{+, b}(A)$

本質的全射を示せば良い。$X \in D^{+, b}(A)$ とし、$H^i(X) = 0 \ (i > b)$ とする。$\mathrm{smt}^{\le b}X \to X$ は擬同型

# 一般化

$A$: 環
$M$: $A$ 加群
$B \coloneqq \mathrm{End}_A(M)$

$A$ 加群 $X$ に対して、$\mathrm{add}X \subset A\text{--}\mathrm{Mod}$ を $X^n$ の直和因子たちがなす充満部分圏とする
$\mathrm{add}A$ は有限射影 $A$ 加群たちがなす充満部分圏 ${}_A\mathcal{P}$ と一致する

$M$ は $A \otimes_\mathbb{Z} B$ 加群だが、以下の条件を満たすとする

(T1) $A\text{--}\mathrm{dim}(M) \eqqcolon r < \infty$。つまり、有限射影 $A$ 加群による分解 $0 \to P_r \to \cdots \to P_0 \to M \to 0$ が存在する
(T2) $\mathrm{Ext}_A^i(M, M) = 0 \ (i > 0)$
(T3) $M\text{--}\mathrm{codim}({}_AA) < \infty$。つまり、$\mathrm{add}M$ による分解 $0 \to {}_AA \to M^0 \to \cdots \to M^s \to 0$ が存在する

$r' \coloneqq B\text{--}\mathrm{dim}({}_BM) \le M\text{--}\mathrm{codim}({}_AA) < \infty$

$0 \to A \to M^0 \to \cdots \to M^s \to 0$ を $\mathrm{add}M$ による分解とする。(T2) から $M^i$ は $\mathrm{Hom}_A(-, M)$ に関して acyclic だから、$D^b(B\text{--}\mathrm{Mod})$ 内で

$$
\mathrm{Hom}_A^\cdot(M^\cdot, M) = \mathbf{R}\mathrm{Hom}_A(A, M) = \mathrm{Hom}_A(A, M) = {}_BM
$$

よって

$$
0 \to \mathrm{Hom}_A(M^s, M) \to \cdots \to \mathrm{Hom}_A(M^0, M) \to {}_BM \to 0
$$

は有限射影 $B$ 加群による分解

$\mathrm{proj. dim} M < \infty$ だから

$$
F \coloneqq \mathbf{R}\mathrm{Hom}_A(M, -): D^b(A\text{--}\mathrm{Mod}) \to D^b(\mathrm{Mod}\text{--}B)
$$

がある

$X \in D^b(A\text{--}\mathrm{Mod})$ は $X^i = 0 \ (i \not\in [a, b])$ とする。$I \in K^{+, b}({}_A\mathrm{Inj})$ と擬同型 $X \to I$ で $I^i = 0 \ (i < a)$ を満たすものを取る。$F(X) = \mathrm{Hom}_A^\cdot(M, I)$

$$
0 \to Z_I^b \to I^b \to I^{b + 1} \to \cdots
$$

は $Z_I^b$ の単射分解。$i > b$ に対して、$H^i(F(X)) = \mathrm{Ext}_A^{i - b}(M, Z_I^b)$。よって、$i > b + r$ ならば $H^i(F(X)) = 0$ であり、$H^i(F(X)) = 0 \ (i \not\in [a, b + r])$

$\mathrm{proj. dim} {}_BM < \infty$ だから

$$
G \coloneqq - \otimes_B^\mathbf{L} M: D^b(\mathrm{Mod}\text{--}B) \to D^b(A\text{--}\mathrm{Mod})
$$

がある

$Y \in D^b(\mathrm{Mod}\text{--}B)$ は $Y^i = 0 \ (i \not\in [a, b])$ とする。$P \in K^{-, b}(\mathrm{Proj}_B)$ と擬同型 $P \to Y$ で $P^i = 0 \ (i > b)$ を満たすものを取る。$G(Y) = P \otimes_B M$

$$
\cdots \to P^{a - 1} \to P^a \to P^a / B^a \to 0
$$

は $P^a / B^a$ の射影分解。$i < a$ に対して、$H^i(G(Y)) = \mathrm{Tor}^B_{a - i}(P^a / B^a, {}_BM)$。よって、$i < a - r'$ ならば $H^i(G(Y)) = 0$ であり、$H^i(G(Y)) = 0 \ (i \not\in [a - r', b])$

$D^b(A\text{--}\mathrm{Mod}) \simeq K^{+, b}({}_A\mathrm{Inj})$, $D^b(\mathrm{Mod}\text{--}B) \simeq K^{-, b}(\mathrm{Proj}_B)$ だが、$I \in K^{+, b}({}_A\mathrm{Inj})$, $P \in K^{-, b}(\mathrm{Proj}_B)$ に対して

$$
\begin{aligned}
  \mathrm{Hom}_{D(\mathrm{Mod}\text{--}B)}(P, F(I)) &\simeq \mathrm{Hom}_{K(\mathrm{Mod}\text{--}B)}(P, \mathrm{Hom}_A^\cdot(M, I)) \\
  &\simeq \mathrm{Hom}_{K(A\text{--}\mathrm{Mod})}(P \otimes_B M, I) \\
  &\simeq \mathrm{Hom}_{D(A\text{--}\mathrm{Mod})}(G(P), I)
\end{aligned}
$$

よって、$X \in D^b(A\text{--}\mathrm{Mod})$, $Y \in D^b(\mathrm{Mod}\text{--}B)$ に対して

$$
\mathrm{Hom}_{D^b(\mathrm{Mod}\text{--}B)}(Y, F(X)) \simeq \mathrm{Hom}_{D^b(A\text{--}\mathrm{Mod})}(G(Y), X)
$$

$Y = F(X)$ として、$\mathrm{id}_{F(X)}$ に対応する射を考えれば、自然変換 $\varepsilon_X: G(F(X)) \to X$ ができる。$X = G(Y)$ として、$\mathrm{id}_{G(Y)}$ に対応する射を考えれば、自然変換 $\eta_Y: Y \to F(G(Y))$ ができる

$Y_\lambda \in D^b(\mathrm{Mod}\text{--}B) \ (\lambda \in \Lambda)$ とする。$a, b$ が存在して、$Y_\lambda^i = 0 \ (i \not\in [a, b])$ ならば

$$
G\left(\bigoplus_{\lambda \in \Lambda} Y_\lambda\right) \simeq \bigoplus_{\lambda \in \Lambda} G(Y_\lambda)
$$

$F$ に関しても以下が成り立つ。$X_\lambda \in D^b(A\text{--}\mathrm{Mod}) \ (\lambda \in \Lambda)$ とする。$a, b$ が存在して、$X_\lambda^i = 0 \ (i \not\in [a, b])$ ならば

$$
F\left(\bigoplus_{\lambda \in \Lambda} X_\lambda\right) \simeq \bigoplus_{\lambda \in \Lambda} F(X_\lambda)
$$

$X \coloneqq \bigoplus_{\lambda \in \Lambda} X_\lambda \in D^b(A\text{--}\mathrm{Mod})$ とおく。$\bigoplus_{\lambda \in \Lambda} F(X_\lambda) \to F(X)$ が同型を示せば良い。任意の $k$ に対して

$$
\bigoplus_{\lambda \in \Lambda} H^k(F(X_\lambda)) \to H^k(F(X))
$$

が Abel 群として同型なことを示せば良い。有限射影 $A$ 加群による分解 $0 \to P_r \to \cdots \to P_0 \to M \to 0$ を取る。Abel 群として

$$
\begin{aligned}
  H^k(F(X)) &\simeq H^k(\mathrm{Hom}_A^\cdot(P_\cdot, X)) \\
  &\simeq \bigoplus_{\lambda \in \Lambda} H^k(\mathrm{Hom}_A^\cdot(P_\cdot, X_\lambda)) \\
  &\simeq \bigoplus_{\lambda \in \Lambda} H^k(F(X_\lambda))
\end{aligned}
$$

から従う

[Lem]
任意の $Y \in D^b(\mathrm{Mod}\text{--}B)$ に対して、$\eta_Y: Y \to F(G(Y))$ は同型

まず、$Y = B_B$ の場合を考える。$G(B_B) = M$ であり、(T2) から $F(M) = B_B$ なことから従う。よって、$Y \in \mathrm{Proj}_B$ でも成り立つ。$\mathrm{Proj}_B \subset K^b(\mathrm{Proj}_B)$ は generating subcategory だから、$Y \in K^b(\mathrm{Proj}_B)$ でも成り立つ。最後に、$Y \in K^{-, b}(\mathrm{Proj}_B)$ とする。$H^i(Y) = 0 \ (i < a)$ とする。任意の $n$ に対して、短完全列 $0 \to Y^{> n} \to Y \to Y^{\le n} \to 0$ から $D^b(\mathrm{Mod}\text{--}B)$ の特三角

$$
Y^{> n} \to Y \to Y^{\le n} \to Y^{> n}[1]
$$

が誘導される。しばらく $n \le a$ で固定する。$H^i(Y^{\le n}) = 0 \ (i \ne n)$ だから $H^i(F(G(Y^{\le n}))) = 0 \ (i \not\in [n - r', n + r])$。$i > n + r + 1$ ならば

$$
\begin{array}{ccc}
  H^i(Y^{> n}) &\xrightarrow{\sim}& H^i(Y) \\
  \downarrow{\scriptsize{\sim}} && \downarrow \\
  H^i(F(G(Y^{> n}))) &\xrightarrow{\sim}& H^i(F(G(Y)))
\end{array}
$$

よって、$i > n + r + 1$ ならば $H^i(Y) \xrightarrow{\sim} H^i(F(G(Y)))$。$n$ を動かせば、$D^b(\mathrm{Mod}\text{--}B)$ 内で $Y \xrightarrow{\sim} F(G(Y))$

[Lem]
任意の $X \in D^b(A\text{--}\mathrm{Mod})$ に対して、$\varepsilon_X: G(F(X)) \to X$ は同型

まず、$X = M$ の場合は容易。よって、$X \in K^b(\mathrm{add}M)$ でも成り立つ。(T3) から $X = {}_AA$ でも成り立つから、$X \in K^b({}_A\mathrm{Proj})$ でも成り立つ。最後に、$X \in K^{-, b}({}_A\mathrm{Proj})$ とする。$H^i(X) = 0 \ (i < a)$ とする。任意の $n$ に対して、短完全列 $0 \to X^{> n} \to X \to X^{\le n} \to 0$ から $D^b(A\text{--}\mathrm{Mod})$ の特三角

$$
X^{> n} \to X \to X^{\le n} \to X^{> n}[1]
$$

が誘導される。しばらく $n \le a$ で固定する。$H^i(X^{\le n}) = 0 \ (i \ne n)$ だから $H^i(G(F(X^{\le n}))) = 0 \ (i \not\in [n - r', n + r])$。$i > n + r + 1$ ならば

$$
\begin{array}{ccc}
  H^i(X^{> n}) &\xrightarrow{\sim}& H^i(X) \\
  \uparrow{\scriptsize{\sim}} && \uparrow \\
  H^i(G(F(X^{> n}))) &\xrightarrow{\sim}& H^i(G(F(X)))
\end{array}
$$

よって、$i > n + r + 1$ ならば $H^i(G(F(X))) \xrightarrow{\sim} H^i(X)$。$n$ を動かせば、$D^b(A\text{--}\mathrm{Mod})$ 内で $G(F(X)) \xrightarrow{\sim} X$

[Thm]
(T1) 〜 (T3) が成り立てば、$F, G$ によって

$$
D^b(A\text{--}\mathrm{Mod}) \simeq D^b(\mathrm{Mod}\text{--}B)
$$

[Lem]
$R$: 環
$X$: $R$ 加群
$R\text{--}\mathrm{dim}(X) < \infty$ ならば

$$
R\text{--}\mathrm{dim}(X) = \max \{ i \ge 0 \mid \mathrm{Ext}_R^i(X, R) \ne 0 \} = \mathrm{proj. dim} X
$$

$r \coloneqq R\text{--}\mathrm{dim}(X)$ とする。$r = -\infty, 0$ の場合は容易。$r \ge 1$ とする。$\mathrm{Ext}_R^r(X, R) \ne 0$ を示せば良い。$0 \to P_r \to \cdots \to P_0 \to X \to 0$ を有限射影加群による分解とする。$\mathrm{Ext}_R^r(X, P_r) \ne 0$ を示せば良い。$0 \to P_r \to P_{r - 1} \to Z^{r - 2} \to 0$ は分裂しないから

$$
0 \ne \mathrm{Ext}_R^1(Z^{r - 2}, P_r) \simeq \mathrm{Ext}_R^r(X, P_r)
$$

[Lem]
$\mathrm{proj. dim} {}_BM = B\text{--}\mathrm{dim}({}_BM) = M\text{--}\mathrm{codim}({}_AA) = A\text{--}\mathrm{dim}(M) = \mathrm{proj. dim} M$

[$M\text{--}\mathrm{codim}({}_AA) \le A\text{--}\mathrm{dim}(M)$]
$0 \to A \to M^0 \to \cdots \to M^s \to 0$ を $\mathrm{add}M$ による分解とする。$Q \coloneqq \mathrm{Hom}_A^\cdot(M, M^\cdot) \in K^b(\mathcal{P}_B)$ とする。(T2) から $M^i$ は $\mathrm{Hom}_A(M, -)$ に関して acyclic だから、$\mathbf{R}\mathrm{Hom}_A(M, A) = Q$。よって、$H^i(Q) = 0 \ (i \not\in [0, r])$。$Q$ は上に有界だから、短完全列に分解して上から分裂させていけば、$Z_Q^r$ が有限射影的なことがわかる。よって、$Q' \coloneqq \mathrm{smt}^{\le r}Q$ も有限射影加群からなる。さらに、擬同型 $Q' \to Q$ は $K^b(\mathcal{P}_B)$ 内の同型 $Q' \simeq Q$ になる。$- \otimes_B M$ を適用すると、$K^b(\mathrm{add}M)$ 内で $Q' \otimes_B M \simeq M^\cdot$。よって、$A$ は長さ $r$ の $\mathrm{add}M$ による分解を持つ

[$B\text{--}\mathrm{dim}({}_BM) \ge A\text{--}\mathrm{dim}(M)$]
$\mathrm{Ext}_A^i(M, A) \simeq \mathrm{Ext}_B^i({}_BM, B)$ を示せば良い

$$
\begin{aligned}
  \tilde{F} &\coloneqq \mathrm{Hom}_A(-, M): (A\text{--}\mathrm{Mod})^\mathrm{op} \to B\text{--}\mathrm{Mod} \\
  \tilde{G} &\coloneqq \mathrm{Hom}_B(-, {}_BM): (B\text{--}\mathrm{Mod})^\mathrm{op} \to A\text{--}\mathrm{Mod}
\end{aligned}
$$

は $\mathrm{add}M$ と ${}_B\mathcal{P}$ の反変圏同値を誘導する。$0 \to A \to M^0 \to \cdots \to M^s \to 0$ を $\mathrm{add}M$ による分解とする

$$
0 \to \tilde{F}(M^s) \to \cdots \to \tilde{F}(M^0) \to {}_BM \to 0
$$

は有限射影 $B$ 加群による分解だったが

$$
\begin{aligned}
  \mathbf{R}\mathrm{Hom}_A(M, A) &\simeq \mathrm{Hom}_A^\cdot(M, M^\cdot) \\
  &\simeq \mathrm{Hom}_B^\cdot(\tilde{F}(M^\cdot), \tilde{F}(M)) \\
  &\simeq \mathrm{Hom}_B^\cdot(\tilde{F}(M^\cdot), B) \\
  &\simeq \mathbf{R}\mathrm{Hom}_B({}_BM, B)
\end{aligned}
$$

# 森田同値

https://zenn.dev/ryoaq/books/mathematical-notes/viewer/math15#basic-ring

$A$: 環

有限射影加群 $P$ が ${}_AA \in \mathrm{add}P$ を満たすとき、$P$ を森田 progenerator という

$A$ が左 Artin 環ならば、$P$ が森田 progenerator $\Leftrightarrow$ 全ての PIM の同型類を含む PIM の有限直和

[Thm]
$P$: 森田 progenerator
$B \coloneqq \mathrm{End}_A(P)$ とすると、$F \coloneqq \mathrm{Hom}_A(P, -): A\text{--}\mathrm{Mod} \to \mathrm{Mod}\text{--}B$ と $G \coloneqq - \otimes_B P: \mathrm{Mod}\text{--}B \to A\text{--}\mathrm{Mod}$ によって

$$
A\text{--}\mathrm{Mod} \simeq \mathrm{Mod}\text{--}B
$$

