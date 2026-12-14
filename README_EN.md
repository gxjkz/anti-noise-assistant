# Anti Noise Assistant (反噪助手)

[中文](README.md)

**Anti Noise Assistant** is a noise monitoring and threshold-triggered audio evidence documentation tool (**Android App + Web App**) built for upstairs impact noise, neighbor noise, and low-frequency noise scenarios. It helps residents track reference decibel changes, capture short recordings with a 3-second pre-roll buffer, inspect 20–20000 Hz spectrum activity, and organize factual timelines for landlords, HOAs, property managers, or local mediation.

---

## Links

- **Official Website & Web Monitor**: https://anti-noise.bdyhkj.com/
- **Android App Download (v1.3.0)**: https://m.malink.cn/s/2QNFna
  - Direct APK mirror: [`app-release.apk (v1.3.0)`](https://gitee.com/hellokitty/app-update/releases/download/V1.3.0/app-release.apk)
- **iOS Version**: In development (waitlist sign-up is available on the website)
- **Changelog**: [CHANGELOG.md](CHANGELOG.md)
- **FAQ (Chinese)**: [docs/FAQ.md](docs/FAQ.md)
- **Privacy Policy**: https://anti-noise.bdyhkj.com/privacy-policy/

---

## Key Features

- **Real-time Reference Decibel Monitoring**: Watch room noise levels and peak changes in the browser or Android app to compare quiet baselines with noisy periods.
- **Threshold-Triggered Recording with 3s Pre-Roll**: Automatically starts recording when sound crosses your chosen threshold, prepending 3 seconds of buffered audio before the trigger (up to 60 seconds per clip on Android) so sudden impacts are not clipped.
- **History & Full-Clip Waveform View**: Stores incident timestamps locally and renders the complete recording waveform alongside the threshold reference line.
- **Customizable 20–20000 Hz Spectrum Range Trigger**: Select a specific band (such as 20–100 Hz for bass hums, pumps, or HVAC vibration) and trigger only when that band exceeds its threshold, avoiding false triggers from speech or higher-frequency sounds.
- **On-Device AI Sound Recognition & Smart Filtering**: Recognizes common ambient sound categories locally on Android and labels the level curve, with optional smart filtering to reduce false triggers from talking, coughing, or sneezing.
- **Tagging & Standard-Based Filtering**: Review auto-detected sound labels, add custom quick tags, and filter recordings by noise level thresholds for cleaner evidence export.
- **Acoustic Placement Testing**: Single-ended reception measurement and placement comparison workflow on Android to help find a better device position and detectable frequency band.
- **Browser Web App**: Open directly without installation for quick reference decibel checks, ambient sound analysis, and noise log organization.

---

## Comparison

| Aspect | Manual Phone Recording | Typical Basic dB Meter App | Anti Noise Assistant (Web + Android) |
| :--- | :--- | :--- | :--- |
| Sudden first impact | Often missed while opening the app | Usually no audio clip saved | Threshold-triggered with **3s pre-roll buffer** |
| Overnight monitoring | Multi-hour files, hard to review | Numbers/screenshots only | Saves exceeded clips with timestamps & waveforms |
| Low-frequency hums | Hard to isolate in total audio | Often masked in overall dB | **20–20000 Hz** selectable band trigger (e.g. 20–100 Hz) |
| False-trigger control | Records everything | None | On-device AI sound recognition & smart filtering |
| Access | Built-in voice memo | App install required | Instant **Web monitor** + full-featured **Android App** |

---

## Practical Guides

### English
- [Noise Log Template for Neighbor and Apartment Noise](https://anti-noise.bdyhkj.com/noise-log-template/)
- [How to Document Neighbor Noise Evidence](https://anti-noise.bdyhkj.com/neighbor-noise-evidence/)
- [How to Document Low-Frequency Noise and Bass Vibration](https://anti-noise.bdyhkj.com/low-frequency-noise/)
- [Apartment Noise Complaint Guide](https://anti-noise.bdyhkj.com/apartment-noise-complaint/)
- [Free Browser Decibel Monitor for Noise Logs](https://anti-noise.bdyhkj.com/decibel-monitor/)

### 中文专题
- [楼上噪音怎么录音取证？3 步留下有效证据](https://anti-noise.bdyhkj.com/zh/upstairs-noise-evidence/)
- [手机分贝仪怎么用？噪音检测读数参考与注意事项](https://anti-noise.bdyhkj.com/zh/decibel-meter/)
- [低频噪音怎么检测？频谱判断与记录方法](https://anti-noise.bdyhkj.com/zh/low-frequency-noise/)
- [噪音扰民怎么投诉？投诉材料与噪音记录表模板](https://anti-noise.bdyhkj.com/zh/noise-complaint/)

---

## Quick FAQ

**1. Why doesn't threshold recording miss the first bang or footstep?**  
The Android app keeps a 3-second circular pre-roll buffer in memory while monitoring. When the threshold is crossed, those 3 seconds are automatically prepended to the saved WAV file.

**2. Are phone or browser dB readings certified measurements?**  
No. Mobile and browser microphones are uncalibrated and provide practical reference values for comparing quiet vs. noisy periods in the same room and spot. Use a certified sound level meter or authorized inspection agency when formal legal measurements are required.

**3. What is the difference between the Web App and the Android App?**  
The Web App runs in your browser with zero installation for quick reference checks and ambient sound analysis. The Android App adds background foreground-service monitoring, 3-second pre-roll threshold recording, full waveform history, 20–20000 Hz band triggering, on-device AI sound recognition, and acoustic placement testing.

---

## Disclaimer

- Microphone readings in both the Web App and Android App are reference decibel values, not certified sound level meter measurements.
- All documentation templates and guides in this repository and on the website are practical information only and do not constitute legal advice. Always follow local laws and building rules regarding audio recording.
