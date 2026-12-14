# 反噪助手 (Anti Noise Assistant)

[English](README_EN.md)

**反噪助手（Anti Noise Assistant）** 是一款面向楼上噪音、邻里噪音与低频噪音场景的噪音监测与自动录音取证工具，提供 **Android App** 与 **网页版**。支持实时参考分贝值监测、超过阈值自动录音（含触发前 3 秒前置缓冲）、20–20000Hz 进阶频谱自选区间触发、本地 AI 声音识别与整段波形回放，帮助整理客观可核查的沟通与投诉材料。

---

## 快速入口

- **官网与网页版在线监测**：https://anti-noise.bdyhkj.com/
- **Android App 下载（v1.3.0）**：https://m.malink.cn/s/2QNFna
  - 直链备选：[`app-release.apk (v1.3.0)`](https://gitee.com/hellokitty/app-update/releases/download/V1.3.0/app-release.apk)
- **iOS 版本**：开发中，可在官网网页端登记 iOS 候补通知
- **更新日志**：[CHANGELOG.md](CHANGELOG.md)
- **常见问题完整版**：[docs/FAQ.md](docs/FAQ.md)
- **隐私政策**：https://anti-noise.bdyhkj.com/privacy-policy/

---

## 核心功能

- **实时参考分贝监测**：在 Android App 与浏览器端实时查看环境参考分贝值与峰值变化，支持对比安静基线与吵闹时段。
- **超过阈值自动录音取证（带 3 秒前置缓冲）**：当环境声音超过设定阈值时自动开始录音，单段最长支持 60 秒，并自动把触发前 3 秒声音拼接到录音开头，避免漏掉敲击、掉物等突发第一声响动。
- **历史记录与整段波形回放**：本地记录每次触发时间、峰值和持续情况，详情页展示整段录音波形折线图与阈值参考线，回放时直观定位声音片段。
- **20–20000Hz 进阶频谱自选区间触发**：可单独框选 20–100Hz 等低频区间并设置独立触发阈值，仅选区峰值超标才触发，避开白天人声等中高频干扰，适合空调外机、水泵、低音震动等低频噪音排查。
- **本地 AI 环境声音识别与智能防误触**：在手机本地识别常见环境声音并在分贝曲线上标注，会员可开启智能防误触以减少交谈、咳嗽、打喷嚏导致的误触发。
- **标签管理与按国家噪声标准筛选**：支持查看自动识别标签或自定义快捷标签，支持按国家噪声标准筛选超标录音，方便批量整理材料。
- **声学测试场**：提供单端接收测量与摆位对比流程，辅助找到手机更适合的摆放位置与更容易测出的频段。
- **网页版浏览器工具**：无需安装打开即用，适合临时查看参考分贝变化、进行环境声分析及整理噪音时间线。

---

## 与常见记录方式对比

| 对比项 | 普通手机录音 / 录屏 | 常见纯分贝仪 App | 反噪助手（网页版 + Android App） |
| :--- | :--- | :--- | :--- |
| 突发撞击第一声 | 听到再点录音，容易漏掉起音 | 多数无录音留证功能 | 超过阈值自动触发，带 **3 秒前置缓冲** |
| 夜间挂机回听成本 | 整晚录十几个小时，文件大且难找 | 只有数字或截图，无音频 | 只留存超标片段，带时间线与整段波形 |
| 低频嗡嗡声检测 | 很难从总音里分辨低频 | 总分贝常被稀释，看不出异常 | 支持 **20–20000Hz** 进阶频谱（如 20–100Hz） |
| 误触发过滤 | 无过滤，风声人声全录进去 | 无过滤 | 支持 **本地 AI 声音识别** 与智能防误触 |
| 跨设备快速查看 | 依赖系统自带工具 | 需装 App | **网页版**免安装即开 + **Android App** 完整取证 |

---

## 适用场景

1. **楼上撞击声与生活噪音留证**：夜间跑跳、拖拉椅子、重物掉落等间歇性响动，自动录下含前 3 秒的完整片段。
2. **低频嗡嗡声排查与定位**：针对电梯机房、水泵、空调外机或邻近低音引起的共振，锁定 20–100Hz 频段记录启停规律。
3. **物业沟通、房东协调与投诉材料整理**：按日期、时间段、参考分贝与音频片段形成可核查的事实记录，减少无效情绪争执。

---

## 专题指南与模板

### 中文专题
- [楼上噪音怎么录音取证？3 步留下有效证据](https://anti-noise.bdyhkj.com/zh/upstairs-noise-evidence/)
- [手机分贝仪怎么用？噪音检测读数参考与注意事项](https://anti-noise.bdyhkj.com/zh/decibel-meter/)
- [低频噪音怎么检测？频谱判断与记录方法](https://anti-noise.bdyhkj.com/zh/low-frequency-noise/)
- [噪音扰民怎么投诉？投诉材料与噪音记录表模板](https://anti-noise.bdyhkj.com/zh/noise-complaint/)

### English Guides
- [Noise Log Template for Neighbor and Apartment Noise](https://anti-noise.bdyhkj.com/noise-log-template/)
- [How to Document Neighbor Noise Evidence](https://anti-noise.bdyhkj.com/neighbor-noise-evidence/)
- [How to Document Low-Frequency Noise and Bass Vibration](https://anti-noise.bdyhkj.com/low-frequency-noise/)
- [Apartment Noise Complaint Guide](https://anti-noise.bdyhkj.com/apartment-noise-complaint/)
- [Free Browser Decibel Monitor for Noise Logs](https://anti-noise.bdyhkj.com/decibel-monitor/)

---

## 常见问题精选

**1. 为什么刚超过阈值才开始录音，却能录到触发前的第一声响动？**  
Android App 在监听时会在内存环形缓冲中持续保留最近 3 秒音频（前置缓冲）。一旦音量达到阈值开始写文件，会自动将触发前 3 秒拼接到录音开头，因此能完整保留突发撞击声。

**2. 手机测出来的分贝值准确吗？能直接作为官方执法依据吗？**  
手机和浏览器麦克风未经过专业声学计量检定，受机型硬件、系统降噪与环境影响，读数属于**参考分贝值**，主要用于同一设备、同一位置下的昼夜趋势对比与触发判断。正式检测报告需由具备资质的专业机构使用检定合格的声级计现场测量。

**3. 网页版和 Android App 有什么区别？**  
网页版免安装，适合临时检测参考分贝值、体验环境声分析并整理时间线；Android App 提供后台前台服务持续监听、3 秒前置缓冲自动录音、整段波形图、20–20000Hz 进阶频谱触发、本地 AI 声音识别与声学测试场等完整功能。

**4. 更多问题或需要反馈 Bug？**  
请查看 [完整 FAQ（docs/FAQ.md）](docs/FAQ.md)，或通过 GitHub Issues 提交问题与建议。

---

## 免责声明

- 本工具（含 Android App 与网页版）测得的分贝数值为日常参考分贝值，不等同于经过法定计量检定的专业声级计结果。
- 本仓库及官网内的所有取证方法、记录表与沟通模板仅供参考，不构成任何法律意见；进行录音及沟通维权前，请遵守所在地区的法律法规与小区管理规定。
