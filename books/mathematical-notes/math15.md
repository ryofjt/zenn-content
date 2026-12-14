---
title: "math15"
---

# Krull–Schmidt 圏

https://zenn.dev/ryoaq/books/mathematical-notes/viewer/math6#krull%E2%80%93schmidt-%E3%81%AE%E5%AE%9A%E7%90%86

加法圏 $A$ が Krull–Schmidt 圏とは、任意の $X \in A$ が分解 $X = X_1 \oplus \cdots \oplus X_n$ で $\mathrm{End}_A(X_i)$ が局所環になるものを持つことをいう

$X$ が直既約 $\Leftrightarrow$ $\mathrm{End}_A(X)$ が局所環
$\Leftarrow$ は任意の加法圏で成り立つことに注意

[Krull–Schmidt–Azumaya の定理]
$A$: 加法圏
$M \in A$

$$
M = N_1 \oplus \cdots \oplus N_n = L_1 \oplus \cdots \oplus L_l
$$

を有限直和への 2 通りの分解とする。$\mathrm{End}_A(N_i), \mathrm{End}_A(L_j)$ が局所環とすると、$n = l$ かつ $\sigma \in \mathfrak{S}_n$ が存在して

$$
M = N_1 \oplus \cdots \oplus N_i \oplus L_{\sigma(i + 1)} \oplus \cdots \oplus L_{\sigma(n)}
$$

単なる同型ではなく $M$ での内部直和として等号で成り立つことに注意する

$R \coloneqq \mathrm{End}_A(M)$ とする。加法的関手 $F \coloneqq \mathrm{Hom}(M, -): A \to \mathrm{Mod}\text{--}R$ を考える。$X, Y \in A$ に対して、$X$ が $M$ の直和因子ならば

$$
F: \mathrm{Hom}_A(X, Y) \to \mathrm{Hom}_R(F(X), F(Y))
$$

は全単射を示す。$i: X \to M$, $p: M \to X$ とする。$F(f)(p) \circ i = f$ だから単射。また、任意の $\varphi \in \mathrm{Hom}_R(F(X), F(Y))$ に対して、$\varphi(p) \circ i: X \to Y$ を考えれば、任意の $a: M \to X$ に対して

$$
F(\varphi(p) \circ i)(a) = \varphi(p) \circ (i \circ a) = \varphi(p \circ i \circ a) = \varphi(a)
$$

$\mathrm{End}_R(F(N_i)) \simeq \mathrm{End}_A(N_i), \mathrm{End}_R(F(L_j)) \simeq \mathrm{End}_A(L_j)$ は局所環。$R$ 加群に関する Krull–Schmidt–Azumaya の定理から、$n = l$ かつ $\sigma \in \mathfrak{S}_n$ が存在して

$$
F(M) = F(N_1) \oplus \cdots \oplus F(N_i) \oplus F(L_{\sigma(i + 1)}) \oplus \cdots \oplus F(L_{\sigma(n)})
$$

よって、$M = N_1 \oplus \cdots \oplus N_i \oplus L_{\sigma(i + 1)} \oplus \cdots \oplus L_{\sigma(n)}$

Krull–Schmidt 圏において、直既約分解の一意性が成り立つ

$k$: 体
$k$ 線形圏 $C$ が Hom-finite とは、任意の $X, Y \in C$ に対して、$\mathrm{dim}_k \mathrm{Hom}_C(X, Y) < \infty$ が成り立つことをいう

Hom-finite な $k$ 線形圏 $C$ に対して、直既約な $X \in C$ の $\mathrm{End}_C(X)$ が局所環ならば、Krull–Schmidt 圏

任意の $M \in C$ が直既約分解を持つことを示せば良い。$\mathrm{dim}_k \mathrm{End}_C(X)$ に関する帰納法を使えば良い

$0$ でない左 Artin 環 $R$ の冪等元が $0$ と $1$ のみならば、$R$ は局所環

${}_RR$ は長さ有限かつ直既約だから、$\mathrm{End}_R({}_RR) \simeq R^\mathrm{op}$ は局所環

$k$: 体
$A$: 有限次元 $k$ 代数
有限次元 $A$ 加群のなす圏を $A\text{--}\mathrm{mod}$ とする。$K^b(A\text{--}\mathrm{mod})$ は Hom-finite かつ Krull–Schmidt な $k$ 線形三角圏

Hom-finite なことは明らか。$X \in K^b(A\text{--}\mathrm{mod})$ は直既約とする。$\bar{e} \in \mathrm{End}_{K^b(A\text{--}\mathrm{mod})}(X) = \mathrm{End}_{C^b(A\text{--}\mathrm{mod})}(X) / \sim$ は冪等とする

https://zenn.dev/ryoaq/books/mathematical-notes/viewer/math6#%E7%9B%B4%E6%97%A2%E7%B4%84%E5%8A%A0%E7%BE%A4

Fitting lemma から、$C^b(A\text{--}\mathrm{mod})$ 内で $X = \mathrm{Im}(e^n) \oplus \mathrm{Ker}(e^n)$。$X$ は $K^b(A\text{--}\mathrm{mod})$ 内で直既約だから、$\bar{e}$ は同型または $0$

と同様の証明で $\mathrm{End}_{K^b(A\text{--}\mathrm{mod})}(X)$ が局所環になることがわかる

$k$: 体
$A$: 有限次元 $k$ 代数
有限次元 $A$ 加群のなす圏を $A\text{--}\mathrm{mod}$ とする。$D^b(A\text{--}\mathrm{mod})$ は Hom-finite かつ Krull–Schmidt な $k$ 線形三角圏

まず、Hom-finite を示す。$X, Y \in D^b(A\text{--}\mathrm{mod})$ とする。$A\text{--}\mathrm{mod}$ は充分射影的対象を持つから、$K$-projective な $P \in K^-(A\text{--}\mathrm{mod})$ と擬同型 $P \to X$ が存在する。$\mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(X, Y) \simeq \mathrm{Hom}_{D^-(A\text{--}\mathrm{mod})}(X, Y) \simeq \mathrm{Hom}_{K^-(A\text{--}\mathrm{mod})}(P, Y)$ から従う

$M \in C(A\text{--}\mathrm{mod})$ が $J(A)$-minimal とは、$d(M^n) \subset J(A)M^{n + 1}$ が成り立つことと定義する

$M \in C(A\text{--}\mathrm{mod})$ が $J(A)$-minimal ならば、両側イデアル $I(M) \coloneqq \{ f \sim 0 \} \subset \mathrm{End}_{C(A\text{--}\mathrm{mod})}(M)$ は冪零

$J(A)$ が冪零なことから従う

$P \in C^-(A\text{--}\mathrm{mod})$ は射影加群からなるとする。$J(A)$-minimal な $Q \in C^-(A\text{--}\mathrm{mod})$ と可縮な $N \in C^-(A\text{--}\mathrm{mod})$ が存在して、$P \simeq Q \oplus N$。特に、$Q$ は射影加群からなり、$K^-(A\text{--}\mathrm{mod})$ 内で $P \simeq Q$

