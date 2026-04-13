# Web Translator

ブラウザ上でオフラインで翻訳を行うWebアプリケーションです。

## デモ

[デモページはこちら](https://kishida.github.io/local-translator/offline-translator.html)

![Screenshot](assets/screenshot.png)

## 使用しているモデル

本アプリケーションでは以下のモデルを利用しています。各モデルのライセンスをご確認ください。

- [LFM2-350M-ENJP-MT](https://huggingface.co/LiquidAI/LFM2-350M-ENJP-MT)
- [Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B)
- [Qwen3-1.7B](https://huggingface.co/Qwen/Qwen3-1.7B)

## 技術的な詳細

### LFM2-350M-ENJP-MT
- Transformers.jsとONNXを使用
- FirefoxではCPU動作になります

### Qwen3シリーズ
- WebLLMとWebGPUを使用します
