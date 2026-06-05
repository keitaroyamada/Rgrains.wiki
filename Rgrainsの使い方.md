日本語バージョンの説明書になります。

# Rgrains

<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/1b86cd8b-ebb0-4097-a318-6111d179a578" width="500">

## 1. 導入

粒子の形状は、粒子の特徴を捉えるうえで最も基本的な情報の一つです。このような粒子の特徴は、粉体工学や堆積学など、さまざまな分野で使用されています。特に堆積学では、粒子の大きさや形状は、その履歴や挙動を考えるうえで重要な情報として扱われています。

粒子形状を定量的に表現する試みは古くから行われてきました。その中でも、[Wadell (1932)](https://www.journals.uchicago.edu/doi/10.1086/623964) が定義した円磨度はよく知られています。円磨度は、粒子輪郭の凸部にフィットする小円の平均半径を、最大内接円の半径で割った無次元量であり、0–1の範囲をとる指標です。円磨度は小円半径の平均を用いるため、比較的ロバストな指標です。また、粒子の凸部に着目するため、粒子全体の形状に基づく円形度などの指標と比べて、局所的な形状変化に敏感です。そのため、円磨度は堆積物粒子の識別や供給・運搬プロセスを考えるうえで重要な情報を提供します。

しかし、複雑な形状を持つ天然粒子の円磨度を定義に従って求めることは難しく、時間もかかります。コンピュータやデジタルカメラが普及する前は、[Krumbein (1941)](https://pubs.geoscienceworld.org/sepm/jsedres/article-abstract/11/2/64/94958/Measurement-and-geological-significance-of-shape) が提案した印象図を用いた半定量的な方法が広く使用され、現在でも利用されています。この印象図により、それまで主観的だった粒子形状の評価に一定の客観性が加わり、比較研究が可能となりました。その結果、関連する研究分野は大きく発展しました。一方で、この方法は円磨度が本来持つ連続的な性質を完全に表現できるものではなく、客観性にも限界がありました。

近年、コンピュータやカメラに代表されるデジタル技術の発達により、円磨度を含むさまざまな粒子形状を、より客観的かつ高速に測定・計算できるようになってきました。例えば、[Zheng & Hryciw (2015)](https://www.icevirtuallibrary.com/doi/abs/10.1680/geot.14.P.192) は画像中の粒子輪郭に小円をフィットさせることで円磨度を計算する手法を示しました。また、[Fukuda & Naruse (2020)](https://doi.org/10.2110/jsr.2020.67) は、粒子輪郭に楕円フーリエ解析を適用することで粒子形状を定量化しました。このように、デジタル技術の発達により、粒子形状解析はこれまでにない速度と精度で実施できるようになってきました。

Rgrainsは、画像中の粒子の輪郭抽出、形状解析、結果の出力といった一連の機能を備えた画像解析ソフトウェアです。画像中の粒子の長径、短径、円形度、面積などを計算できます。また、Rgrainsは [Zheng & Hryciw (2015)](https://www.icevirtuallibrary.com/doi/abs/10.1680/geot.14.P.192) のプログラムを改変して内包しており、Wadellの定義に基づく円磨度も計算できます。この点において、Rgrainsは [Zheng & Hryciw (2015)](https://www.icevirtuallibrary.com/doi/abs/10.1680/geot.14.P.192) のプログラムをより使いやすくしたラッパーソフトウェアともいえます。[Zheng & Hryciw (2015)](https://www.icevirtuallibrary.com/doi/abs/10.1680/geot.14.P.192) のプログラムは、MATLABコードとして公開されたコアプログラムであり、利用には一定のハードルがありました。Rgrainsでは、コーディングなしでも円磨度を計算できます。

実際の使用例として、[Ishimura & Yamada (2019)](https://www.nature.com/articles/s41598-019-46584-z) はRgrainsを用いて津波堆積物中の礫の形状を解析し、地形の相似性と海浜礫の分布に基づいて過去の津波規模を推定しました。このように、Rgrainsは粒子ダイナミクスを理解するうえで重要な情報を提供し、粒子挙動の理解に貢献すると考えられます。Rgrainsが新たな視点を提供し、この分野におけるより深く包括的な理解の一助となることを期待しています。

---

## 2. 計測および計算方法

### 2.0. 前処理

Rgrainsは、画像内の粒子形状を計測・計算できます。この計測には二値化画像を使用しますが、二値化画像は粒子の輪郭を適切に再現している必要があります。二値化に適した画像の条件として、十分な解像度を持つこと、全体の明るさが均質であること、被写界深度が十分に深いこと、背景と粒子のコントラストが十分に大きいことが挙げられます。特に、粒子の長径は200 px以上であることが望ましいです。トレース台のようなバックライトの上に粒子を置いて撮影すると、明るさが均質で、コントラストの高い粒子シルエット画像を得ることができます。ただし、最終的な二値化画像が粒子の輪郭を十分に再現できていれば、撮影方法は問いません。Rgrainsでは、入力画像をMATLABの組み込み関数である [`imbinarize`](https://jp.mathworks.com/help/images/ref/imbinarize.html) を用いて二値化します。詳細はリンク先をご確認ください。

### 2.1. 面積、長径、短径（最大投影面における中間軸長）、アスペクト比、円形度

Rgrainsでは、二値化後に各粒子とその周辺領域を切り出します。このとき、`PCD_normalisation` オプションが有効になっている場合、粒子の外接円を計算し、外接円の直径が指定値になるように画像をリサイズして正規化します。Rgrainsは、この画像からMATLABの組み込み関数 [`regionprops`](https://jp.mathworks.com/help/images/ref/regionprops.html) を使用して、面積、長径、短径（中間径）、アスペクト比を計算します。

円形度は、`circularity_type` オプションによって計算方法を選択できます。`circularity_type` が `"legacy"` の場合、円形度は `4*pi*Area/Perimeter.^2` により計算されます。この結果は、R2022b以前のMATLABの計算方法と等価です。一方、`circularity_type` が `"new"` の場合、[`regionprops`](https://jp.mathworks.com/help/images/ref/regionprops.html) を使用して円形度を計算します。

### 2.2. 円磨度

#### 2.2.1. 定義

円磨度の定義は以下のように非常にシンプルです。

$$Roundness = \left({1 \over n} \sum_{k=1}^n r_k \right)/R_{max}$$

ここで、$R_{max}$ は最大内接円の半径、$n$ は粒子輪郭上のコーナー数、$r_k$ は $k$ 番目のコーナーにフィットする小円の半径を表します。

<img src="https://github.com/keitaroyamada/RoundnessForAI/assets/146403785/0a3172fc-6112-4394-b69b-33ba2825e3aa" width="300">

**赤**: 最大内接円

**オレンジ**: コーナーとなる凸部

**緑**: コーナーにフィットする小円

#### 2.2.2. 計算アルゴリズム

Rgrainsでは、円磨度の計算に [Zheng & Hryciw (2015)](https://www.icevirtuallibrary.com/doi/abs/10.1680/geot.14.P.192) がオープンソースで公開している [program](https://jp.mathworks.com/matlabcentral/fileexchange/60651-particle-roundness-and-sphericity-computation) を修正して使用しています。詳細は論文に譲りますが、円磨度の算出に大きな影響を与えるプロセスは大きく分けて3つあります。

1. スムーズな輪郭の推定  
   [Zheng & Hryciw (2015)](https://www.icevirtuallibrary.com/doi/abs/10.1680/geot.14.P.192) のアルゴリズムでは、まず粒子の重心を中心として輪郭を極座標に変換します。変換された輪郭は画像ピクセルに基づくため、離散的な値を持ちます。そのため、このアルゴリズムではMATLABの組み込み関数 [`smooth`](https://jp.mathworks.com/help/curvefit/smooth.html) を用い、[Loess法](https://jp.mathworks.com/help/curvefit/smoothing-data.html#bq_6ys3-3) によって輪郭をスムージングします。このプロセスで、Rgrainsでは **`trace_precision`** と呼ぶパラメータを用いてフィッティングを調整します。下の図は、`trace_precision (α)` を変化させたときのスムージング結果の違いを示しています。α = 0.3では過度に単純化され、α = 0.06では適切にフィットし、α = 0.01では過剰にフィットしていることがわかります。このα値は、スムージングに使用するウィンドウ幅を意味し、粒子輪郭のスムージングに影響します。値が小さくなると、スムージングがより局所的に行われるため、より細かな構造を再現できます。一方で、ノイズや粒子表面のテクスチャの影響を受けやすくなります。解析対象のスケールに応じて、適切なα値を指定することが重要です。

<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/6f678d63-717f-4b4e-979b-9ef5b780fac0" width="800">  
<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/1263a5f8-6478-40cb-aa8d-1ffd208540bb" width="400">

2. コーナーとなる凸部の検出  
   次に、このアルゴリズムでは、スムージングした輪郭から凸部のみを抽出します。このとき使用されるパラメータを、Rgrainsでは **`corner_sensitivity`** と呼びます。このパラメータは、輪郭上の点を結んだ弧と弦の高さ、すなわち矢高の許容限界値を意味します。この値を小さくすると、より小さなコーナーまで検出されます。下図は、`corner_sensitivity` を変化させたときの小円検出結果の違いを示しています。定義上、小さな小円が多く検出されるほど円磨度は小さくなるため、解析対象のスケールに応じて適切な値を探索する必要があります。

<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/12fffbb8-d364-4ff7-90c2-c0c445b28554" width="800">  
<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/3572d3c9-f56c-4a14-a044-0c85e69125f2" width="400">

3. 小円のフィッティング  
   ベストフィット小円は、輪郭上の点から小円までの距離の二乗和を最小化することで求めます。小円の適合度は、Rgrainsで **`circle_precision`** と呼ぶ閾値を用いて、小円の中心から粒子境界までの最小距離と小円の半径を比較することで評価します。下の図は、`circle_precision` を変化させたときの小円フィッティングの違いを示しています。この値は、輪郭のコーナーに接する小円を決定する際の精度を表します。値を小さくすると許容範囲が大きくなり、より粗いフィッティングとなるため、小円と輪郭がずれやすくなります。基本的には高い値が望ましいですが、高すぎる値を指定すると柔軟性が低下し、小円を決定できない場合があります。その結果、少ない小円から円磨度を計算することになり、精度が低下する可能性があります。したがって、適切な値を選択することが重要です。

<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/d3814754-1747-4870-a14e-a0a1b57b3a59" width="800">  
<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/a9969631-78eb-4edc-8171-1fc7d93b9881" width="400">

---

## 3. 動作確認環境

### 3.1. MATLAB toolbox版およびGUI版（MATLAB app）

- MATLAB > 9.13
- Image Processing Toolbox > 11.6
- Curve Fitting Toolbox > 3.8
- ~~Statistics and Machine Learning Toolbox > 12.4~~（v5.0.3から不要）
- ~~Computer Vision Toolbox > 10.3~~（v5.0.3から不要）

### 3.2. GUI版（Windows exe版）

- Windows 10, 11（Intel）
- MATLAB Runtime（MATLAB Runtimeは無料で利用可能です。Rgrainsにはオンラインインストーラーが含まれています。）

---

## 4. インストール

Rgrainsには、MATLAB toolbox版、MATLAB app版、Windows exe版の3つの形式があります。それぞれのインストール方法は以下の通りです。

### 4.1. MATLAB toolbox版

1. レポジトリのファイルをすべてダウンロードします。
2. 解凍後、MATLABでディレクトリ全体をパスに追加します。

### 4.2. GUI版（MATLAB app版）

1. Rgrainsのホームの右側にある [Releases](https://github.com/keitaroyamada/Rgrains/releases) から `Rgrains_vx.x.x_for_matlab.zip` をダウンロードします。
2. MATLABを起動し、Appsタブの「アプリのインストール」からダウンロードしたファイルを選択します。

### 4.3. GUI版（Windows exe版）

1. Rgrainsのホームの右側にある [Releases](https://github.com/keitaroyamada/Rgrains/releases) から `Rgrains_vx.x.x_for_windows.zip` をダウンロードします。
2. 解凍後、`Rgrains_vx.x.x_for_windows.exe` を実行し、ウィザードに従ってインストールします。

---

## 5. 使い方

Rgrainsには、MATLAB toolbox版とGUI版があります。以下、それぞれの使い方について概説します。インストール方法については、「インストール」の項目をご確認ください。

### 5.1. MATLAB toolbox版

Rgrainsはカプセル化されたクラスとして提供されます。簡単な使い方の例は、`Simple_example.m` にあります。以下、この `Simple_example.m` を例に説明します。

#### 5.1.1. インスタンスの作成

まず、Rgrainsのインスタンスを作成します。Rgrainsの機能は `rcalculator` に内包されています。

```matlab
% インスタンスの作成
rg = rgrains();
```

#### 5.1.2. 画像の読み込み

次に、インスタンスに解析対象の画像を読み込みます。画像の読み込みには **`loadImage()`** メソッドを使用します。読み込み可能な画像形式は、MATLABの [`imread`](https://jp.mathworks.com/help/matlab/ref/imread.html) に依存します。必要であれば、`uigetfile()` 関数を使用して、GUIから画像のパスを取得できます。読み込んだ画像は、**`im_in`** プロパティに保持されます。

```matlab
% 画像のパスを取得
[im_name, im_dir] = uigetfile();

% パスに基づいて画像を読み込み
rg.loadImage(fullfile(im_dir, im_name));

% 読み込んだ画像を表示
figure
imshow(rg.im_in)
title('Input image')
```

<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/80caef1e-301e-48b6-88e6-65e92a8c2347" width="500">

#### 5.1.3. 画像の二値化

Rgrainsでは、画像中の粒子を解析するために二値化画像を使用します。二値化方法の詳細は、[`imbinarize`](https://jp.mathworks.com/help/images/ref/imbinarize.html) を参照してください。二値化方法は、デフォルトでは **`Adaptive`** に設定されていますが、画像や被写体によっては、粒子の輪郭を正確に再現できない可能性があります。そのため、二値化画像を確認し、画像ごとに最適な設定を探索する必要があります。二値化の設定は、**`opts_binarise`** プロパティから変更できます。**`binariseImage()`** メソッドは、**`opts_binarise`** プロパティに基づいて二値化を実行します。二値化画像は、**`im_bw`** プロパティに保持されます。

```matlab
% 二値化方法を設定
rg.opts_binarise.upconvert                   = true;
rg.opts_binarise.particle_color              = 'Dark';
rg.opts_binarise.method                      = 'Otsu';
rg.opts_binarise.adaptive_sensitivity        = 0.35;
rg.opts_binarise.noise_thresholds            = [490 Inf];
rg.opts_binarise.ignore_particles_on_borders = true;

% 二値化を実行
rg.binariseImage();

% 二値化した画像を表示
figure
subplot(1,2,1)
    imshow(rg.im_in)
    title('入力画像')
subplot(1,2,2)
    imshow(rg.im_bw)
    title('二値化画像')
```

<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/a384c96c-6686-41e0-b894-1d6ad4490133" width="500">

>[!TIP]
>二値化のオプションは以下の通りです。
>
>- **`upconvert`** ["true", "false" (default: "true")] (heavy option)  
>  画像のジャギーの影響を低減するため、画像を2倍に拡大し、内挿してから処理します。画像の拡大・内挿方法については、[`imresize`](https://jp.mathworks.com/help/matlab/ref/imresize.html) を参照してください。
>
>- **`particle_color`** ["Dark", "Bright" (default: "Dark")]  
>  画像中の粒子の、背景に対する相対的な明るさを指定します。例えば、背景が白で粒子が黒の場合は `"Dark"` を指定します。
>
>- **`method`** ["Adaptive", "Otsu", "Absolute", "Edge", "None" (default: "Adaptive")]  
>  _"Adaptive"_：画像を分割し、各領域に最適な値で二値化を行います。全体に明るさのむらがある場合に適しています。詳細は [`imbinarize`](https://jp.mathworks.com/help/images/ref/imbinarize.html) を参照してください。  
>  _"Otsu"_：ヒストグラムに基づいて二値化を行います。画像中で粒子が占める割合が大きい場合に適しています。詳細は [`imbinarize`](https://jp.mathworks.com/help/images/ref/imbinarize.html) を参照してください。  
>  _"Absolute"_：絶対値に基づいて二値化を行います。閾値は0–1で指定します。  
>  _"Edge"_：独自の二値化法です。半透明な粒子などに適しています。全体をCanny法でエッジ検出し、エッジのモルフォロジー処理により粒子形状を取得します。また、Otsu法と組み合わせることで、輪郭細部の再現性を高めています。ただし、細部の構造が失われやすい点に注意が必要です。感度はCanny法の検出感度で、下限値は0.03、上限値は指定可能であり、デフォルトでは0.05を使用します。  
>  _"None"_：処理を行いません。すでに二値化されている画像を入力する場合に使用できます。ただし、二値化されているように見えてもRGB情報が残っている場合があるため、使用前に画像のプロパティなどを確認してください。
>
>- **`adaptive_sensitivity`** [0–1 (default: 0.35)]  
>  二値化に使用する閾値を指定します。`method` が `"Adaptive"` の場合は感度、`"Absolute"` の場合は閾値、`"Edge"` の場合はエッジ検出感度の上限値として使用されます。詳細は [`imbinarize`](https://jp.mathworks.com/help/images/ref/imbinarize.html) を参照してください。
>
>- **`noise_thresholds`** [0–Inf (default: [490 Inf])] ($pix^2$)  
>  粒子として検出する面積の下限と上限を指定します。例えば、`[490 Inf]` と指定した場合、$490 pix^2$ 以下の粒子は無視されます。
>
>- **`ignore_particles_on_borders`** ["true", "false" (default: "true")]  
>  画像の縁にかかった粒子を無視するかどうかを指定します。画像の縁にかかった粒子は全体を撮影できていないため、正確な形状を測定できません。基本的には `"true"` を推奨します。

#### 5.1.4. 円磨度の計算

円磨度やその他のパラメータは、二値化画像から計算されます。計測方法や計算方法の詳細については、「計測および計算方法」および参考文献をご確認ください。円磨度の計算において、`trace_precision`、`corner_sensitivity`、`circle_precision` は特に重要なパラメータであり、計算結果に大きな影響を与えます。したがって、これらのパラメータは慎重に決める必要があります。Adobe Illustrator用のサポートツール（[RoundnessForAI](https://github.com/keitaroyamada/RoundnessForAI)）も用意しています。計算設定は、**`opts_roundness`** プロパティから変更できます。設定したパラメータに基づいて **`calcRoundness()`** メソッドを実行することで、円磨度を計算できます。**`calcRoundness()`** メソッドは引数なしでも実行可能ですが、UIFigureハンドルを引数に取ることもできます。引数がある場合は、UIFigure上にプログレスバーを表示します。

```matlab
% 円磨度計算に必要なパラメータを設定
rg.opts_roundness.calc_roundness            = true;
rg.opts_roundness.trace_precision           = 0.0600;
rg.opts_roundness.corner_sensitivity        = 0.0170;
rg.opts_roundness.circle_precision          = 0.9960;
rg.opts_roundness.image_scale               = 340;
rg.opts_roundness.PCD_normalisation         = true;
rg.opts_roundness.PCD_size                  = 200;
rg.opts_roundness.filter_inaccurate_outline = false;
rg.opts_roundness.circularity_type          = 'legacy';

% 計算を実行（プログレスバー付き）
f = uifigure();
rg.calcRoundness(f);
close(f)
```

>[!TIP]
>円磨度計算に利用できるオプションは以下の通りです。
>
>- **`calc_roundness`** ["true", "false" (default: "true")]  
>  円磨度を計算する場合は `"true"` にします。円磨度の計算は比較的重い処理です。このオプションを `"false"` にすると円磨度の計算をスキップし、長径、短径、アスペクト比、面積、円形度のみを高速に計算できます。
>
>- **`trace_precision`** [0–1 (default: 0.0600)]  
>  ピクセルで構成された離散的な粒子輪郭をLoess法でスムージングする際のパラメータです。例えば、0.06は全体の6%のウィンドウでスムージングを行うことを意味します。詳細は [`smooth`](https://jp.mathworks.com/help/curvefit/smooth.html#mw_7695cbca-640d-4029-a239-81c9dd8192d0) を参照してください。
>
>- **`corner_sensitivity`** [0–1 (default: 0.0170)]  
>  スムージングされた輪郭から、角となる凸部を検出する際の感度です。
>
>- **`circle_precision`** [0–1 (default: 0.9960)]  
>  検出した凸部にフィットする小円を決定する際に使用する精度です。
>
>- **`image_scale`** [0–Inf (default: 340)] ($pix/cm$)  
>  Rgrainsは、面積（$cm^2$）や長径（cm）などの次元を持つ結果に加え、円磨度やアスペクト比などの無次元量を返します。ピクセル単位の計測結果を実長に変換するため、1 cmが何ピクセルに相当するかを指定します。
>
>- **`PCD_normalisation`** ["true", "false" (default: "true")]  
>  処理する粒子のサイズが極端に異なると、結果や計算速度に影響が出る場合があります。この影響を避けるため、各粒子の外接円直径に基づいて粒子画像をリサイズし、正規化してから円磨度を計算します。この処理により、小さな粒子のフィッティング精度の向上と、大きな粒子の計算速度の向上が期待できます。この際、`image_scale` は内部で自動的に調整されるため、変更する必要はありません。
>
>- **`PCD_size`** [0–Inf (default: 200)] ($pix$)  
>  正規化に使用する外接円直径を指定します。外接円の直径には、200 px以上の値を設定することを推奨します。
>
>- **`filter_inaccurate_outline`** ["true", "false" (default: "false")]  
>  輪郭検出の精度が低い粒子を結果から除外するかどうかを指定します（beta）。
>
>- **`circularity_type`** ["legacy", "new" (default: "legacy")]  
>  円形度の計算方法を指定します。`"legacy"` を選択すると従来の計算方法を使用し、`"new"` を選択すると更新された計算方法を使用します。

#### 5.1.5. 結果の表示

粒子の計測・計算結果は、**`rprops`** プロパティに保存されます。直接アクセスすることもできますが、結果の確認や出力には **`makeResultImage()`**、**`makeResultTable()`**、**`makeSummaryImage()`** メソッドを使用することを推奨します。それぞれのメソッドの使い方は以下の通りです。

__**`makeResultImage()`**__  
抽出した輪郭、最大内接円、小円などをベース画像の上に重ねて描画します。

```matlab
% 結果の表示
rg.opts_plot.base_image                              = 'original';
rg.opts_plot.colour_smoothed_particle_boundaries     = 'magenta';
rg.opts_plot.thickness_smoothed_particle_boundaries  = 1.5;
rg.opts_plot.colour_max_inscribed_circle             = 'red';
rg.opts_plot.thickness_max_inscribed_circle          = 1.5;
rg.opts_plot.colour_corner_circles                   = 'cyan';
rg.opts_plot.thickness_corner_circles                = 0.5;
rg.opts_plot.colour_info_text                        = 'yellow';
rg.opts_plot.font_size_info_text                     = 15;
rg.opts_plot.font                                    = 'Arial';
rg.opts_plot.plot_info                               = 'Particlenumber';

figure
rg.makeResultImage(gca);
```

<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/27a5e40b-d28c-4e17-9588-8d8fd3384a9e" width="500">

>[!TIP]
>オプションは以下の通りです。
>
>- **`base_image`** ["original", "bw" (default: "original")]  
>  ベースとなる画像を指定します。デフォルト値は `"original"` で入力画像を使用します。`"bw"` にすると二値化画像を使用します。
>
>- **`colour_smoothed_particle_boundaries`** [(default: "magenta")]  
>  スムージングした粒子輪郭線の色を指定します。色のオプションは [plot colours](https://jp.mathworks.com/help/matlab/creating_plots/specify-plot-colors.html) を参照してください。
>
>- **`thickness_smoothed_particle_boundaries`** [(default: 1.5)]  
>  スムージングした粒子輪郭線の幅を指定します。
>
>- **`colour_max_inscribed_circle`** [(default: "red")]  
>  最大内接円の線の色を指定します。
>
>- **`thickness_max_inscribed_circle`** [(default: 1.5)]  
>  最大内接円の線の幅を指定します。
>
>- **`colour_corner_circles`** [(default: "cyan")]  
>  小円の線の色を指定します。
>
>- **`thickness_corner_circles`** [(default: 0.5)]  
>  小円の線の幅を指定します。
>
>- **`plot_info`** ["Particlenumber", "Roundness" (default: "Particlenumber")]  
>  図に描画する情報を指定します。粒子番号や円磨度など、`rprops` に格納されている指標であれば描画できます。
>
>- **`colour_info_text`** [(default: "yellow")]  
>  描画する文字の色を指定します。
>
>- **`font`** [(default: "Arial")]  
>  描画する文字のフォントを指定します。使用可能なフォントは使用環境に依存します。
>
>- **`font_size_info_text`** [(default: 15)]  
>  描画する文字のサイズを指定します。

__**`makeResultTable()`**__  
結果をまとめ、テーブルデータを作成します。

```matlab
% テーブルの作成
results_table = rg.makeResultTable();
```

<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/e984a8e0-7d27-4ad6-90fb-c2ed7b4099b7" width="500">

__**`makeSummaryImage()`**__  
結果を取りまとめ、ヒストグラムなどの統計情報を表示します。

```matlab
% まとめ図の作成
SS = get(0, 'ScreenSize');

figure('visible','on','Position',[SS(1) SS(2) SS(3) SS(4)]);
rg.makeSummaryImage(gca)
```

<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/73af26d3-eb1f-4ec8-916c-16c189ccd9ab" width="500">

#### 5.1.6. 結果のエクスポート

結果をファイルとしてエクスポートします。使用可能なオプションは以下の通りです。

```matlab
% エクスポート設定
rg.opts_export.save_bw_image                    = true;
rg.opts_export.save_fitted_image_with_No        = true;
rg.opts_export.save_fitted_image_with_Roundness = true;
rg.opts_export.save_fitted_image_vector         = true;
rg.opts_export.save_summary_image               = true;
rg.opts_export.save_csv                         = true;
rg.opts_export.save_each_circles_csv            = true;
rg.opts_export.save_annotation                  = true;
rg.opts_export.save_edge_annotation             = true;
rg.opts_export.annotation_target                = 'Roundness';
rg.opts_export.save_settings                    = true;

% エクスポートの実行
save_dir = uigetdir();
rg.export(save_dir)
```

- **`save_bw_image`** ["true", "false" (default: "true")]  
  二値化画像を保存します。

- **`save_fitted_image_with_No`** ["true", "false" (default: "true")]  
  粒子番号を付与した画像を保存します。

- **`save_fitted_image_with_Roundness`** ["true", "false" (default: "true")]  
  円磨度を付与した画像を保存します。

- **`save_fitted_image_vector`** ["true", "false" (default: "true")]  
  円磨度計算に使用した輪郭、最大内接円、小円、円磨度を付与した画像を、Adobe Illustratorなどで編集可能なベクトル形式（`.eps`）で保存します。

- **`save_summary_image`** ["true", "false" (default: "true")]  
  結果の統計情報をまとめた図を保存します。

- **`save_csv`** ["true", "false" (default: "true")]  
  結果をCSV形式で保存します。

- **`save_each_circles_csv`** ["true", "false" (default: "true")]  
  各粒子にフィットした小円の情報をCSV形式で保存します。

- **`save_annotation`** ["true", "false" (default: "true")]  
  計測・計算結果をアノテーション形式で保存します。

- **`save_edge_annotation`** ["true", "false" (default: "true")]  
  粒子輪郭のアノテーションを保存します。

- **`annotation_target`** ["Roundness", "Circularity", "Major axis", "Minor axis" (default: "Roundness")]  
  アノテーションに出力する対象指標を指定します。

- **`save_settings`** ["true", "false" (default: "true")]  
  解析に使用したパラメータを保存します。保存したパラメータは **`loadSettings()`** メソッドを使用することで復元できます。

### 5.2. GUI版（Windows exe版およびMATLAB app版）

>[!NOTE]
>インストールについては、「インストール」の項目をご確認ください。
>
>GUI版には一部のオプションのみが実装されています。より高度な操作には、MATLAB toolbox版をご活用ください。

#### 5.2.0. 設定の保存・読み込み

- **[File > Save settings]**  
  解析パラメータや描画色など、すべての設定を保存できます。設定ファイルは拡張子 `.rgrains` で保存されます。中身はMATLABのMATファイルです。バッチ処理の際には、バッチ処理後に自動的に保存されます。

- **[File > Load settings]**  
  保存した設定ファイルを読み込むことができます。

#### 5.2.1. 画像の読み込み

複数の画像をバッチ処理する場合でも、初めに1枚の画像を処理し、最適な解析パラメータを決定することが重要です。まず、解析対象の画像を1枚読み込みます。読み込みは、アプリ左上の **[Load image]** から行います。読み込める画像は、指定した拡張子（例：`.jpg`）の画像に限られます。これはバッチ処理でも同様です。対象画像の拡張子を変更したい場合は、**[Settings > Acquisition > Image type]** から変更できます。

<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/4169f309-8550-4d94-a28c-07d06f300759" width="500">

#### 5.2.2. 画像の二値化

Rgrainsでは、粒子解析を二値化画像に基づいて行います。これは、粒子の正確な輪郭を抽出するために最も重要なプロセスです。粒子の端まで十分に検出できていること、不要な物体（例：ゴミなど）を検出していないことを確認する必要があります。二値化は **[Binarise]** から行います。二値化はMATLAB関数の [`imbinarize`](https://jp.mathworks.com/help/images/ref/imbinarize.html) に依存します。詳細はリンク先をご確認ください。二値化は、デフォルトでは `"Adaptive"` に設定されています。`"Adaptive"` は局所領域の明るさ分布に基づいて二値化を行うため、明るさにむらがある場合に有用です。しかし、画像の大部分を粒子が占める場合など、条件によっては輪郭をうまく再現できないことがあります。以下の設定を使い、粒子輪郭を十分に再現できる最適なパラメータを決定してください。

<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/c614b76d-1de2-45bc-aba7-7be88339816c" width="500">

>[!TIP]
>二値化のオプションは以下の通りです。
>
>- **`Particle color`** ["Dark", "Bright" (default: "Dark")]  
>  対象とする粒子の相対的な明るさを指定します。例えば、背景が白で粒子が黒色の場合は `"Dark"` を選択します。
>
>- **`Method`** ["Adaptive", "Otsu", "Absolute", "Edge", "None" (default: "Adaptive")]  
>  _"Adaptive"_：画像を分割し、各領域に最適な値で二値化を行います。全体に明るさのむらがある場合に適しています。詳細は [`imbinarize`](https://jp.mathworks.com/help/images/ref/imbinarize.html) を参照してください。  
>  _"Otsu"_：ヒストグラムに基づいて二値化を行います。画像中で粒子が占める割合が大きい場合に適しています。詳細は [`imbinarize`](https://jp.mathworks.com/help/images/ref/imbinarize.html) を参照してください。  
>  _"Absolute"_：絶対値に基づいて二値化を行います。値は0–1で指定します。  
>  _"Edge"_：独自の二値化法です。半透明な粒子などに適しています。全体をCanny法でエッジ検出し、エッジのモルフォロジー処理により粒子形状を取得します。また、Otsu法と組み合わせることで、輪郭細部の再現性を高めています。ただし、細部の構造が失われやすい点に注意が必要です。感度はCanny法の検出感度で、下限値は0.03、上限値は指定可能であり、デフォルトでは0.05を使用します。  
>  _"None"_：処理を行いません。すでに二値化されている画像を入力する場合に使用できます。ただし、二値化されているように見えてもRGB情報が残っている場合があるため、使用前に画像のプロパティなどを確認してください。
>
>- **`Sensitivity`** [0–1 (default: 0.35)]  
>  二値化時の閾値を指定します。`"Adaptive"` の場合は感度、`"Absolute"` の場合は閾値、`"Edge"` の場合はエッジ検出の上限感度として使用されます。詳細は [`imbinarize`](https://jp.mathworks.com/help/images/ref/imbinarize.html) を参照してください。
>
>- **`Noise thresholds`** [0–Inf (default: [490 Inf])] ($pix^2$)  
>  粒子の面積（$pix^2$）に基づいて、採用する下限値と上限値を指定します。例えば、`[490 Inf]` と指定した場合、$490 pix^2$ 以下の粒子を無視して二値化します。細かなゴミなどの除去に有効です。
>
>- **`Image scale`** [0–Inf (default: 340)] ($pix/cm$)  
>  Rgrainsは、直径や面積などの解析結果を実長単位で返します。そのため、使用する写真において1 cmが何ピクセルに相当するかを正確に指定する必要があります。物差しを撮影し、画像編集ソフトなどで計測してスケールを入力してください。
>
>- **`Settings > Binarisation > Upconvert`** ["true", "false" (default: "false")] (heavy option)  
>  画像はピクセルで構成されているため、解像度が十分でない場合、ジャギーの影響が出やすくなります。このオプションでは、画像を内挿して2倍に拡大してから処理することで、その影響の低減を試みます。処理が重くなるため、必要に応じて使用してください。また、このオプションを使用する場合、`Image scale` は内部で自動的に調整されるため、変更する必要はありません。画像の拡大方法については [`imresize`](https://jp.mathworks.com/help/matlab/ref/imresize.html) を参照してください。
>
>- **`Settings > Binarisation > Ignore particles on borders`** ["true", "false" (default: "true")]  
>  画像の端にかかり、全体を撮影できていない粒子を無視するかどうかを指定します。粒子全体を撮影できていない場合、正確な解析ができないため、基本的には `"true"` を推奨します。

#### 5.2.3. 円磨度の計算

二値化画像から、円磨度や長径などを計算します。**[Analysis]** ボタンをクリックすると計算が実行されます。計算方法の詳細については、「計測および計算方法」の項目をご確認ください。円磨度の解析では、`trace_precision`、`corner_sensitivity`、`circle_precision` が精度に大きく影響します。そのため、これらのパラメータは慎重に決定する必要があります。Adobe Illustrator上で動作するサポートツールも用意しています（[RoundnessForAI](https://github.com/keitaroyamada/RoundnessForAI)）。

<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/bb4eea74-d786-4555-92cf-cae5abe05e92" width="500">

>[!TIP]
>円磨度の計算オプションは以下の通りです。
>
>- **`Trace precision`** [0–1 (default: 0.0600)]  
>  ピクセルで構成された離散的な粒子輪郭をLoess法でスムージングする際のパラメータです。例えば、0.06は全体の6%のウィンドウでスムージングを行うことを意味します。詳細は [`smooth`](https://jp.mathworks.com/help/curvefit/smooth.html#mw_7695cbca-640d-4029-a239-81c9dd8192d0) を参照してください。
>
>- **`Corner sensitivity`** [0–1 (default: 0.0170)]  
>  スムージングされた輪郭から、角となる凸部を検出する際の感度です。
>
>- **`Circle precision`** [0–1 (default: 0.9960)]  
>  検出した凸部にフィットする小円を決定する際に使用する精度です。
>
>- **`Settings > Analysis > Apply PCD normalisation`** ["true", "false" (default: "true")]  
>  処理する粒子のサイズが極端に異なると、結果や計算速度に影響が出る場合があります。この影響を避けるため、各粒子の外接円直径に基づいて粒子画像をリサイズし、正規化してから円磨度を計算します。この処理により、小さな粒子のフィッティング精度の向上と、大きな粒子の計算速度の向上が期待できます。この際、`Image scale` は内部で自動的に調整されるため、変更する必要はありません。
>
>- **`PCD size`** [0–Inf (default: 200)] ($pix$)  
>  正規化に使用する外接円直径を指定します。外接円の直径には、200 px以上の値を設定することを推奨します。

#### 5.2.4. 結果の描画

Rgrainsは円磨度の計算後、自動的に結果を画面右側に描画します。線の色などは、**[Settings > Plot]** から変更できます。また、**[Replot]** ボタンを押すことで、設定を反映して再描画できます。

>[!TIP]
>オプションは以下の通りです。
>
>- **`Settings > Plot > Base image`** ["original", "bw" (default: "original")]  
>  描画の土台となる画像を指定します。元画像を使う場合は `"original"`、二値化画像を使用する場合は `"bw"` を指定します。
>
>- **`Settings > Plot > Particle boundaries colour`** [(default: "magenta")]  
>  スムージングした粒子輪郭の色を指定します。
>
>- **`Settings > Plot > Maximum inscribed circle colour`** [(default: "red")]  
>  最大内接円の色を指定します。
>
>- **`Settings > Plot > Corner small circles colour`** [(default: "cyan")]  
>  コーナーにフィットする小円の色を指定します。
>
>- **`Settings > Plot > Text colour`** [(default: "yellow")]  
>  円磨度や粒子番号などの文字の色を指定します。
>
>- **`Settings > Plot > Plot font`** [(default: "Arial")]  
>  円磨度や粒子番号などの文字のフォントを指定します。使用可能なフォントはPC環境によって異なります。

#### 5.2.5. 結果のエクスポート

**[Export]** ボタンを押すことで、結果をエクスポートできます。エクスポートするデータの種類は、**[Settings > Export]** から指定できます。

<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/1b86cd8b-ebb0-4097-a318-6111d179a578" width="500">

>[!TIP]
>エクスポートのオプションは以下の通りです。
>
>- **`Settings > Export > Save BW image`** ["true", "false" (default: "true")]  
>  二値化画像（JPEG）を出力します。
>
>- **`Settings > Export > Save fitted image with Number`** ["true", "false" (default: "true")]  
>  粒子番号を付与した画像を出力します。
>
>- **`Settings > Export > Save fitted image with Roundness`** ["true", "false" (default: "true")]  
>  円磨度を付与した画像を出力します。
>
>- **`Settings > Export > Save fitted image as vector`** ["true", "false" (default: "false")]  
>  円磨度の計算に使用した輪郭、最大内接円、小円などを描画した画像を、Adobe Illustratorなどで編集可能なEPS形式で出力します。
>
>- **`Settings > Export > Save summary image`** ["true", "false" (default: "true")]  
>  計測・計算結果をヒストグラムとして出力します。
>
>- **`Settings > Export > Save csv`** ["true", "false" (default: "true")]  
>  計測・計算結果をテーブルデータとして出力します。画像から計算された粒子の平均 L\*a\*b\* も同時に出力できますが、正しい値を得るためには、画像全体の明るさを均質にし、事前に色を較正する必要があります。
>
>- **`Settings > Export > Save settings`** ["true", "false" (default: "false")]  
>  Rgrainsで計測・計算に使用したすべてのパラメータ設定を画像ごとに出力します。バッチ処理時に、バッチごとにのみ設定ファイルを出力したい場合は `"false"` のままで構いません。
>
>- **`Settings > Export > Save annotation [___]`** ["Roundness", "Circularity", "Major axis", "Minor axis" (default: "Roundness")]  
>  計測・計算結果を、深層学習で利用可能なVOC形式（`.xml`）で出力します。

#### 5.2.6. バッチ処理

フォルダ内のすべての画像ファイルを分析したい場合は、バッチ処理を行います。**[Batch > Run from folder]** をクリックして実行し、画像フォルダと保存フォルダを指定します。指定後、設定済みのパラメータに基づいて、画像の読み込み、二値化、円磨度の計算、エクスポートが行われます。

<img src="https://github.com/keitaroyamada/Rgrains/assets/146403785/578d2860-bc88-4f39-96aa-e22c81a2e52c" width="500">

---

## 6. 引用

引用例を以下に示します。

- Rgrains自体、または二値化やエクスポートを含む一連の処理を引用する場合
  - Yamada, K. (2023). Rgrains [Computer software]. https://github.com/keitaroyamada/Rgrains.
  - We used Rgrains (Version 5.0.0) to calculate roundness.

- 二値化後の画像から円磨度を計算する方法、またはコアプログラムを引用する場合
  - Zheng, J., & Hryciw, R. D. (2015). Traditional soil particle sphericity, roundness and surface roughness by computational geometry. *Géotechnique*, 65(6), 494–506. https://www.icevirtuallibrary.com/doi/abs/10.1680/geot.14.P.192

> [!NOTE]
> RgrainsはVer. 4.11.0までは非公開バージョンです。Rgrains v5.0.0は、Rgrains v4.11.0のメソッドをカプセル化し、依存ツールボックスやライセンスを整理したものであり、主要なアルゴリズムに変更はありません。また、Rgrains v5.0.0はRgrains v4.11.0と同じ結果を返すことを確認しています。

---

## 7. 参考文献

- [Wadell (1932) Volume, Shape, and Roundness of Rock Particles](https://www.journals.uchicago.edu/doi/10.1086/623964)
- [Krumbein (1941) Measurement and geological significance of shape and roundness of sedimentary particles](https://pubs.geoscienceworld.org/sepm/jsedres/article-abstract/11/2/64/94958/Measurement-and-geological-significance-of-shape)
- [Zheng & Hryciw (2015) Traditional soil particle sphericity, roundness and surface roughness by computational geometry](https://www.icevirtuallibrary.com/doi/abs/10.1680/geot.14.P.192)
  - [Source code](https://jp.mathworks.com/matlabcentral/fileexchange/60651-particle-roundness-and-sphericity-computation)
- [Ishimura & Yamada (2019) Palaeo-tsunami inundation distances deduced from roundness of gravel particles in tsunami deposits](https://www.nature.com/articles/s41598-019-46584-z)
- [Fukuda & Naruse (2020) Shape difference of mud clasts depending on depositional facies: application of newly modified elliptic Fourier analysis to hybrid event beds](https://doi.org/10.2110/jsr.2020.67)

---