$P^n = 0 \ (n > 0)$ として良い。$Q_0 \coloneqq P$ とする。$Q_k \in C^-(A\text{--}\mathrm{mod}) \ (k < 0)$ を

$$
Q_{k + 1} \simeq Q_k \oplus (\cdots 0 \to \overset{k}{N_k} = \overset{k + 1}{N_k} \to 0 \cdots)
$$

かつ $d(Q_k^j) \subset J(A)Q_k^{j + 1} \ (j \ge k)$ が成り立つように構成する。$Q_k \ (k \le 0)$ まで構成できたとする。$Q_k^k = R_1 \oplus \cdots \oplus R_l$ と PIM に分解する。$\bar{d}_1: Q_k^{k - 1} \xrightarrow{d} Q_k^k \to R_1 / J(A)R_1$ が $0$ でないとする。$R_1 / J(A)R_1$ は単純だから、$\bar{d}_1$ は全射。$d_1: Q_k^{k - 1} \xrightarrow{d} Q_k^k \to R_1$ とすると、$\mathrm{Im}d_1 + J(A)R_1 = R_1$ だから $R_1 / \mathrm{Im}d_1 = J(A)(R_1 / \mathrm{Im}d_1)$。よって、中山の補題から $R_1 / \mathrm{Im}d_1 = 0$ となり、$d_1: Q_k^{k - 1} \to R_1$ は全射。$R_1$ は射影加群だから、section $s: R_1 \to Q_k^{k - 1}$ が取れる

$$
\begin{aligned}
  Q_k &= (\cdots \to 0 \to \overset{k - 1}{s(R_1)} \xrightarrow{\sim} \overset{k}{d(s(R_1))} \to 0 \to \cdots) \\
  &\qquad \oplus (\cdots \to Q_k^{k - 2} \to \mathrm{Ker}d_1 \to \bigoplus_{i \ne 1} R_i \to Q_k^{k + 1} \to \cdots)
\end{aligned}
$$

この操作を繰り返せば良い

[$D^b(A\text{--}\mathrm{mod})$ が Krull–Schmidt なことの証明]
$X \in D^b$ は直既約とする。$\mathrm{End}_{D^b}(X)$ が局所環を示せば良い。射影加群からなる $P \in C^-$ と擬同型 $P \to X$ をとる。$P$ は $J(A)$-minimal として良い。$P$ は $K^-$ 内で直既約なことを示す。$K^-$ 内で $P = A \oplus B$ とする。ある $N$ が存在して、$A \to \mathrm{smt}^{\ge -N} A$, $B \to \mathrm{smt}^{\ge -N} B$ は擬同型。$X$ は $D^b$ 内で直既約だから、$D^b$ 内で $\mathrm{smt}^{\ge -N} A = 0$ or $\mathrm{smt}^{\ge -N} B = 0$。$\mathrm{smt}^{\ge -N} A = 0$ とする。$A$ は acyclic だが、$K$-projective だから、$\mathrm{Hom}_{K^-}(A, A) = \mathrm{Hom}_{D^-}(A, A) = 0$。よって、$K^-$ 内で $A = 0$。$\mathrm{End}_{D^b}(X) \simeq \mathrm{End}_{D^-}(P) \simeq \mathrm{End}_{K^-}(P)$ が局所環を示せば良い。$\bar{e} \in \mathrm{End}_{K^-}(P) = \mathrm{End}_{C^-}(P) / I(P)$ は冪等とする

https://zenn.dev/ryoaq/books/mathematical-notes/viewer/math6#%E5%86%AA%E7%AD%89%E5%85%83

$I(P)$ は冪零な両側イデアルだから、$\bar{e}$ の持ち上げ $e \in \mathrm{End}_{C^-}(P)$ で冪等なものが存在する。$P$ は $K^-$ 内で直既約だから、$\bar{e} = 0$ or $\bar{e} = 1$

[おまけ]
$M \in C(A\text{--}\mathrm{mod})$ は $J(A)$-minimal とする。$f: M \to M$ がホモトピー同値ならば、$f$ は $C(A\text{--}\mathrm{mod})$ の同型

$g: M \to M$ と $u, v \in I(M)$ が存在して、$fg = 1 - u$ かつ $gf = 1 - v$。$u, v$ が冪零なことから従う

# $\mathrm{rad}_A(X, Y)$

$A$: 加法圏

[Lem]
$a: X \to Y$, $b: Y \to X$ に対して、$1 - ab$ が可逆ならば、$1 - ba$ も可逆

$u \coloneqq (1 - ab)^{-1}$ とする。$v \coloneqq 1 + bua$ とすると、$v(1 - ba) = (1 - ba)v = 1$

$X, Y \in A$ に対して

$$
\begin{aligned}
  \mathrm{rad}_A(X, Y) &\coloneqq \{ f \in \mathrm{Hom}_A(X, Y) \mid \forall s \in \mathrm{Hom}_A(Y, X), 1 - sf \text{ が可逆} \} \\
  &= \{ f \in \mathrm{Hom}_A(X, Y) \mid \forall r \in \mathrm{Hom}_A(Y, X), 1 - fr \text{ が可逆} \}
\end{aligned}
$$

と定義する

以下が成り立つ
(A) $\mathrm{rad}_A(X, Y) \subset \mathrm{Hom}_A(X, Y)$ は部分群
(B) $f \in \mathrm{rad}_A(X, Y)$, $g: X' \to X$, $h: Y \to Y'$ とすると、$hfg \in \mathrm{rad}_A(X', Y')$
(C) $f \in \mathrm{Hom}_A(\bigoplus_j Y_j, \bigoplus_i X_i)$ に対して、$f \in \mathrm{rad}_A(\bigoplus_j Y_j, \bigoplus_i X_i)$ $\Leftrightarrow$ $f_{ij} \in \mathrm{rad}_A(Y_j, X_i)$

(A) $f_1, f_2 \in \mathrm{rad}_A(X, Y)$ とすると、任意の $s: Y \to X$ に対して

$$
1 - s(f_1 + f_2) = (1 - sf_1)(1 - (1 - sf_1)^{-1}sf_2)
$$

${}$(B) 任意の $s: Y' \to X'$ に対して、$1 - shfg$ が可逆 $\Leftrightarrow$ $1 - gshf$ が可逆

(C) (A), (B) から従う

以降、$A$ は Krull–Schmidt 圏とする

$X, Y \in A$ が直既約ならば

$$
\mathrm{rad}_A(X, Y) = \{ f \in \mathrm{Hom}_A(X, Y) \mid f \text{ は同型でない} \}
$$

$f \in \mathrm{Hom}_A(X, Y)$ が同型ならば、$f \not\in \mathrm{rad}_A(X, Y)$。$f \not\in \mathrm{rad}_A(X, Y)$ とする。ある $s: Y \to X$ が存在して、$1 - sf$ は可逆でない。$\mathrm{End}_A(X)$ は局所環だから、$sf$ は可逆。$t \coloneqq (sf)^{-1}s$ とする。$tf = 1$。$ft$ は冪等。$Y$ は直既約だから、$ft = 1$ or $ft = 0$。$ft = 0$ と仮定すると、$1 = tftf = 0$ となって矛盾する

