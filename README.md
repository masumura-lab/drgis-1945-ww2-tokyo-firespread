# 東京大空襲延焼範囲（東京市）

[災害復興GISデータアーカイブ](https://masumura-lab.jp/dr_gis/) のデータセットです。

- 最新版のダウンロード：[Releases](../../releases/latest)。常に `https://github.com/masumura-lab/drgis-1945-ww2-tokyo-firespread/releases/latest/download/<ファイル名>` で最新版を取得できます
- 解説ページ：https://masumura-lab.jp/dr_gis/datasets/drgis-1945-ww2-tokyo-firespread/
- 更新履歴：[CHANGELOG.md](CHANGELOG.md)

<!-- drgis:metadata:start -->
<!-- この範囲は metadata.yml から自動生成されます。直接編集せず、metadata.yml を直して `drgis.py meta` を実行してください。 -->

## データの概要

第二次世界大戦中の東京への空襲による焼失区域と、建物疎開などによる疎開区域を、「戰災燒失區域表示帝都近傍圖」から作成したデータです。

焼失区域と疎開区域を別々のレイヤーとして収録しています。

原図をジオリファレンスしたGeoTIFFは、国際日本文化研究センターの特別利用許可にもとづく再配布のため利用条件が異なり、このデータセット（CC BY 4.0）には含めていません。災害復興GISデータアーカイブのサイトから、別の利用条件で配布しています。

| 項目 | 内容 |
|---|---|
| 対象災害 | 第二次世界大戦（戦災） |
| 対象地域 | 東京市 |
| 対象時期 | 1944-1945 |
| 座標系（正本・GeoPackage） | EPSG:6668（GeoJSON は EPSG:4326） |
| 版 | 1.0.0 |
| 作成者 | 佐々木里菜（東京都立大学）、益邑明伸（東京都立大学） |
| ライセンス | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) |
| DOI | [10.5281/zenodo.25132415](https://doi.org/10.5281/zenodo.25132415) |

### ファイル

| ファイル | 内容 | ジオメトリ |
|---|---|---|
| `drgis-1945-ww2-tokyo-firespread.gpkg` のレイヤー `firespread` / `drgis-1945-ww2-tokyo-firespread_firespread.geojson` | 焼失区域 | Polygon |
| `drgis-1945-ww2-tokyo-firespread.gpkg` のレイヤー `evacuation` / `drgis-1945-ww2-tokyo-firespread_evacuation.geojson` | 疎開区域 | Polygon |

### 別に提供するファイル

次のファイルはサイズや利用条件の理由でリリースや Zenodo には含めず、別に提供しています。利用条件はファイルごとに示します。

- [WW2_FireSpreadAndEvacuationArea_Tokyo_20230505.tif](https://masumura-lab.jp/dr_gis/files/drgis-1945-ww2-tokyo-firespread/WW2_FireSpreadAndEvacuationArea_Tokyo_20230505.tif)（703 MB）：「戰災燒失區域表示帝都近傍圖」をジオリファレンスした画像（GeoTIFF）
  - 利用条件：この画像は国際日本文化研究センターから特別利用の許可を得て再配布するものです。CC BY 4.0 の対象外です。利用にあたっては国際日本文化研究センターのウェブサイトの利用案内を確認してください。

## 元のデータ（出典資料）

- 「戰災燒失區域表示帝都近傍圖」（画像提供：国際日本文化研究センター） https://lapis.nichibun.ac.jp/chizu/map_detail.php?id=001815885

## データ作成方法

国際日本文化研究センターからTIFF形式で提供された画像を、益邑明伸・佐々木里菜がジオリファレンスしてGeoTIFF形式に変換した（2023年5月）。

このラスタデータをもとに、佐々木里菜が焼失区域と疎開区域をトレースし、GeoJSON形式で作成した（2023年5月）。

2026年の移行時に座標系をJGD2011（EPSG:6668）にそろえ（疎開区域は元はWebメルカトル）、GISソフトが付けた列（OBJECTID・Shape_Length・Shape_Area）を除いて区分（category）の列を加えた。

### 精度・利用上の注意

原図のジオリファレンスとトレースによる位置誤差を含む。

自己交差などの不正なジオメトリ（焼失区域3件・疎開区域1件）は移行時に修正した。

## 属性の定義

| 列名 | 型 | 説明 |
|---|---|---|
| `category` | 文字列 | 原図の区分（"焼失区域" / "疎開区域"） |

## 引用

出典として「災害復興GISデータアーカイブ」と記載してください。論文等では CITATION.cff（GitHub の「Cite this repository」）または DOI を使ってください。

<!-- drgis:metadata:end -->
