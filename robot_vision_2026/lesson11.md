---
marp: true
---

<!-- footer: "ロボットビジョン第11回" -->

# ロボットビジョン

## 第11回: NeRFと3DGS

千葉工業大学 上田 隆一

<br />

<span style="font-size:70%">This work is licensed under a </span>[<span style="font-size:70%">Creative Commons Attribution-ShareAlike 4.0 International License</span>](https://creativecommons.org/licenses/by-sa/4.0/).
![](https://i.creativecommons.org/l/by-sa/4.0/88x31.png)

---

<!-- paginate: true -->

## 今日やること

- SfM（structure from motion）
    - 本当は細かくやるべきだけど概要だけ
- NeRF（neural radiance fields）
- 3DGS（3D Gaussian splatting）

---

## SfM（structure from motion）

- カメラ画像からカメラの位置・姿勢と被写体の3次元形状を復元する問題・技術
    - 位置・姿勢は以後あわせて「姿勢」と表現
    - 参考: COLMAP[[Schönberger2016]](https://ieeexplore.ieee.org/document/7780814)
- SLAM（simultaneous localization and mapping）との違い
   - Visual SLAMとあまり変わらないが、より被写体の形状に興味がある
       - 基本的なSfMはカメラの移動量を画像だけから求めようとする
       - SLAMはロボットの移動する空間にも興味がある
       - SLAMでは同じ被写体が念入りに撮れないことがある
- ここではCOLMAP[[Schönberger2016]](https://ieeexplore.ieee.org/document/7780814)に基づいて説明
    - [同作者の別の論文のデモ](https://www.youtube.com/watch?v=11awtGWSqQU)

---

### 特徴点を利用したSfMの処理の流れ

- カメラを用意
- 被写体をいろんなところから写して画像を得る
    - 画像$I_{1:N_I}$を得る
- 各画像からSIFT等の特徴点をとる
    - 画像$I_i$に対し、$(\boldsymbol{x}, \boldsymbol{f} )_{1:N_{F_i}}$を得る
        - $\boldsymbol{x}$が画像上の座標、$\boldsymbol{f}$が特徴量のベクトル
- 共通の特徴点を持つ画像のペアを見つけていく
    - ペア: $(I_a, I_b)_{1:N_\text{pair}}$（$1 \le a < b \le N_I$）
    - 特徴量のペアもできる
    （右図。SfMのものじゃないけど）

![bg right:30% 90%](https://upload.wikimedia.org/wikipedia/commons/3/3d/Matching_of_two_images_using_the_SIFT_method.jpg)

<span style="font-size:70%">画像: [CC BY-SA 3.0 by Indif](https://commons.wikimedia.org/wiki/File:Matching_of_two_images_using_the_SIFT_method.jpg)</span>

---

### 特徴点を利用したSfMの処理の流れ（続き）

- 各画像のペア: $(I_a, I_b)$について互いが撮影されたときのカメラの相対位置を計算
    - 相対位置の計算方法（手法により異なる）
        - 基本行列$E$を求める（カメラのキャリブレーションが済んでいる場合）
        - 基礎行列$F$を求める（↑済んでいない場合に対応するとき）
        - 他、ホモグラフィー行列や三焦点テンソルなど
- 世界座標系にひとつずつカメラの姿勢を置いていく
- バンドル調整<span style="color:red">$\Rightarrow$この出力をNeRFや3DGSに使う</span>
    - graph-based SLAMの要領（最小二乗法）で全カメラの姿勢を調整
- 各画像のピクセルの位置を世界座標系で確定させていく

---

## NeRF（neural radiance fields）[[Mildenhall2020]](https://arxiv.org/abs/2003.08934)

- 前ページのように、カメラの姿勢と画像のペアから3次元空間を復元していく
- 従来のSfMの手法と何が違う？
    - 光の透過も扱えて再現性が高い（論文中に多くの例、比較あり）
- 使用例
    - https://youtu.be/0zE6NXpTNBQ
    - https://youtu.be/lR7XpLLbm0s

---

### 色の表現方法

- ある3次元空間中の点の光（radiance、輝き）を次の関数で表現
    - $(r, g, b) = \text{RGB}(x, y, z, \theta, \phi)$
        - 点の位置と視線の向きで色を決める
            - <span style="color:red">向きで色を変える</span>: リアルな表現のために重要（3DGSでも利用）
        - 図4に視点で色を変える効果の例
    - $\sigma = \sigma(x, y, z)$
        - 点の位置で「密度」を決める
            - 密度が低いほど光が透過
- まとめて$(r, g, b, \sigma) = \boldsymbol{f}_{\boldsymbol{w}}(x,y,z,\theta,\phi)$をANNで表現

![bg right:28% 100%](./figs/color_difference.svg)

---

### 学習方法

1. SfMでどこから撮影したか分かっている画像を用意
2. 画像が撮られた姿勢から$\boldsymbol{f}_{\boldsymbol{w}}$を使って画像を復元
    - 視線上の$(r,g,b,\sigma)$の値から各画素の色を決定
3. 1の画像と2の画像の各ピクセルの2乗誤差を損失関数に

![bg right:40% 100%](./figs/nerf_training.svg)

---

### 構造（[論文](https://arxiv.org/abs/2003.08934)の図7）


- 基本は全結合層+ReLUで構成
    - 図中の「$\gamma$」についてはあとで
- 入力（3箇所）
    - 最初に位置$\boldsymbol{x} = (x,y,z)$を入力
    - 中間で再度、位置$\boldsymbol{x} = (x,y,z)$を連結
    - 後ろの層で$\boldsymbol{d} = (\theta, \phi)$を連結
- 出力（2箇所）
    - $\boldsymbol{d}$を連結する層の1つを$\sigma$値に（$\sigma$値は向きに無関係なので）
    - 最終層の出力を$(r,g,b)$値に（向きを考慮）


---

### 図中の「$\gamma$」

- 位置や向きのベクトルを$2L$倍に拡張
    - 論文の実装では$L=10$
        - $\boldsymbol{x}$（3次元）を60次元に
        - $\boldsymbol{d}$（2次元）を40次元に
- 拡張の式（位置埋め込みに似ている）
    - $\boldsymbol{\gamma}(p) = [\sin (2^0\pi p), \cos(2^0\pi p), \sin (2^1\pi p), \cos(2^1\pi p), \dots,$
    $\qquad\qquad\sin (2^{L-1}\pi p), \cos(2^{L-1}\pi p)]$
        - $p$には$x,y,z,\theta,\phi$が入る
- なんで拡張するのか？
    - 値の桁の小さいところも強調して、色の変化量が大きいところの解像度を上げたい（図4に比較）

---

## 3D Gaussian splatting（3DGS）[[Kerbl2023]](https://arxiv.org/pdf/2308.04079)

- NeRFのような光の表現を、ガウス分布を空間中に置いて表現
    - ガウス分布: $\mathcal{N}(\boldsymbol{x} | \boldsymbol{\mu}, \Sigma) =$
    $\frac{1}{\sqrt{(2\pi)^n |\Sigma|}}
	\exp\left\{-\frac{1}{2}(\boldsymbol{x} - \boldsymbol{\mu})^\top \Sigma^{-1} (\boldsymbol{x} - \boldsymbol{\mu}) \right\}$
       - 3次元中で楕円状にぼやっと広がる色の塊
- ANNは使わない（使う必要がなかった）
   - 講師の解釈: たぶん局所的な計算で済むのでそんなに複雑な関数（ANN）の表現が不要
   - 計算時間も少ない（論文の図1）: NeRFの48時間に対して6分

![bg right:25% 90%](figs/3d_gaussians.svg)

---

### 3DGSの使用例

- [例その1](https://www.youtube.com/watch?v=mD0oBE9LJTQ)
   - 水面への映り込みなどに注目
- [例その2](https://www.youtube.com/watch?v=iz4fGWnEH2s)
   - 作り方も見せてくれてます
- [NVIDIAのチュートリアル](https://www.youtube.com/watch?v=zLIOZ7g4kfA)


---

### 空間中に置くガウス分布と付随するパラメータ

次のような数十パラメータの要素（ガウス分布+付帯するパラメータ）を数百万使用

- $\mathcal{N}(\boldsymbol{\mu}, \Sigma)$
    - $\boldsymbol{\mu}$: 3次元空間中の位置（中心。3パラメータ）
    - $\Sigma$: 共分散行列（7パラメータ。後述）
- 値$\alpha$（$0\le \alpha \le 1$）で（不）透明度を表現（1パラメータ）
    - 誤差を微分で補正するためにシグモイド関数で表現
- 球面調和関数のパラメータ（27パラメータや48パラメータなど。後述）
    - NeRFと同様、見る方向によって色を変えるために使う
    - ANNなら勝手に計算してくれるが、ANNでないのでモデル化が必要


---

### 共分散行列$\Sigma$の表現

- 計算には$\Sigma = RSS^\top R^\top$という表現を使用
    - $S$: スケーリング行列（3次元の対角行列なので3パラメータ）
        - $S = \begin{pmatrix}
            \sigma_1 & 0 & 0 \\
            0 & \sigma_2 & 0 \\
             0 & 0 & \sigma_3
        \end{pmatrix}$
    - $R$: 回転行列（クォータニオンでパラメータづけられ4パラメータ）
        $R=2\begin{pmatrix}
            1/2-(q_j^2+ q_k^2) & q_iq_j - q_rq_k & q_i q_k + q_r q_j \\
            q_i q_j + q_r q_k & 1/2 - (q_i^2 + q_k^2) & q_j q_k - q_r q_i \\
            q_i q_k - q_r q_j & q_j q_k + q_r q_i & 1/2 - (q_i^2 + q_j^2)
        \end{pmatrix}$
- 理由: 共分散行列として必要な要件を満たす（固有値が負にならない）

---

### 球面調和関数（spherical harmonics）を利用した色（放射輝度）の表現[[Sloan2002]](https://dl.acm.org/doi/10.1145/566654.566612)

- 球面調和関数
   - 雑な説明: 球面上でのフーリエ変換のようなもの
   - RGBそれぞれに対して用意すると、球面上の任意の点のRGBを表現できる
   - ラプラス方程式の解で構成（電子軌道と同じ）
       - 高い周波数成分を増やしていくと細かい表現が可能に
- 図: 球面に数値の大小を濃淡で描いたもの
    - 下にいくほど高い周波数成分を持つ

![bg right:25% 100%](https://upload.wikimedia.org/wikipedia/commons/1/12/Rotating_spherical_harmonics.gif)

$\qquad\qquad\qquad$<span style="font-size:60%">(画像: [Image by Cyp CC BY-SA 3.0](https://en.wikipedia.org/wiki/Spherical_harmonics#/media/File:Rotating_spherical_harmonics.gif))

---

### 球面調和関数を利用した色の表現（詳細）

- ひとつの色に対して$f(\theta,\varphi) = \sum_{\ell=0}^{n-1}\sum_{m=-\ell}^\ell w_\ell^m y_\ell^m(\theta, \varphi)$
    - $w_\ell^m$: パラメータ
    - $y_\ell^m$: 基底関数（関数を分解した部品）
    - 極座標$(\theta, \varphi)$
        - $(x,y,z) = (\sin\theta \cos\varphi, \sin\theta \sin\varphi, \cos\theta )$
        - 球面の点の極座標を$(\theta, \varphi)$で表現
- 原子では$n$の数が電子軌道の数に相当
    - $\ell$が軌道
    - $n$に対してパラメータ数は$3n^2$に
        - $n=3, 4$だとそれぞれ$27, 48$

![bg right:25% 100%](https://upload.wikimedia.org/wikipedia/commons/1/12/Rotating_spherical_harmonics.gif)

---

### 基底関数

- 複素数表現
    - $Y_\ell^m(\theta, \varphi) = K_\ell^m e^{im\varphi} P_\ell^{|m|}(\cos\theta)$
       - $K_\ell^m = \sqrt{\dfrac{(2\ell + 1)(\ell - |m|)!}{4\pi(\ell + |m|)!}}$（正規化定数）
       - $P_\ell^{|m|}$: [ルジャンドル陪関数](https://en.wikipedia.org/wiki/Associated_Legendre_polynomials)
           - 参考: [都立大の中谷先生の講義資料](https://theochem.fpark.tmu.ac.jp/hada/lecture_information/Chap07.pdf)の(7.6)に実際の式（化学のテキスト）
- 実数表現（これを使う）
    - $y_\ell^m = \begin{cases}
        \sqrt{2}\text{Re}(Y_\ell^m) & (m > 0) \\
        \sqrt{2}\text{Im}(Y_\ell^m) & (m < 0) \\
        Y_\ell^0 & m = 0
    \end{cases}$

---

### 学習

- NeRFと同じ点: モデルから画像を作って元の画像と比較してパラメータ修正
    - パラメータ: ガウス分布の位置・共分散行列のパラメータ、球面調和関数のパラメータ
    - 1層しかないANNと捉えることができる
- NeRFと異なる点: ガウス分布が増えたり減ったりする
    - 次ページ


---

### ガウス分布の個数

- 初期値: SfMで計算に使った特徴点の数だけ
    - 必要な数より少ない
    - 数を増やしていく
- ガウス分布を加減する操作
    - 増やす操作（あるガウス分布の位置の誤差が大きいとき）: cloneとsplit
        - clone（ガウス分布が小さい場合）: ガウス分布を複製してそばに置く
        - split（ガウス分布が大きい場合）: ガウス分布を分割
    - 減らす操作: pruning
        - $\alpha$が閾値以下 or 共分散が大きすぎると消去

---

## まとめ

- SfM、NeRFと3DGSを概要だけさらっと
    - さらっとですみません
- NeRFと3DGS
    - 点に単色を割り当てるSfMに対し、視線で色を変えることで表現力をあげた