$X = \bigoplus_i X_i$, $Y = \bigoplus_j Y_j$ を直既約分解とする。$f: Y \to X$ に対して、$f \in \mathrm{rad}_A(X, Y)$ $\Leftrightarrow$ 全ての $f_{ij}$ が同型でない

$X$ は直既約で、$Y = \bigoplus_j Y_j$ を直既約分解とする。$f: Y \to X$ が retraction $\Leftrightarrow$ ある $f_j$ が同型。特に、$f \not\in \mathrm{rad}_A(Y, X)$ とも同値

$\Leftarrow$ は容易。$f: Y \to X$ は retraction とする。ある $s: X \to Y$ が存在して、$fs = 1$。$\sum_j f_j s_j = 1$ だから、ある $j_0$ が存在して、$f_{j_0} s_{j_0}$ は同型。上と同じ議論で、$f_{j_0}$ は同型になる

$Z$ は直既約で、$Y = \bigoplus_j Y_j$ を直既約分解とする。$f: Z \to Y$ が section $\Leftrightarrow$ ある $f_j$ が同型。特に、$f \not\in \mathrm{rad}_A(Z, Y)$ とも同値

# Auslander-Reiten 三角

$k$: 体
$C$: Hom-finite かつ Krull–Schmidt な $k$ 線形三角圏 (シフト関手 $T$ は $k$ 線形関手とする)

分裂三角の特徴付けから、retraction は $X \oplus Y \to X$ と section は $Y \to X \oplus Y$ と同型

特三角 $X \to Y \to Z \xrightarrow{w} X[1]$ が AR 三角とは、以下の (AR1) 〜 (AR3) を満たすことをいう

(AR1) $X, Z$ は直既約
(AR2) $w \ne 0$ ($\Leftrightarrow$ 分裂三角でない)
(AR3) $W \to Z$ が retraction でないならば、$W \to Y$ が存在して

$$
\begin{array}{ccc}
  && W \\
  & \swarrow & \downarrow \\
  Y &\to& Z
\end{array}
$$

