日本語バージョンの説明書になります。

# Rgrains

<img src=https://github.com/keitaroyamada/Rgrains/assets/146403785/1b86cd8b-ebb0-4097-a318-6111d179a578 width="500" >


## 1. Introduction
The shape of particles is one of the essential pieces of information for understanding their characteristics. It is utilised in various fields, such as powder engineering, sedimentology and etc. Because the shape and size of a particle are strongly related to its behaviour and their history, these are treated as crucial information in sedimentology.　　

There have been attempts to quantitatively express the shape of particles since old days. Particularly famous is the "Roundness" defined by [Wadell (1932)](https://www.journals.uchicago.edu/doi/10.1086/623964). "Roundness" is a ratio calculated by dividing the average diameter of the small circles that touch the convex parts of a particle's contour by the diameter of the largest inscribed circle, and it is represented in a range of 0-1. Since "Roundness" uses the average of small circles, it is a relatively robust indicator. It focuses on convex parts, making it more sensitive to shape changes than indices calculated from the entire shape of the particle, like "Circularity." Hence, “Roundness” provides valuable information for identifying sediment particles and considering their processes.

However, measuring the "Roundness" of natural particles with complex shapes is difficult and time-consuming. In the era before digital cameras and computers, it was common to use impression diagrams proposed by [Krumbein (1941)](https://pubs.geoscienceworld.org/sepm/jsedres/article-abstract/11/2/64/94958/Measurement-and-geological-significance-of-shape) for semi-quantitative measurements. This diagram added a degree of objectivity to the previously subjective particle shapes, enabling comparative analysis and significantly expanding the field of research. This played a significant role in their time, but they were not entirely objective and did not fully represent the continuous nature of "Roundness."

Recently, with the advancement of digital technologies like cameras and computers, it has become possible to measure various shapes, including the theoretical "Roundness" defined by Wadell, more objectively and quickly. For example, [Zheng & Hryciw (2015)](https://www.icevirtuallibrary.com/doi/abs/10.1680/geot.14.P.192) succeeded in calculating "Roundness" by fitting small circles to the contours of particles in images. Furthermore, [Fukuda & Naruse (2020)](https://doi.org/10.2110/jsr.2020.67) succeeded in quantifying shapes by applying Elliptic Fourier Analysis to the contours of particles in images. Thus, with the evolution of digital technologies, particle shape analysis has achieved unprecedented levels of precision and speed.

Rgrains is an image analysis software equipped with a series of functions for extracting contours from images, measuring shapes, and outputting results as images or tables. Rgrains can calculate the area, circularity, major and minor axis lengths of particles. Furthermore, this software, drawing upon [Zheng & Hryciw (2015)](https://www.icevirtuallibrary.com/doi/abs/10.1680/geot.14.P.192)'s innovative techniques, can also calculate "Roundness" according to Wadell's definition. In a way, it can be considered a wrapper software for [Zheng & Hryciw (2015)](https://www.icevirtuallibrary.com/doi/abs/10.1680/geot.14.P.192)'s program. [Ishimura & Yamada (2019)](https://www.nature.com/articles/s41598-019-46584-z) used Rgrains to analyse the shapes of gravel in tsunami deposits, estimating the magnitude of past tsunamis based on the similarity between terrain and particle shapes. In this way, Rgrains equips researchers with a nuanced understanding of particle dynamics, facilitating a deeper exploration of particle behaviour. We sincerely hope that this application, Rgrains, will significantly expand the horizons of scientific inquiry, opening new avenues for research and fostering a deeper, more comprehensive understanding in the field.

---
## 2. Methods of measuremnt and calculation
### 2.0. Pretreatments
Rgrains can measure and calculate the shape of particles in the image. Binarised images are used for the measurement, but the images must adequately represent the contours of the particles. Suitable images for binarisation are those with sufficient resolution, homogeneous brightness, a deep depth of field, and a large contrast between the particles and the background. Specifically, the major axis lenngth of the particles should be at least 200 pix. In addition, to obtain a homogeneous brightness, high-contrast particle silhouette, the use of backlight panels, such as tracing stands, is suitable. However, any method is acceptable as long as the final result is a binarised image with well-reproduced particle contours. After taking images, the images are binarised using matlab's built-in functions of [imbinarize](https://jp.mathworks.com/help/images/ref/imbinarize.html). Please apply the appropriate method to the image. See link for details.

### 2.1. Area, major/minor length, Circularity and aspect ratio
After binarisation, Rgrains crops out the particle and its surrounding area. At this time, if the PCD normalisation option is enable, it calculates the particle's circumscribed circle and resizes the image so that the size of the circumscribed circle is the size you specified. The cropped binarised image is then measured for its are, major axis length, minor axis length, aspect ration and circularity using matlab's built-in function of [regionprops](https://jp.mathworks.com/help/images/ref/regionprops.html). See link for details.

### 2.2.Roundness
#### 2.2.1. Definition
The roundness is one of the useful parameters for grain shapes. The definition is extremely simple as below.

$$Roundness = \left({1 \over n} \sum_{k=1}^n r_k \right)/R_{max}$$

where $R_{max}$ is the radious of maximum inscribed circle, $n$ is number of corners in the circumference and $r_i$ is the radious of $i$ th corner concaveture.

<img src=https://github.com/keitaroyamada/RoundnessForAI/assets/146403785/0a3172fc-6112-4394-b69b-33ba2825e3aa width="300" >

**red**: maximum inscribed circle

**orange**: corner convex curve

**green**: small circles that fits in the corner convex curve

#### 2.2.2. Calculation
Rgrains calculates "Roundness" using the modified [program](https://jp.mathworks.com/matlabcentral/fileexchange/60651-particle-roundness-and-sphericity-computation) of [Zheng & Hryciw (2015)](https://www.icevirtuallibrary.com/doi/abs/10.1680/geot.14.P.192). See link for details. Briefly, the critical process is divided into three parts:  
1. detecting counters  
   The program uses the particle's centre of gravity to convert the contour to polar coordinates. Coordinate-transformed contours are discrete because they are based on pixels of the image. Thus, the program uses matlab's built-in function of "[smooth](https://jp.mathworks.com/help/curvefit/smooth.html)" with lowess method to smooth discrete contours. In this process, the program uses a parameter called *"trace_precision"* in Rgrains to adjust the fitting.
2. detecting convex curve  
   The program extracts only convex curves from smooth contours using a parameter called *"corner_sensitivity"* in Rgrains. This parameter represents the maximum allowable distance between the arc of the curve and its corresponding chord. It determines the number of straight-line segments required to approximate the curve with sufficient accuracy.
4. fitting small circles  
   The best-fit circle for particle corners is determined by minimising the sum of squares of distances from the points to the circle. The circle's suitability is then assessed by comparing its radius with the minimum distance from the circle's centre to the particle boundary, using a threshold value called *"circle_precision"* in Rgrains to ensure accuracy.
   
---
## 3. 動作確認環境
### 3.1. CUIバージョン（クラス） および GUIバージョン (matlab app)
- Matlab > 9.13 
- Image processing toolbox > 11.6
- Curve Fitting Toolbox > 3.8
- ~~Statistics and Machine Learning Toolbox > 12.4~~　（v5.0.3から不要になりました）
- ~~computer vision toolbox > 10.3~~　（v5.0.3から不要になりました）

### 3.2. GUIバージョン (windows exe版) 
- Windows 10, 11 (Intel)
- Matlab Runtime (Matlab Runtimeは無料で利用可能です。Rgrainsにはオンラインインストーラーがついています。)

---
## 4. インストール
Rgrainsには3つのバージョンが存在します。それぞれのインストール方法は以下の通りです。
### 4.1. CUIバージョン(Matlab code)
1. レポジトリのファイルをすべてダウンロードします。
2. 解凍後、Matlabでディレクトリ全体を「パスに追加」します。

### 4.2. GUIバージョン (matlab app版)
1. Rgrainsのホームの右側にある「releases」から「Rgrains_vx.x.x_for_matlab.zip」をダウンロードします。
2. Matlabを起動し、アプリタブの「アプリのインストール」からダウンロードしたファイルを選択します。

### 4.3. GUIバージョン (windows exe版)
1. Rgrainsのホームの右側にある「releases」から「Rgrains_vx.x.x_for_windows.zip」をダウンロードします。
2. 解凍後、Rgrains_vx.x.x_for_windows.exeを実行し、ウィザードに従ってインストールします。

---
## 5. 使い方
RgrainsにはCUI版とGUI版があります。以下、それぞれの使い方について概説します。

Rgains is encapsulated by object-oriented. Both versions depend on this encapsulated core process of "rcalculator". The usage of each version is as follows.
### 5.1. CUI version
Rgains is encapsulated by object-oriented. The simple usage is shown in the example code in the link below. Below is an explanation of this example.


#### 5.1.1. make Rgrains instance
First, it must be create Rgrains instance, because Rgrains is encapsulated. Creating an instance of MATLAB is simple as follows

```
%make instance
rgrains = rcalculator();
```

#### 5.1.2. load target image
Next, load the target image to be analysed. Loading images into Rgrains is simple, just use "loadImage" method to specify the path to the image. The supported image formats are not restricted by Rgrains itself, but depend on MATLAB function of "[imread](https://jp.mathworks.com/help/matlab/ref/imread.html)". See the link for supported formats.　If necessary, use "uigetfile" to obtain the image path. The loaded image is stored in "im_in" property.

```
% get image path
[im_name, im_dir] = uigetfile();

%load image
rgrains.loadImage(fullfile(im_dir, im_name));

%show loaded image
figure
imshow(rgrains.im_in)
title('Input image')
```
<img src=https://github.com/keitaroyamada/Rgrains/assets/146403785/80caef1e-301e-48b6-88e6-65e92a8c2347 width="500" >

#### 5.1.3. binarise
Rgains requires binarisation to measure particle shape. Binarisation depends on "[imbinarize](https://jp.mathworks.com/help/images/ref/imbinarize.html)". Binarisation is performed adaptively by imbinarize by default settings, but depending on the contrast of the image, it may not reproduce the particle edges. You should always check the binarised image for the best settings for each image. Binarisation is able to be controlled using "opts_binarise". The binarised image is stored in "im_bw" property.

```
% set binarisation options
rgrains.opts_binarise = struct('upconvert', true,...
                               'particle_color', 'Dark',...
                               'method', 'Otsu',...%['Adaptive', 'Otsu']
                               'adaptive_sensitivity', 0.35,...
                               'noise_thresholds', [490 Inf],...
                               'ignore_particles_on_borders', true);

% apply binarisation
rgrains.binariseImage();

% shwo binarise results
figure
subplot(1,2,1)
    imshow(rgrains.im_in)
    title('Input image')
subplot(1,2,2)
    imshow(rgrains.im_bw)
    title('Binarised image')
```
<img src=https://github.com/keitaroyamada/Rgrains/assets/146403785/a384c96c-6686-41e0-b894-1d6ad4490133 width="500" >

The supported options are as follows.
- *'upconvert'* ["true", "false" (default: "true")] (heavy option)  
To reduce the effects of image jaggies, Rgrains stretch(x2) and interpolate the image by using "[imresize](https://jp.mathworks.com/help/matlab/ref/imresize.html)" This process is not always necessary.
- *'particle_color'* ["Dark", "Bright" (default: "Dark")]  
Specifies the relative brightness of particles in the image to distinguish between background and particles.
- *'method'* ['Adaptive', 'Otsu' (default: "Adaptive")]  
Specifies the binarisation method. See link for more information.
[imbinarize](https://jp.mathworks.com/help/images/ref/imbinarize.html)
- *'adaptive_sensitivity'*, [0-1 (default: 0.35)]  
Specifies the binarisation threshold. See link for more information.
[imbinarize](https://jp.mathworks.com/help/images/ref/imbinarize.html)
- *'noise_thresholds'*[0-Inf (default: [490 Inf])] ($pix^2$)  
Specify the size of particles to be detected by using lower and upper area($pix^2$) limits.
- *'ignore_particles_on_borders'* ["true", "false" (default: "true")]  
Specifies whether to exclude particles that are located at the boundaries of the image from which the overall shape cannot be extracted.

#### 5.1.4. calculate roundness and other properties
Roundness is calculated from the binarised image. See Methods of measuremnt and calculation for calculation detail methods and reference. Particularly,trace_precision, corner_sensitivity and circle_precisio are critical parameters for culculating roundness of the paticles. Therefore, these parameters must be carefully determined using support tools ([RoundnessForAi](https://github.com/keitaroyamada/RoundnessForAI)). 

```
%calculate roundness 
rgrains.opts_roundness = struct('calc_roundness',true,...
                                'trace_precision', 0.0600,...
                                'corner_sensitivity', 0.0170,...
                                'circle_precision', 0.9960,...
                                'image_scale', 340,...
                                'PCD_normarisation', true,...
                                'PCD_size', 200);

%with showing progressbar
f = uifigure();
rgrains.calcRoundness(f);
close(f)
```

The supported options are as follows.
-*'calc_roundness'*, ["true", "false" (default: "true")]
You can specify whether or not to calculate roundness. If not, Rgrains returns Circularity, MajorLength(cm), MinorLength(cm), Aspect ratio, and Area(cm2). In general, this is significantly faster than calculating Roundness.
- *'trace_precision'* [0-1 (default: 0.0600)]  
Parameters required to make a discrete edge composed of pixels a smooth function. See link for more information.
[smooth](https://jp.mathworks.com/help/curvefit/smooth.html#mw_7695cbca-640d-4029-a239-81c9dd8192d0)
- *'corner_sensitivity'* [0-1 (default: 0.0170)]  
Sensitivity to detect convex corners from smooth contours.
- *'circle_precision'* [0-1 (default: 0.9960)]  
Fitting accuracy of the small circle that fits the detected convex corner.
- *'image_scale'* [0-Inf (default: 340)] ($pix/cm$)  
Rgrains returns results with dimensions such as area($cm^2$) and major axis($cm$) as well as dimensionless such as Roundness and aspect ratio. To give these results an actual length, it is necessary to give how many pixels 1 cm is.
- *'PCD_normarisation'* ["true", "false" (default: "true")]  
Too large a difference in particle size can affect calculation performance and results. To avoid this effect, normalise the particle image size using the particle's circumscribed circle diameter. This can be expected to improve fitting of small particles and speed up the process for large particles.
- *'PCD_size'* [0-Inf (default: 200)] ($pix$)  
The circumscribed circle diameter to be normalised. It is recommended to use a value of at least 200pix for the diameter of the circumscribed circle.

<img src=https://github.com/keitaroyamada/Rgrains/assets/146403785/6f678d63-717f-4b4e-979b-9ef5b780fac0 width="800" >  

The variation in the α values and its results of edge tracing. α = 0.3: underfitted. α = 0.06: well fitted. α = 0.01: overfitted. Reducing the value of α allows for a more accurate reproduction of the contour. However, overly precise contours can also reflect particle textures, which adversely affects the fitting of small circles. It is important to select an appropriate parameter that reflects the particle shapes at the desired scale.

<img src=https://github.com/keitaroyamada/Rgrains/assets/146403785/12fffbb8-d364-4ff7-90c2-c0c445b28554 width="800" >  

Corner sensitivity and its results of detecting small circles. Reducing the value of Corner sensitivity allows for the detection of corners with lower curvature. It is necessary to choose the optimal value of corner sensitivity according to the scale you want to observe.

<img src=https://github.com/keitaroyamada/Rgrains/assets/146403785/d3814754-1747-4870-a14e-a0a1b57b3a59 width="800" >  

Increasing the value of Circle precision allows for more accurate drawing of small circles on contours. However, overly precise fitting of circles often leads to underestimation in detecting optimal small circles. On the other hand, too small a value of Circle precision leads to inaccurate fitting of small circles. It is important to choose an appropriate value for Circle precision.


#### 5.1.5. show the calculation results
The calculated results are stored in "rprops" property but no direct access is required to view and export the results. To get the general results, please use "makeResultImage", "makeResultTable"  and "makeSummaryImage" methods. 

__*"makeResultImage"*__
Draws an extracted edges or fitted circle on the image.

```
%show results
rgrains.opts_plot = struct('base_image','original',... %['original', 'bw']
                           'colour_smoothed_particle_boundaries','magenta',...
                           'thickness_smoothed_particle_boundaries',1.5,...
                           'colour_max_inscribed_circle','red',...
                           'thickness_max_inscribed_circle',1.5,...
                           'colour_corner_circles','cyan',...
                           'thickness_corner_circles',0.5,...
                           'colour_info_text','yellow',...
                           'font_size_info_text',15,...
                           'font','Arial',...
                           'plot_info','Particlenumber');

figure
rgrains.makeResultImage(gca);
```
<img src=https://github.com/keitaroyamada/Rgrains/assets/146403785/27a5e40b-d28c-4e17-9588-8d8fd3384a9e width="500" >

The supported options are as follows.
- *'base_image'* ["original", "bw", (default: "original")]  
Base image to be drawn.
- *'colour_smoothed_particle_boundaries'* [(default: 'magenta')]  
Colour of smoothed particle boundaries. The supported options are as follows.
[plot_colours](https://jp.mathworks.com/help/matlab/creating_plots/specify-plot-colors.html)
- *'thickness_smoothed_particle_boundaries'* [(default: 1.5)]
Line thickness of particle boundaries.
- *'colour_max_inscribed_circle'* [(default: 'red')]  
Colour of the maximum inscribed circle.
- *'thickness_max_inscribed_circle'* [(default: 1.5)]
Line thickness of maximum inscribed circle.
- *'colour_corner_circles'* [(default: 'cyan')]  
Colour of corner small circles.
- *'thickness_corner_circles'* [(default: 0.5)]
Line thickness of corner circles.
- *'plot_info'* ['Particlenumber', 'Roundness' (default: 'Particlenumber')]  
Information to be drawn on the image.
- *'colour_info_text'* [(default: 'yellow')]  
Colour of information text.
- *'font'* [(default: 'Arial')]
Font of information text. The supported options depend on the user system. You can check the options as follows.
[Fonts](https://jp.mathworks.com/help/matlab/ref/listfonts.html)
- *'font_size_info_text'* [(default: 15)]
Font size of information text.

  

__*"makeResultTable"*__  
Make table of results.

```
%make results table
results_table = rgrains.makeResultTable();
```
<img src=https://github.com/keitaroyamada/Rgrains/assets/146403785/e984a8e0-7d27-4ad6-90fb-c2ed7b4099b7 width="500" >  


__*"makeSummaryImage"*__  
Draws an statistics information of results, such as histograms.
```
%make summary
SS = get(0, 'ScreenSize');

figure('visible','on','Position',[SS(1) SS(2) SS(3) SS(4)]);
rgrains.makeSummaryImage(gca)
```
<img src=https://github.com/keitaroyamada/Rgrains/assets/146403785/73af26d3-eb1f-4ec8-916c-16c189ccd9ab width="500" >

#### 5.1.6. export the results
Writes the calculation results as files. The supported options are as follows.
- *'save_bw_image'* ["true", "false", (default: "true")]  
Save binarised image in jpeg.
- 'save_fitted_image_with_No'* ["true", "false", (default: "true")]  
Save fitted image with particle number in jpeg.
- *'save_fitted_image_with_Roundness'* ["true", "false", (default: "true")]  
Save fitted image with roundness value in jpeg.
- *'save_fitted_image_vector'* ["true", "false", (default: "true")]  
Save fitted image in editable format of svg.
- *'save_summary_image'* ["true", "false", (default: "true")]  
Save statistical summary image in png.
- *'save_csv'* ["true", "false", (default: "true")]  
Save results table in csv.
- *'save_settings'* ["true", "false", (default: "true")]  
Save calculation settings in csv.

```
% set export settings
rgrains.opts_export = struct('save_bw_image',true,...
                         'save_fitted_image_with_No',true,...
                         'save_fitted_image_with_Roundness',true,...
                         'save_fitted_image_vector',true,...
                         'save_summary_image',true,...
                         'save_csv',true,...
                         'save_settings',true);

%export results
[save_dir] =uigetdir();
rgrains.export(save_dir)
```

### 5.2. GUI版(windows exe及びMatlab app版)
インストールについては、インストールの項目をご確認ください。

#### 5.2.0. 設定の保存・読み込み
- **[File > Save settings]**  
解析パラメータや描画の色などすべての設定を保存することができます。設定ファイルは拡張子「*.rgrains」で保存されます。中身はMatlabのMATファイルになます。バッチ処理の際には、バッチ処理後に自動的に保存されます。

- **[file > Load settings]**  
保存した設定ファイルを読み込みすることができます。

#### 5.2.1. 画像の読み込み
それではメインとなる画像の解析を始めましょう。複数の画像をバッチ処理する場合も、初めに一枚処理して、最適な解析パラメータを決定することが重要です。　　
まず初めに解析する画像を１枚読み込みます。読み込みはアプリの左上にある **[Load image]** から行います。読み込める画像は指定した拡張子(e.g. *.jpg)に限られます。これはバッチ処理でも同様です。対象とする画像の拡張子を変更したいときは、 **[settings > Acquisition > image type]** から変更が可能です。

<img src=https://github.com/keitaroyamada/Rgrains/assets/146403785/4169f309-8550-4d94-a28c-07d06f300759 width="500" >

#### 5.2.2. 画像の二値化
Rgrainsでは、粒子の解析を二値化した画像で行います。粒子の正確な輪郭を抽出するために最も重要なプロセスです。粒子の端までしっかりと検出できていること、不要な物体(e.g.ゴミなど)を検出していないことを確認する必要がります。二値化は **[Binarise]** から行います。二値化はMatlab関数の[imbinarize](https://jp.mathworks.com/help/images/ref/imbinarize.html)に依存します。詳細こちらをご確認ください。二値化は、デフォルトでは"Adaptive"になっています。"Adaptive"は局所領域の明るさ分布に基づいて二値化を行うため、明るさにムラがあるときに有用です。しかし、例えば画像の1/3を占めるような大きな粒子を処理するときはうまく二値化できないなど、場合によっては輪郭をうまく再現できないなどの課題があります。以下の設定を使って、粒子の輪郭を十分い再現できる最適なパラメータを決定・使用してください。

<img src=https://github.com/keitaroyamada/Rgrains/assets/146403785/c614b76d-1de2-45bc-aba7-7be88339816c width="500" >

二値化のオプションは下記のとおりです。.
- *'Particle_color'* ["Dark", "Bright" (default: "Dark")]  
対象とする粒子の相対的な明るさを指定します。例えば、背景が白で粒子が黒色の場合は"Dark"を選択してください。
- *'Method'* ['Adaptive', 'Otsu', 'None' (default: "Adaptive")]  
二値化する方法を指定します。'Adaptive'は局所領域に基づく二値化, 'Otsu'は絶対値に基づく二値化, 'None'は何も処理を行いません。詳細については[imbinarize](https://jp.mathworks.com/help/images/ref/imbinarize.html)を参照してください。
- *'Sensitivity'*, [0-1 (default: 0.35)]  
二値化の際の閾値を指定します。'Adaptive'の場合はこの値を感度, 'Otsu'の場合は閾値として処理を行います。詳細については[imbinarize](https://jp.mathworks.com/help/images/ref/imbinarize.html)を参照してください。
- *'noise_thresholds'*[0-Inf (default: [490 Inf])] ($pix^2$)  
粒子の面積($pix^2$)に基づいて、採用する下限と上限を指定できます。例えば、490-Infと指定した場合、 $490 pix^2$ 以下の粒子を無視して二値化します。細かなゴミなどの除去が可能です。
- *'Image scale'* [0-Inf (default: 340)] ($pix/cm$)  
Rgrainsは、直径や面積などの解析結果をSI unitで返します。そのため、使用する写真の1 cmが何pixであるかを正確に指定する必要があります。物差しを撮影し、Photoshopで計測するなどして、スケールを入力してください。
- *'Settings > Binarisation > Upconvert'* ["true", "false" (default: "false")] (heavy option) 
画像はピクセルで構成されており、解像度が十分でない場合、ジャギーの影響が出やすくなります。このオプションでは画像を内挿し2倍に拡大して処理を行うことで、影響の低減を狙います。この処理は必ずしも必要なものではありません。また、このオプションを使用する場合、"Image scale"は内部で自動的に調整されるため、変更する必要はありません。画像の拡大方法については "[imresize](https://jp.mathworks.com/help/matlab/ref/imresize.html)" をご確認ください。
- *'Settings > Binarisation > ignore particles on borders'* ["true", "false" (default: "true")]  
画像の端にかかって全体を撮影できていない粒子を無視するかを指定します。粒子の全体を撮影できていない場合、正確な解析ができないため、基本的にはこのオプションあh"true"がお勧めです。

#### 5.2.3. 円磨度の計算

Roundness is calculated from the binarised image. Press the Analysis button to start calculate roundness and other parameters. See Methods of measuremnt and calculation for calculation detail methods and reference. Particularly,trace_precision, corner_sensitivity and circle_precisio are critical parameters for culculating roundness of the paticles. Therefore, these parameters must be carefully determined using support tools ([RoundnessForAi](https://github.com/keitaroyamada/RoundnessForAI)). 

<img src=https://github.com/keitaroyamada/Rgrains/assets/146403785/bb4eea74-d786-4555-92cf-cae5abe05e92 width="500" >

The supported options are as follows.
- *'Trace precision'* [0-1 (default: 0.0600)]  
Parameters required to make a discrete edge composed of pixels a smooth function. See link for more information.
[smooth](https://jp.mathworks.com/help/curvefit/smooth.html#mw_7695cbca-640d-4029-a239-81c9dd8192d0)
- *'Corner sensitivity'* [0-1 (default: 0.0170)]  
Sensitivity to detect convex corners from smooth contours.
- *'Circle precision'* [0-1 (default: 0.9960)]  
Fitting accuracy of the small circle that fits the detected convex corner.
- *'Settings > Analysis > Apply PCD normarisation'* ["true", "false" (default: "true")]  
Too large a difference in particle size can affect calculation performance and results. To avoid this effect, normalise the particle image size using the particle's circumscribed circle diameter. This can be expected to improve fitting of small particles and speed up the process for large particles.
- *'PCD threshold'* [0-Inf (default: 200)] ($pix$)  
The circumscribed circle diameter to be normalised. It is recommended to use a value of at least 200pix for the diameter of the circumscribed circle.

#### 5.2.4. Plot results
Plot options such as line colours are in 'Settings > Plot'. By pressing the Replot button, you can replot the resulting figure according to your settings.

The supported options are as follows:
- *'Settings > Plot > Base image'* ["original", "bw" (default: "original")]  
The results are plotted on this base image, where bw refers to the binarised image. 
- *'Settings > Plot > Particle boundaries colour'* [(default: "magenta")]  
Plotted line colour of particle boundaries.
- *'Settings > Plot > Maximum inscribed circle colour'* [(default: "red")]  
Plotted line colour of maximum inscribed circle.
- *'Settings > Plot > Corner small circles colour'* [(default: "cyan")]  
Plotted line colour of corner small circles.
- *'Settings > Plot > Text colour'* [(default: "yellow")]  
Plotted text colour.
- *'Settings > Plot > Plot font'* [(default: "Arial")]  
This option specifies the font for plotted text, with available options depending on the user's system.

#### 5.2.5. Export results
To writes the calculation results as files, please press the "Export" button. 

<img src=https://github.com/keitaroyamada/Rgrains/assets/146403785/1b86cd8b-ebb0-4097-a318-6111d179a578 width="500" >

The supported options are as follows.
- *'Settings > Export > Save BW image'* ["true", "false", (default: "true")]  
Save binarised image in jpeg.
- :'Settings > Export > Save fitted image with Number'* ["true", "false", (default: "true")]  
Save fitted image with particle number in jpeg.
- *'Settings > Export > Save fitted image with Roundness'* ["true", "false", (default: "true")]  
Save fitted image with roundness value in jpeg.
- *'Settings > Export > Save fitted image as vector'* ["true", "false", (default: "false")]  
Save fitted image in editable format of eps.
- *'Settings > Export > Save summary image'* ["true", "false", (default: "true")]  
Save statistical summary image in png.
- *'Settings > Export > Save csv'* ["true", "false", (default: "true")]  
Save results table in csv.
- *'Settings > Export > Save settings'* ["true", "false", (default: "false")]  
Save calculation settings in csv.

#### 5.2.6. Batch process
Click the '[Batch > Run from folder]' button to initiate the batch process. During this process, you need to specify the 'Source Folder' that contains the images and the 'Save Folder' for saving the results. The Rgrains software will then process all images with a specified extension in the source folder, following the predefined settings.

<img src=https://github.com/keitaroyamada/Rgrains/assets/146403785/578d2860-bc88-4f39-96aa-e22c81a2e52c width="500" >

---
## 6. Citation 
An example of how to cite is shown below.
- Rgrains (total method from original image)
  - Yamada, K. (2023). Rgrains[Computer software]. https://github.com/keitaroyamada/Rgrains.
  - We used the Rgrains (Version 5.0.0) to calculate the roundness.

- Roundness calculation method from binarised images
  - Zheng, J., & Hryciw, R. D. (2015). Traditional soil particle sphericity, roundness and surface roughness by computational geometry. Géotechnique, 65(6), 494-506. (https://www.icevirtuallibrary.com/doi/abs/10.1680/geot.14.P.192).

---
## 7. References
- [Wadell (1932) Volume, Shape, and Roundness of Rock Particles](https://www.journals.uchicago.edu/doi/10.1086/623964)
- [Krumbein (1941) Measurement and geological significance of shape and roundness of sedimentary particles](https://pubs.geoscienceworld.org/sepm/jsedres/article-abstract/11/2/64/94958/Measurement-and-geological-significance-of-shape)
- [Zheng & Hryciw (2015) Traditional soil particle sphericity, roundness and surface roughness by computational geometry](https://www.icevirtuallibrary.com/doi/abs/10.1680/geot.14.P.192)
  - [source code](https://jp.mathworks.com/matlabcentral/fileexchange/60651-particle-roundness-and-sphericity-computation)
- [Ishimura & Yamada (2019) Palaeo-tsunami inundation distances deduced from roundness of gravel particles in tsunami deposits](https://www.nature.com/articles/s41598-019-46584-z)
- [Fukuda & Naruse (2020) Shape difference of mud clasts depending on depositional facies: application of newly modified elliptic Fourier analysis to hybrid event beds](https://doi.org/10.2110/jsr.2020.67)
---

