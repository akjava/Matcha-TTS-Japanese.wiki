# Matcha-TTS-Japanese
My English isn't good enough to have a proper discussion.That why I made this repository.
anyway thanks for sharing [Matcha-TTS](https://github.com/shivammehta25/Matcha-TTS) with MIT License.

## 公式との違い
- デフォルトのクリーナーが**basic_cleaner2** なので、infer/training 共に自分でテキストをphonemizeする必要あり
- デフォルトでは、画像もnumpyも出力されません。
- infer時には mel_meanとmel_stdを指定可能(multi speakerでmel値がかけ離れている時に)