${}$(AR3) は以下の (AR3') と同値

(AR3') $f: W \to Z$ が retraction でないならば、$wf = 0$

$\mathrm{Hom}_C(W, -)$ がコホモロジー的なことから従う

また、(AR3) は以下の (AR3'') とも同値

(AR3'') 任意の直既約な $W$ と同型でない $W \to Z$ に対して、$W \to Y$ が存在して

$$
\begin{array}{ccc}
  && W \\
  & \swarrow & \downarrow \\
  Y &\to& Z
\end{array}
$$

$C$ が AR 三角を持つとは、任意の直既約な $Z \in C$ に対して、AR 三角 $X \to Y \to Z \to X[1]$ が存在することをいう

# AR 三角の双対性

$X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X[1]$ を AR 三角とする。$f: X \to W$ が section でないならば、$Y \to W$ が存在して

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow & \swarrow & \\
  W &&
\end{array}
$$

${}$(MV) から

$$
\begin{array}{ccccccc}
  Z[-1] &\xrightarrow{-w[-1]}& X &\to& Y &\to& Z \\
  \parallel && \downarrow && \downarrow{\scriptsize{h}} && \parallel \\
  Z[-1] &\xrightarrow{-f \circ w[-1]}& W &\xrightarrow{a}& E &\xrightarrow{b}& Z
\end{array}
$$

かつ

$$
X \to W \oplus Y \xrightarrow{(a, -h)} E \xrightarrow{-w \circ b} X[1]
$$

は特三角。$\mathrm{Hom}_C(-, W)$ はコホモロジー的だから、$f \circ w[-1] = 0$ を示せば良い。回転すると

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \downarrow && \downarrow{\scriptsize{h}} && \parallel && \downarrow{\scriptsize{f[1]}} \\
  W &\xrightarrow{a}& E &\xrightarrow{b}& Z &\xrightarrow{f[1] \circ w}& W[1]
\end{array}
$$

下の特三角が分裂すること、つまり $b$ が retraction になることを示せば良い。$b$ が retraction でないと仮定する。(AR3) から、$s: E \to Y$ が存在して、$b = vs$。$wb = wvs = 0$ だから、(MV) の特三角が分裂する。よって、$(p, q): W \oplus Y \to X$ が存在して、$pf + qu = \mathrm{id}_X$。$f$ は section ではないから、$pf$ は可逆でない。$\mathrm{End}_C(X)$ は局所環だから、$qu$ は可逆。よって、元の AR 三角も分裂してしまい、矛盾する。よって、$b$ は retraction

# AR 三角の性質

$h: X \to Y$ が既約とは、$h$ が section でも retraction でもなく、$h = h_2 \circ h_1$ とすると、$h_1$ が section または $h_2$ が retraction になることをいう

$X, Y$: 直既約
$f: X \to Y$ が既約 $\Leftrightarrow$ $f \in \mathrm{rad}_C(X, Y) \setminus \mathrm{rad}^2_C(X, Y)$

AR 三角 $X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X[1]$ に対して、以下が成り立つ

(1) $Z$ に対して、AR 三角は一意的
(2) $Y \ne 0$ ならば、$u, v$ は既約
(3) $W \to Z$ が既約ならば、section $W \to Y$ が存在して

$$
\begin{array}{ccc}
  && W \\
  & \swarrow & \downarrow \\
  Y &\to& Z
\end{array}
$$

${}$(4) $f: X \to W$ が既約ならば、retraction $Y \to W$ が存在して

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow & \swarrow & \\
  W &&
\end{array}
$$

${}$(1) $X' \xrightarrow{u'} Y' \xrightarrow{v'} Z \xrightarrow{w'} X'[1]$ も AR 三角だとする。$Y' \to Z$ は retraction ではないから

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \uparrow{\scriptsize{f}} && \uparrow && \parallel && \uparrow{\scriptsize{f[1]}} \\
  X' &\to& Y' &\to& Z &\to& X'[1]
\end{array}
$$

$f$ が同型を示せば良い。$f$ が同型でないと仮定する。$s: Y' \to X$ が存在して、$f = su'$。$w = f[1]w' = s[1]u'[1]w' = 0$ だから、元の AR 三角が分裂してしまう

(2) $v$ が既約のみ示す。$v$ は retraction ではない。$v$ が section だとすると、$Y \to Z \to X[1] \xrightarrow{-u[1]} Y[1]$ は分裂する。$Z \simeq Y \oplus X[1]$ だから、矛盾する。$v$ が $Y \xrightarrow{v_1} W \xrightarrow{v_2} Z$ と表せるとする。$v_2$ が retraction でないとすると、$s: W \to Y$ が存在して、$vs = v_2$

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \downarrow{\scriptsize{f}} && \downarrow{\scriptsize{s \circ v_1}} && \parallel && \downarrow \\
  X &\to& Y &\to& Z &\to& X[1]
\end{array}
$$

$f$ が同型でないと仮定すると、(1) と同じ議論で、AR 三角が分裂してしまう。よって、$f$ は同型で、$s \circ v_1$ も同型。よって、$v_1$ は section

(3) (4) と同様

(4) $f$ は section ではないから、$s: Y \to W$ が存在して、$f = su$。$u$ は section ではないから、$s$ は retraction

[Lem]
$X \to Y \to Z \xrightarrow{w} X[1]$ は分裂三角ではなく、$Z$ は直既約とする

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow{\scriptsize{f}} && \downarrow{\scriptsize{g}} \\
  X &\to& Y
\end{array}
$$

は可換かつ $f$ が同型ならば、$g$ も同型

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \downarrow && \downarrow && \downarrow{\scriptsize{h}} && \downarrow{\scriptsize{f[1]}} \\
  X &\to& Y &\to& Z &\to& X[1]
\end{array}
$$

と延長する。$h$ が同型を示せば良い。$h$ が同型でないと仮定する。$\mathrm{End}_C(Z)$ は有限次元の局所環だから、$h^n = 0$。よって、$0 = wh^n = f[1]^nw$。$f$ は同型だから、$w = 0$ となって矛盾する

$X \to Y \to Z \xrightarrow{w} X[1]$ は分裂三角ではなく、$X$ は直既約とする

$$
\begin{array}{ccc}
  Y &\to& Z \\
  \downarrow{\scriptsize{g}} && \downarrow{\scriptsize{h}} \\
  Y &\to& Z
\end{array}
$$

は可換かつ $h$ が同型ならば、$g$ も同型

# Source and sink morphisms

$u: X \to Y$ が source morphism とは、以下の条件を満たすことをいう
(1) $u$ は section ではない
(2) $f: X \to W$ が section でないならば、$Y \to W$ が存在して

$$
\begin{array}{ccc}
  X &\to& Y \\
  \downarrow & \swarrow & \\
  W &&
\end{array}
$$

${}$(3) $g: Y \to Y$ が $gu = u$ を満たせば、$g$ は同型

$v: Y \to Z$ が sink morphism とは、以下の条件を満たすことをいう
(1) $v$ は retraction ではない
(2) $f: W \to Z$ が retraction でないならば、$W \to Y$ が存在して

$$
\begin{array}{ccc}
  Y &\to& Z \\
  & \nwarrow & \uparrow \\
  && W
\end{array}
$$

${}$(3) $g: Y \to Y$ が $v = vg$ を満たせば、$g$ は同型

[Lem]
$u: X \to Y$ が source morphism ならば、$X$ は直既約。また、$v: Y \to Z$ が sink morphism ならば、$Z$ は直既約

後半のみ示す。$v$ は retraction ではないから、$Z \ne 0$。非自明な分解 $Z = Z_1 \oplus Z_2$ があると仮定する。$i_1: Z_1 \to Z$ は retraction ではないから、$g_1: Z_1 \to Y$ が存在して、$i_1 = vg_1$。$g_2: Z_2 \to Y$ も同様に取れば、$\mathrm{id}_Z = (i_1, i_2) = v \circ (g_1, g_2)$。よって、$v$ が retraction になって矛盾する

$C$ が source morphism を持つとは、任意の直既約な $X$ に対して、source morphism $X \to Y$ が存在することをいう。$C$ が sink morphism を持つとは、任意の直既約な $Z$ に対して、sink morphism $Y \to Z$ が存在することをいう

[Prop]
$X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X[1]$ が AR 三角ならば、$u$ は source morphism かつ $v$ は sink morphism。逆に、source morphism $X \to Y$ は AR 三角 $X \to Y \to Z \to X[1]$ に延長でき、sink morphism $Y \to Z$ は AR 三角 $X \to Y \to Z \to X[1]$ に延長できる

前半は容易。後半を sink morphism に関して示す。まず、特三角 $X \to Y \to Z \to X[1]$ をとる。$X$ が直既約を示せば良い。$X = X_1 \oplus X_2$ とする。$w = \begin{pmatrix} w_1 \\ w_2 \end{pmatrix}: Z \to X_1[1] \oplus X_2[1]$ とする。$w \ne 0$ だから、$w_1 \ne 0$ として良い。特三角 $X_1 \xrightarrow{u_1} Y' \xrightarrow{v_1} Z \xrightarrow{w_1} X_1[1]$ をとる。$v_1$ は retraction ではないから

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  && \uparrow && \parallel && \\
  X_1 &\to& Y' &\to& Z &\xrightarrow{w_1}& X_1[1] \\
  &&&& \parallel && \uparrow{\scriptsize{p_1[1]}} \\
  X &\to& Y &\to& Z &\to& X[1]
\end{array}
$$

延長すれば

$$
\begin{array}{ccccccc}
  X &\to& Y &\to& Z &\to& X[1] \\
  \uparrow{\scriptsize{f}} && \uparrow{\scriptsize{g}} && \parallel && \uparrow{\scriptsize{f[1]}} \\
  X_1 &\to& Y' &\to& Z &\xrightarrow{w_1}& X_1[1] \\
  \uparrow{\scriptsize{p_1}} && \uparrow{\scriptsize{g'}}　&& \parallel && \uparrow{\scriptsize{p_1[1]}} \\
  X &\to& Y &\to& Z &\to& X[1]
\end{array}
$$

$v = vgg'$ だから、$gg'$ は同型。よって、$fp_1$ も同型であり、$X_2 = 0$

# 中山関手

$k$: 体
$A$: 有限次元 $k$ 代数

$D \coloneqq \mathrm{Hom}_k(-, k): A\text{--}\mathrm{mod} \to \mathrm{mod}\text{--}A$
$\mathrm{Hom}_k(-, k): \mathrm{mod}\text{--}A \to A\text{--}\mathrm{mod}$ も $D$ で表す

[Lem]
$D$ は射影加群を単射加群に写す

$P$ を射影的 $A$ 加群とする。$\mathrm{Hom}_A(-, \mathrm{Hom}_k(P, k)) \simeq \mathrm{Hom}_k(- \otimes_A P, k)$ が完全関手なことから従う

[Lem]
$D^2: A\text{--}\mathrm{mod} \to A\text{--}\mathrm{mod}$ は $\mathrm{id}_{A\text{--}\mathrm{mod}}$ と自然同型

$M \in A\text{--}\mathrm{mod}$ とする。$M \ni x \xmapsto{\sim} (\varphi \mapsto \varphi(x)) \in D^2(M)$

[Lem]
$A$ 加群 $I$ に対して、$I$ が有限単射加群 $\Leftrightarrow$ $D(A)^n$ の直和因子

$\Rightarrow$ を示す。全射 $A_A^n \to D(I)$ をとる。$I \simeq D^2(I) \to D(A)^n$ は単射。$I$ は単射的だから、$I$ は $D(A)^n$ の直和因子

[Lem]
$D$ は有限単射加群を有限射影加群に写す

$D^2(A) = A$ が有限射影加群になることから従う

$\nu \coloneqq D(\mathrm{Hom}_A(-, A)): A\text{--}\mathrm{mod} \to A\text{--}\mathrm{mod}$
$\mathrm{Hom}_A(M, A)$ は $fa \coloneqq f(\cdot)a$ で右 $A$ 加群とみなす

[Lem]
$\nu$ は有限射影加群を有限単射加群に写す

$\nu(A) = D(A)$ が有限単射加群になることから従う

$\nu^{-1} \coloneqq \mathrm{Hom}_A(D(A), -): A\text{--}\mathrm{mod} \to A\text{--}\mathrm{mod}$

[Lem]
$\nu^{-1}$ は有限単射加群を有限射影加群に写す

$\nu^{-1}(D(A)) = \mathrm{Hom}_A(D(A), \mathrm{Hom}_k(A, k)) \simeq \mathrm{Hom}_k(A \otimes_A D(A), k) = D^2(A) \simeq A$ が有限射影加群になることから従う

[Lem]
$t_M: D(A) \otimes_A M \ni \varphi \otimes x \mapsto (u \mapsto \varphi(u(x))) \in D(\mathrm{Hom}_A(M, A)) = \nu(M)$ は自然同型

$t_M$ が同型になることを示す。$t_R$ は同型。よって、$t_{R^n}$ も同型。$M \in A\text{--}\mathrm{mod}$ とする。完全列 $A^n \to A^m \to M \to 0$ が存在する

$$
\begin{array}{ccccccc}
  D(A)^n &\to& D(A)^m &\to& D(A) \otimes_A M &\to& 0 \\
  \parallel && \parallel && \downarrow{\scriptsize{t_M}} && \\
  D(A)^n &\to& D(A)^m &\to& \nu(M) &\to& 0
\end{array}
$$

よって、$t_M$ は同型

[Lem]
$M, N \in A\text{--}\mathrm{mod}$ に対して

$$
\mathrm{Hom}_A(\nu(M), N) \simeq \mathrm{Hom}_A(M, \nu^{-1}(N))
$$

$$
\begin{aligned}
  \mathrm{Hom}_A(\nu(M), N) &\simeq \mathrm{Hom}_A(D(A) \otimes_A M, N) \\
  &\simeq \mathrm{Hom}_A(M, \mathrm{Hom}_A(D(A), N)) \\
  &\simeq \mathrm{Hom}_A(M, \nu^{-1}(N))
\end{aligned}
$$

[Prop]
自然変換

$$
\begin{aligned}
  &\eta_M: M \ni \\
  &\qquad x \mapsto (\varphi \mapsto (u \mapsto \varphi(u(x)))) \\
  &\in \mathrm{Hom}_A(D(A), D(\mathrm{Hom}_A(M, A))) = \nu^{-1}(\nu(M))
\end{aligned}
$$

$$
\begin{aligned}
  &\varepsilon_M: \nu(\nu^{-1}(M)) = D(A) \otimes_A \mathrm{Hom}_A(D(A), M) \ni \\
  &\qquad \varphi \otimes f \mapsto f(\varphi) \\
  &\in M
\end{aligned}
$$

があるが、有限射影加群 $P$ に対して

$$
\eta_P: P \xrightarrow{\sim} \nu^{-1}(\nu(P))
$$

また、有限単射加群 $I$ に対して

$$
\varepsilon_I: \nu(\nu^{-1}(I)) \xrightarrow{\sim} I
$$

$\nu^{-1}(\nu(A)) \simeq \nu^{-1}(D(A)) \simeq A$, $\nu(\nu^{-1}(D(A))) \simeq \nu(A) \simeq D(A)$ から従う

# 中山同型

$A\text{--}\mathrm{mod} \times (A\text{--}\mathrm{mod})^\mathrm{op} \to k\text{--}\mathrm{mod}$ の自然変換

$$
\alpha: D(\mathrm{Hom}_A(N, M)) \to \mathrm{Hom}_k(\mathrm{Hom}_A(N, A) \otimes_A M, k) \simeq \mathrm{Hom}_A(M, \nu(N))
$$

を

$$
\alpha_{N, M}(\varphi)(u \otimes m) \coloneqq \varphi(n \mapsto u(n)m)
$$

で定義する。有限射影加群 $P$ と $M \in A\text{--}\mathrm{mod}$ に対して、$\alpha_{P, M}$ は同型

$\alpha_{A, M}: D(M) \to D(M)$ が同型なことから従う

# $K^b(R)$ 内での射影分解

$R$: 単位的環
$d \coloneqq \mathrm{gl. dim} R < \infty$
$M \in K^b(R)$ に対して、射影加群からなる $P \in K^b(R)$ と擬同型 $P \to M$ が存在する

$M^n = 0 \ (n < a \text{ or } b < n)$ とする。$Q^n = 0 \ (b < n)$ を満たす $Q \in K^-(R)$ と擬同型 $Q \to M$ が存在する

$$
P \coloneqq \mathrm{smt}^{\ge a - d}(Q) = (\cdots \to 0 \to \mathrm{Coker}(Q^{a - d - 1} \to Q^{a - d}) \to Q^{a - d + 1} \to \cdots)
$$

とする。$P \to X$ が誘導され、擬同型。あとは、$P^{a - d}$ が射影的なことを示せば良い。完全列

$$
0 \to P^{a - d} \to Q^{a - d + 1} \to \cdots \to Q^a \to C \to 0
$$

がある。射影分解を補って

$$
\begin{array}{ccccccc}
  & 0 &&&& 0 & \\
  && \searrow && \nearrow && \\
  &&& P^{a - d} &&& \\
  && \nearrow && \searrow && \\
  \tilde{Q}^{a - d - 2} \to \tilde{Q}^{a - d - 1} \to & \tilde{Q}^{a - d} && \to && \tilde{Q}^{a - d + 1} & \to \cdots \to \tilde{Q}^a \to C \to 0
\end{array}
$$

任意の $N$ に対して

$$
\begin{aligned}
  \mathrm{Ext}^1(P^{a - d}, N) &= H^{-1}(\mathrm{Hom}_R(\tilde{Q}_{a - d + \cdot}, N)) \\
  &= H^{-d - 1}(\mathrm{Hom}_R(\tilde{Q}_{a + \cdot}, N)) \\
  &= \mathrm{Ext}^{d + 1}(C, N) \\
  &= 0
\end{aligned}
$$

よって、$P^{a - d}$ は射影加群

$P$ は $P^n = 0 \ (n < a - d \text{ or } b < n)$ を満たす

# 三角圏の反対圏

$C$: 三角圏

加法圏 $C^\mathrm{op}$ には標準的な三角圏の構造が入る。シフト関手を $T_{C^\mathrm{op}} \coloneqq (T_C^{-1})^\mathrm{op}: C^\mathrm{op} \to C^\mathrm{op}$ とし、$C$ の特三角 $X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X[1]$ (回転すると、$Z[-1] \xrightarrow{-w[-1]} X \xrightarrow{u} Y  \xrightarrow{v} Z$) で

$$
Z^\mathrm{op} \xrightarrow{v^\mathrm{op}} Y^\mathrm{op} \xrightarrow{u^\mathrm{op}} X^\mathrm{op} \xrightarrow{-(w[-1])^\mathrm{op}} Z^\mathrm{op}[1] = (Z[-1])^\mathrm{op}
$$

と表せる三角を $C^\mathrm{op}$ の特三角と定義すれば良い

# 関手の整理

$k$: 体
$A$: 有限次元 $k$ 代数

${}_A\mathcal{P} \subset A\text{--}\mathrm{mod}$: 有限射影加群のなす充満 $k$ 線形部分圏
${}_A\mathcal{I} \subset A\text{--}\mathrm{mod}$: 有限単射加群のなす充満 $k$ 線形部分圏

$\nu: {}_A\mathcal{P} \ni P \xmapsto{\sim} D(\mathrm{Hom}_A(P, A)) \in {}_A\mathcal{I}$: $k$ 線形圏の同値
$\alpha_{P, M}: D(\mathrm{Hom}_A(P, M)) \to \mathrm{Hom}_A(M, \nu(P))$: $k$ 線形双関手 ${}_A\mathcal{P} \times (A\text{--}\mathrm{mod})^\mathrm{op} \to k\text{--}\mathrm{mod}$ の自然同型

まず、$D: ({}_A\mathcal{P})^\mathrm{op} \xrightarrow{\sim} \mathcal{I}_A$ は $D: C^b({}_A\mathcal{P})^{\mathrm{op}} \ni P \xmapsto{\sim} \mathrm{Hom}_k^\cdot(P, k) \in C^b(\mathcal{I}_A)$ を誘導する。$\mathrm{Hom}_k^\cdot(P, k)$ の微分は

$$
(d\varphi)(x) \coloneqq -(-1)^{|\varphi|}\varphi(dx) \quad (\varphi \in \mathrm{Hom}_k^\cdot(P, k))
$$

なことに注意。$D: K^b({}_A\mathcal{P})^{\mathrm{op}} \ni P \xmapsto{\sim} \mathrm{Hom}_k^\cdot(P, k) \in K^b(\mathcal{I}_A)$ も誘導されるが、$DT^{-1} \xrightarrow{\sim} TD$ を $\mathrm{Hom}^n_k(P[-1], k) = \mathrm{Hom}_k(P^{-n - 1}, k) \xrightarrow{(-1)^n} \mathrm{Hom}_k(P^{-n - 1}, k) = (\mathrm{Hom}^\cdot_k(P, k)[1])^n$ で定義すれば、$k$ 線形三角圏の同値になる

$\nu$ から $\nu: C^b({}_A\mathcal{P}) \ni P \xmapsto{\sim} \mathrm{Hom}_k^\cdot(\mathrm{Hom}_A^\cdot(P, A), k) \in C^b({}_A\mathcal{I})$ が誘導される。さらに、$k$ 線形三角圏の同値 $\nu: K^b({}_A\mathcal{P}) \ni P \xmapsto{\sim} \mathrm{Hom}_k^\cdot(\mathrm{Hom}_A^\cdot(P, A), k) \in K^b({}_A\mathcal{I})$ が誘導される

$\alpha$ から $k$ 双線形関手 $C^b({}_A\mathcal{P}) \times C^b(A\text{--}\mathrm{mod})^\mathrm{op} \to C^b(k\text{--}\mathrm{mod})$ の自然同型 $\alpha_{P, M}: D(\mathrm{Hom}_A^\cdot(P, M)) \xrightarrow{\sim} \mathrm{Hom}_A^\cdot(M, \nu(P))$ が誘導される。$H^0$ をとれば、$k$ 双線形関手 $K^b({}_A\mathcal{P}) \times K^b(A\text{--}\mathrm{mod})^\mathrm{op} \to k\text{--}\mathrm{mod}$ の自然同型 $\alpha_{P, M}: D(\mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(P, M)) \xrightarrow{\sim} \mathrm{Hom}_{K^b(A\text{--}\mathrm{mod})}(M, \nu(P))$ が誘導される

以降、$\mathrm{gl. dim} A < \infty$ とする

$$
K^b({}_A\mathcal{P}) \xrightarrow{\sim} D^b(A\text{--}\mathrm{mod}) \xleftarrow{\sim} K^b({}_A\mathcal{I})
$$

よって、$k$ 線形三角圏の同値

$$
\nu: D^b(A\text{--}\mathrm{mod}) \xrightarrow{\sim} D^b(A\text{--}\mathrm{mod})
$$

と $k$ 双線形関手 $D^b(A\text{--}\mathrm{mod}) \times D^b(A\text{--}\mathrm{mod})^\mathrm{op} \to k\text{--}\mathrm{mod}$ の自然同型

$$
\alpha_{P, M}: D(\mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(P, M)) \xrightarrow{\sim} \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(M, \nu(P))
$$

が誘導される

# $D^b(A\text{--}\mathrm{mod})$ が AR 三角を持つこと

$k$: 体
$A$: $\mathrm{gl. dim} A < \infty$ な有限次元 $k$ 代数

$$
\nu: D^b(A\text{--}\mathrm{mod}) \xrightarrow{\sim} D^b(A\text{--}\mathrm{mod})
$$

と

$$
\alpha_{P, M}: D(\mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(P, M)) \xrightarrow{\sim} \mathrm{Hom}_{D^b(A\text{--}\mathrm{mod})}(M, \nu(P))
$$

があった

[Thm]
$\mathrm{D}^b(A\text{--}\mathrm{mod})$ は AR 三角を持つ

$P \in D^b(A\text{--}\mathrm{mod})$ は直既約とする。$\mathrm{End}_{D^b(A\text{--}\mathrm{mod})}(P)$ は局所環だが、$\varphi \in D(\mathrm{End}_{D^b(A\text{--}\mathrm{mod})}(P)) \setminus \{0\}$ を極大イデアル上で消えるように取る。$\alpha_{P, P}(\varphi): P \to \nu(P)$ は $0$ でない。$D^b(A\text{--}\mathrm{mod})$ の射 $f: W \to P$ は retraction でないとする。任意の $g: P \to W$ に対して、$f \circ g$ は同型でないから $\mathrm{End}_{D^b(A\text{--}\mathrm{mod})}(P)$ の極大イデアルに入る。$\alpha$ の自然性から $\alpha_{P, P}(\varphi) \circ f = \alpha_{P, W}(g \mapsto \varphi(f \circ g)) = 0$。よって、特三角

$$
\nu(P)[-1] \to C \to P \xrightarrow{\alpha_{P, P}(\varphi)} \nu(P)
$$

は AR 三角

# Basic ring

左 Artin 環 $R$ に対して、$R$ が basic とは、PIM への分解 ${}_RR = \bigoplus_i P_i$ において、$P_i$ が互いに同型でないことをいう

左 Artin 環 $R$ に対して、$R$ が basic なことと $R / J(R)$ が斜体の直積に同型なことは同値

$R = \bigoplus_i P_i = \bigoplus_i Re_i$ と PIM に分解する。$\bar{R} \coloneqq R / J(R)$ とする。$S_i \coloneqq P_i / J(R)P_i = \bar{R}\bar{e}_i$ は $P_i$ に対応する単純加群であり、$P_i \simeq P_j \Leftrightarrow S_i \simeq S_j$。${}_{\bar{R}}\bar{R} = \bigoplus_i S_i = \bar{R}\bar{e}_i$。さらに、Abel 群として $\bar{R} = \bigoplus_{i, j} \bar{e}_iR\bar{e}_j$ と分解する

$$
\mathrm{Hom}_{\bar{R}}(S_i, S_j) = \mathrm{Hom}_{\bar{R}}(\bar{R}\bar{e}_i, \bar{R}\bar{e}_j) = \bar{e}_i\bar{R}\bar{e}_j
$$

$\Rightarrow$
$P_i$ たちは互いに同型でないから、$S_i$ たちも互いに同型でない。よって、$\bar{e}_i\bar{R}\bar{e}_j = 0 \ (i \ne j)$ であり、環として

$$
\bar{R} = \prod_i \bar{e}_i\bar{R}\bar{e}_i
$$

と分解する。$\bar{e}_i\bar{R}\bar{e}_i = \mathrm{End}_{\bar{R}}(S_i)$ は斜体

$\Leftarrow$
$\bar{R}$ の単純加群たちが同型でないことから従う

$R$: 左 Artin 環
(左 Artin な) basic ring $S$ と圏同値 $R\text{--}\mathrm{Mod} \simeq S\text{--}\mathrm{Mod}$ が存在する

$R = \bigoplus_i Re_i$ を PIM への分解とする。左 $R$ 加群 $Re_i$ たちの同型類の完全代表系 $Re_{i_j}$ を選ぶ。$e \coloneqq \sum_j e_{i_j}$ とする

$$
\begin{aligned}
  F &\coloneqq eR \otimes_R -: R\text{--}\mathrm{Mod} \to eRe\text{--}\mathrm{Mod} \\
  G &\coloneqq Re \otimes_{eRe} -: eRe\text{--}\mathrm{Mod} \to R\text{--}\mathrm{Mod}
\end{aligned}
$$

が互いに逆関手なことを示す。両側 $R$ 加群の射 $\mu: Re \otimes_{eRe} eR \to R$ と両側 $eRe$ 加群の射 $\nu: eR \otimes_R Re \to eRe$ が同型なことを示せば良い。まず、$\nu$ に関しては、$eRe \ni x \mapsto x \otimes e = e \otimes x \in eR \otimes_R Re$ が逆写像になる。次に、$\mu$ が同型を示す。まず、$1 \in ReR$ を示す。各 $i_0$ に対して、$e_{i_0} \in ReR$ を示せば良い。$j_0$ と同型 $\varphi: Re_{i_0} \xrightarrow{\sim} Re_{j_0}$ が存在する

$$
e_{i_0} = \varphi^{-1}(\varphi(e_{i_0})) = \varphi^{-1}(r e_{i_{j_0}} e_{i_{j_0}}) = r e_{i_{j_0}} \varphi^{-1}(e_{i_{j_0}}) \in R e_{i_{j_0}} R \subset ReR
$$

よって、$1 \in ReR$。分解 $1 = \sum_k r_k e s_k$ を固定する。$R \ni x \mapsto \sum_k x r_k e \otimes e s_k = \sum_k r_k e \otimes e s_k x \in Re \otimes_{eRe} eR$ が逆写像になる。等号だけ示しておく

$$
\begin{aligned}
  \sum_k x r_k e \otimes e s_k &= \sum_{k, l} r_l e s_l x r_k e \otimes e s_k \\
  &= \sum_{k, l} r_l e \otimes e s_l x r_k e s_k \\
  &= \sum_{k, l} r_l e \otimes e s_l x
\end{aligned}
$$

最後に $eRe$ が basic なことを示す。${}_{eRe}eRe = \bigoplus_j eRe_{i_j}$ は PIM への分解。$F(eRe_{i_j}) = Re_{i_j}$ だから、$eRe_{i_j}$ たちは互いに同型でない

# 単位元の直交する原始的冪等元への分解の持ち上げ

$R$: 環
$I \subset R$: 冪零な両側イデアル
$\bar{1} = \bar{e}_1 + \cdots + \bar{e}_n$ を $R / I$ 内での単位元の直交する原始的冪等元への分解とする。$\bar{e}_i$ の持ち上げ $e_i \in R$ で、$1 = e_1 + \cdots + e_n$ が $R$ 内での単位元の直交する原始的冪等元への分解になるものが存在する

$n$ に関する帰納法を使う。$n = 0$ の場合は、$I = R$ だから、$I$ が冪零なことから $R = 0$。$n \ge 0$ で成り立つとする。$\bar{e}_1$ の冪等元 $e_1 \in R$ への持ち上げが存在する。$e \coloneqq 1 - e_1$ とする。$eIe \subset eRe$ は冪零で $eRe / eIe = \bar{e}(R / I)\bar{e}$ だから、持ち上げ $e_2, \dots, e_n \in eRe$ で $e = e_2 + \cdots + e_n$ が直交する冪等元への分解になるものが存在する。よって、$1 = e_1 + \cdots + e_n$ も直交する冪等元への分解。あとは、$e_i$ が原始的なことを示せば良い。$e_i = p + q$ と直交する冪等元に分解したとする。$p \in I$ or $q \in I$ が成り立つ。$I$ は冪零だから、$p = 0$ or $q = 0$ が成り立つ

# Quiver

Quiver とは、有向グラフのこと。つまり、集合 $Q_0, Q_1$ と写像 $s: Q_1 \to Q_0$, $e: Q_1 \to Q_0$ の組のこと。Quiver $Q$ が有限とは、$Q_0, Q_1$ が有限集合になっていることをいう

$k$: 体

Quiver $Q$ に対して、単位元を持つとは限らない $k$ 代数 $kQ$ を以下で定義する。$k$ 線形空間としては $Q$ のパス全体で生成される $k$ 線形空間とし、積をパスの結合で定義する。ただし、結合できないパスの積は $0$ とする

$Q_0$ が有限集合なら、$kQ$ は単位的

$R_Q \subset kQ$ を、長さ $1$ 以上のパスたちが張る部分空間とする。$R_Q$ は両側イデアル

イデアル $I \subset kQ$ が admissible とは、ある $N$ が存在して $R_Q^N \subset I \subset R_Q^2$ が成り立つことをいう

Finite quiver $Q$ と admissible ideal $R_Q^N \subset I \subset R_Q^2$ に対して、$kQ / I$ は有限次元かつ basic

$kQ / I$ は長さ $N - 1$ 以下のパスで張られるから、有限次元。あとは、basic なことを示せば良い。まず、$J(kQ / I) = R_Q / I$ を示す。$R_Q / I$ は冪零だから、$J(kQ / I) \supset R_Q / I$。一方、$(kQ / I) / (R_Q / I) \simeq kQ / R_Q \simeq k^{Q_0}$ は半単純だから、$J(kQ / I) \subset R_Q / I$。Basic なことも明らか

$k$: 代数閉体
$A$: basic な有限次元 $k$ 代数
Finite quiver $Q$ と admissible ideal $R_Q^N \subset I \subset R_Q^2$ が存在して、$A \simeq kQ / I$

${}_AA = \bigoplus_{i = 1}^n Ae_i$ を PIM への分解とする。$J \coloneqq J(A)$ とする。$A$ は basic だから

$$
A / J = \prod_i \bar{e}_i(A / J)\bar{e}_i \simeq \prod_i (e_iAe_i / e_iJe_i)
$$

$k$ は代数閉体だから、$e_iAe_i / e_iJe_i \simeq k$。よって、$A = \bigoplus_i ke_i \oplus J$。$k$ 線形空間としての分解

$$
J / J^2 = \bigoplus_{i, j} \bar{e}_i(J / J^2)\bar{e}_j = \bigoplus_{i, j} e_iJe_j / e_iJ^2e_j
$$

がある。各 $i, j$ に対して、$f^{ij}_1, \dots, f^{ij}_{m_{ij}} \in e_iJe_j$ を $k$ 線形空間 $e_iJe_j / e_iJ^2e_j$ の基底に落ちるように固定する。$x_1, \dots, x_n$ を頂点とし、$x_i$ から $x_j$ に $m_{ij}$ 本の辺 $\alpha^{ij}_1, \dots, \alpha^{ij}_{m_{ij}}$ を生やした quiver を $Q$ とする。単位的 $k$ 代数の射 $\varphi: kQ \to A$ を $\varphi(x_i) = e_i$, $\varphi(\alpha^{ij}_l) \coloneqq f^{ij}_l$ となるように定義できる。

まず、$\varphi$ が全射を示す。$J \subset \mathrm{Im}\varphi$ を示せば良い。$B \coloneqq \bigoplus_{i, j, l} kf^{ij}_l$ とすると、$J = B \oplus J^2$。帰納的に $J^r = B^r + J^{r + 1} \ (r \ge 1)$ を示す。$r \ge 1$ で成り立つとすると

$$
\begin{aligned}
  J^{r + 1} &\subset (B^r + J^{r + 1})(B + J^2) \\
  &\subset B^{r + 1} + B^rJ^2 + J^{r + 1}B + J^{r + 3} \\
  &\subset B^{r + 1} + J^rJ^2 + J^{r + 1}J + J^{r + 3} \\
  &\subset B^{r + 1} + J^{r + 2}
\end{aligned}
$$

$J^N = 0$ とすると

$$
J \subset B + B^2 + \cdots + B^{N - 1} \subset \mathrm{Im}\varphi
$$

あとは、$\mathrm{Ker}\varphi$ が admissible なことを示せば良い。まず、$\varphi(R_Q^N) = \varphi(R_Q)^N \subset J^N = 0$ だから $R_Q^N \subset \mathrm{Ker}\varphi$。$y \in \mathrm{Ker}\varphi$ とする

$$
y = \sum_i c_i x_i + \sum_{i, j, l} d^{ij}_l \alpha^{ij}_l + y' \quad (c_i, d^{ij}_l \in k, y \in R_Q^2)
$$

と表示して $\varphi$ を適用すると

$$
\sum_i c_i e_i + \sum_{i, j, l} d^{ij}_l f^{ij}_l + \varphi(y') = 0
$$

$\varphi(y') \in J^2$ だから $\mod J$ で見ると $c_i = 0$ であり、さらに $\mod J^2$ で見ると、$d^{ij}_l = 0$

# $(Q, I)$ の表現

$k$: 体
$Q$: quiver
$I \subset kQ$: イデアル

$Q$ の $k$ 上の表現とは、各頂点 $x \in Q_0$ に $k$ 線形空間 $M_x$ を対応させ、各辺 $\alpha \in Q_1$ に $k$ 線形写像 $\varphi_\alpha: M_{s(\alpha)} \to M_{e(\alpha)}$ を対応させたもの

$(M_x, \varphi_\alpha), (M'_x, \varphi'_\alpha)$: $Q$ の $k$ 上の表現
$(M_x, \varphi_\alpha)$ から $(M'_x, \varphi'_\alpha)$ への射とは、各頂点 $x \in Q$ に $k$ 線形写像 $f_x: M_x \to M'_x$ が対応して、各辺 $\alpha \in Q_1$ に対して

$$
\begin{array}{ccc}
  M_{s(\alpha)} &\xrightarrow{f_{s(\alpha)}}& M'_{s(\alpha)} \\
  \downarrow{\scriptsize{\varphi_\alpha}} && \downarrow{\scriptsize{\varphi'_\alpha}} \\
  M_{e(\alpha)} &\xrightarrow{f_{e(\alpha)}}& M'_{e(\alpha)}
\end{array}
$$

が可換になるもの

$I = \bigoplus_{x, y \in Q_0} xIy$ と分解する

$(Q, I)$ の $k$ 上の表現とは、$Q$ の $k$ 上の表現 $(M_x, \varphi_\alpha)$ であって、任意の $x, y \in Q_0$ と $\rho \in xIy$ に対して、$\rho$ から定まる $k$ 線形写像 $\varphi_\rho: M_x \to M_y$ が $0$ になるものをいう

(単位元を持つとは限らない) 右 $kQ$ 加群 $M$ に対して、以下の同値な条件を課す
(1) $M \cdot kQ = M$
(2) $M = \bigoplus_{x \in Q_0} Mx$

$\mathrm{Mod}\text{--}kQ \simeq \mathrm{Rep}_k(Q)$

まず、$M$ を右 $kQ$ 加群とする。$x \in Q_0$ に対して、$M_x \coloneqq Mx$ とし、$\alpha \in Q_1$ に対して、$\varphi_\alpha \coloneqq \cdot \alpha: M_{s(\alpha)} \to M_{e(\alpha)}$ とすれば、$Q$ の表現 $(M_x, \varphi_\alpha)$ が定まる
逆に、$(M_x, \varphi_\alpha)$ を $Q$ の表現とする。$M \coloneqq \bigoplus_{x \in Q_0} M_x$ とし、$\varphi: kQ \to \mathrm{End}_k(M)$ を $\varphi(x) = i_x \circ p_x \ (x \in Q_0)$, $\varphi(\alpha) \coloneqq i_{e(\alpha)} \circ \varphi_\alpha \circ p_{s(\alpha)} \ (\alpha \in Q_1)$ で定めれば、$kQ$ 加群が定まる

$\mathrm{Mod}\text{--}(kQ / I) \simeq \mathrm{Rep}_k(Q, I)$

$\mathrm{Mod}\text{--}(kQ / I)$ と $I$ が $0$ で作用する右 $kQ$ 加群たちがなす $\mathrm{Mod}\text{--}kQ$ の充満部分圏が一致することから従う
