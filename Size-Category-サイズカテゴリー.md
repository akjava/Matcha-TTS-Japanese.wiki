## Size Category(EN)
My categorize to define difficulty of training
- Tiny - very difficult (only adaption training work)
- small - hard (need some phonome-audio from other dataset or tts)
- medium - easy
- large - hard (take time)
- Huge - difficult(too take time)

## サイズカテゴリーとは(おおまかに私が分類するために決めました)
なぜ、サイズカテゴリーが必要か。

- ファイルサイズによってトレーニング方法が変わる(tinyは特殊な方法じゃないと無理)・Smallもモーラが足りない
- ファイルサイズによって時間が変わる。(Hugeとか大変)


## クラス分け(datasetの分類)
### TODO トレーニング方法
### トレーニング時間
A4000とかの高速な訓練環境を前提
- Tiny - 5ファイル以下 - 準備含めて1時間もあれば（ただしAdaptionのみ可能)
- Small - 5から50 ファイル - 数時間ほどで出来る。(fine-tuneならギリギリ単独でも出来る)
- Medium - 50から500ファイル - 6時間もあれば十分 (質は低いけどscratchからも出来る。 - イントネーションを完全再現可能)
- Large - 500から5000ファイル - １日で出来るかも 
- Huge - 5000ファイル以上 - 訓練完了まで数日 (CLトレーニングとかしないとイントネーションでこけるかも)