## matcha-tts Japanese 推論の使い方詳細
いくつかargが追加されていますが、オリジナルmatcha-ttsとほぼ同じです。
### model
学習済みの準備されたモデルを使用して、TTSするさいに使います。モデル名のcheckpointは自動でダウンロードされます。(ljspeechとvctk(109スピーカ)があります。
### checkpoint_path
訓練したcheckpointを使うには、こちらを指定します。
### vocoder
使用するボコーダー・
英語だとhifigan_T2_v1、それ以外は、hifigan_univ_v1。ただし、英語でもhifigan_univ_v1の方が自然に聞こえることもあります
### text
発話させるテキストを入力します。Matcha-TTS-Japaneseではデフォルが**basic_cleaner2**なので、(そのうちcleanerを指定出来るようにします)

**音はしない**を発話させたい場合となります。
```
--text otowashinai.
```

## Helpメッセージ全文
usage: matcha-tts [-h] [--model {matcha_ljspeech,matcha_vctk}] [--checkpoint_path CHECKPOINT_PATH]
                  [--vocoder {hifigan_T2_v1,hifigan_univ_v1}] [--text TEXT] [--file FILE] [--spk SPK]
                  [--temperature TEMPERATURE] [--speaking_rate SPEAKING_RATE] [--steps STEPS] [--cpu]
                  [--denoiser_strength DENOISER_STRENGTH] [--output_folder OUTPUT_FOLDER] [--batched]
                  [--batch_size BATCH_SIZE] [--mel_mean MEL_MEAN] [--mel_std MEL_STD] [--save_extra]

🍵 Matcha-TTS: A fast TTS architecture with conditional flow matching

options:
  -h, --help            show this help message and exit
  --model {matcha_ljspeech,matcha_vctk}
                        Model to use
  --checkpoint_path CHECKPOINT_PATH
                        Path to the custom model checkpoint
  --vocoder {hifigan_T2_v1,hifigan_univ_v1}
                        Vocoder to use (default: will use the one suggested with the pretrained model))
  --text TEXT           Text to synthesize
  --file FILE           Text file to synthesize
  --spk SPK             Speaker ID
  --temperature TEMPERATURE
                        Variance of the x0 noise (default: 0.667)
  --speaking_rate SPEAKING_RATE
                        change the speaking rate, a higher value means slower speaking rate (default: 1.0)
  --steps STEPS         Number of ODE steps (default: 10)
  --cpu                 Use CPU for inference (default: use GPU if available)
  --denoiser_strength DENOISER_STRENGTH
                        Strength of the vocoder bias denoiser (default: 0.00025)
  --output_folder OUTPUT_FOLDER
                        Output folder to save results (default: current dir)
  --batched             Batched inference (default: False)
  --batch_size BATCH_SIZE
                        Batch size only useful when --batched (default: 32)
  --mel_mean MEL_MEAN   specific mel mean
  --mel_std MEL_STD     specific mel std
  --save_extra          save image and numpy