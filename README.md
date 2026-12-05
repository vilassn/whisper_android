<p align="center">
  <img src="https://wavebasics.com/images/whisper-speech-icon-large.svg" alt="Whisper Android" width="96" height="96">
</p>

<h1 align="center">Whisper Android</h1>

<p align="center">
  <strong>Offline speech-to-text on Android with OpenAI Whisper + TensorFlow Lite</strong><br>
  Privacy-first · On-device · Java &amp; Native samples
</p>

<p align="center">
  <a href="https://wavebasics.com/products/whisper-android"><img src="https://img.shields.io/badge/Website-wavebasics.com-0f766e?style=for-the-badge" alt="Website"></a>
  <a href="https://github.com/vilassn/whisper_android"><img src="https://img.shields.io/github/stars/vilassn/whisper_android?style=for-the-badge" alt="GitHub stars"></a>
  <a href="https://play.google.com/store/apps/details?id=com.wavebasics.whispernote"><img src="https://img.shields.io/badge/WhisperNote-Google%20Play-3DDC84?style=for-the-badge&logo=googleplay&logoColor=white" alt="WhisperNote on Google Play"></a>
</p>

---

## Why this repo

Run **Whisper-class ASR on the phone** without sending audio to a server for transcription. This project ships:

| Path | What you get |
|------|----------------|
| **`whisper_java`** | TFLite **Java** sample — easiest way to integrate |
| **`whisper_native`** | TFLite **Native** sample — higher performance |
| **`models_and_scripts`** | Python conversion + generated TFLite models |
| **Recorder + Whisper APIs** | Record or feed WAV → get transcript callbacks |

> Audio format for files: **16 kHz, mono, 16-bit WAV**.

## Product app on Play

**[WhisperNote](https://play.google.com/store/apps/details?id=com.wavebasics.whispernote)** is the full notes experience (import, edit, translate, summarize, Drive backup, voice keyboard).  
This repository remains the **open-source TFLite reference**.

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.wavebasics.whispernote">
    <img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get WhisperNote on Google Play" height="64">
  </a>
</p>

## Quick start

### Java app
1. Open `whisper_java` in Android Studio  
2. Build & run on a device or emulator  

### Native app
1. Open `whisper_native` in Android Studio  
2. Build & run  

### Generate models
See `models_and_scripts/` — `generate_model.py` and the `generated_model` folder.

## Integrate Whisper (Java sketch)

```java
Whisper whisper = new Whisper(this);
whisper.loadModel(modelPath, vocabPath, true); // multilingual
whisper.setListener(new IWhisperListener() {
    @Override public void onUpdateReceived(String message) { }
    @Override public void onResultReceived(String result) {
        // transcript text
    }
});
whisper.setFilePath(waveFilePath); // 16k mono 16-bit WAV
whisper.setAction(Whisper.ACTION_TRANSCRIBE);
whisper.start();
```

Recorder follows the same listener pattern for live capture — see the sample apps.

## Links

- **Landing page:** [wavebasics.com/products/whisper-android](https://wavebasics.com/products/whisper-android)  
- **WhisperNote (Play):** [com.wavebasics.whispernote](https://play.google.com/store/apps/details?id=com.wavebasics.whispernote)  
- **Support:** support@wavebasics.com  

## Support the project

If this helps your app, a ⭐ on GitHub is appreciated.  
PayPal: [paypal.com/vilassn](https://www.paypal.com/vilassn)

## Acknowledgements

Built on the OpenAI Whisper family of models and TensorFlow Lite. See upstream Whisper licensing for model weights.

This project uses the following open-source implementation:

- Niranjan Yadla (2022)  
  *Whisper TFLite: OpenAI Whisper Model Port for Edge Devices*  
  https://github.com/nyadla-sys/whisper.tflite

```bibtex
@misc{nyadla-sys,
  author = {Niranjan Yadla},
  title = {{Whisper TFLite: OpenAI Whisper Model Port for Edge Devices}},
  year = 2022,
  howpublished = {GitHub Repository},
  url = {https://github.com/nyadla-sys/whisper.tflite},
  note = {Original TFLite implementation of OpenAI Whisper for on-device automatic speech recognition}
}
```
