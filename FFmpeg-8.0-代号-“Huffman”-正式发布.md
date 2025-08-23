2025 年 8 月 22 日，FFmpeg 8.0 代号 “Huffman” 正式发布。主要新特性如下：

# 原生解码器
• APV、ProRes RAW、RealVideo 6.0、Sanyo LD-ADPCM、G.728

### APV（Samsung Advanced Professional Video）  

• 目标：给电影级摄像机、高端手机提供 免版税、可感知无损 的 4K/8K 录制格式。  

• 特点：帧内编码、帧瓦片、HDR10+、最高 2 Gbps 码率，方便多代剪辑不降级。  

• 工具链：OpenAPV 开源实现、FFmpeg 8.0 已内置编解码器。  

### ProRes RAW（Apple）  

• 使用：Atomos Ninja/Shogun、DJI Zenmuse X7、Blackmagic 等外录设备直接录制；Final Cut Pro、Premiere、Resolve 原生支持。  

• 价值：保留传感器原始数据，后期调色空间大，文件却比 CinemaDNG 小。  

### RealVideo 6.0  

• 场景：早期 RealPlayer 在线视频、部分监控 DVR；今天主要用于 历史资料转码、存档回放。  

• 现状：FFmpeg 8.0 新增解码器，方便把老片库迁移到现代格式。  

### Sanyo LD-ADPCM  

• 场景：90-00 年代 Sanyo 摄像机、Game Boy Advance、电子宠物、早教机中的 低比特率语音/音乐片段。  

• 现状：FFmpeg 解码后可用于 游戏模拟器、怀旧视频重制。  

### G.728  

• 场景：基于 16 kbps 的语音通信，常见于 VoIP 网关、调度台、IP 对讲、卫星链路。  

• 优势：低时延、抗丢包，FFmpeg 8.0 现可直接解码用于 录音、转码、质量分析。  





# VVC 解码器增强
• 支持 IBC、ACT、Palette Mode  

IBC：把屏幕上已经出现过的文字、图标整块复制到当前位置，省掉重新编码，大幅节省码率，特别适用于桌面共享、游戏直播等屏幕内容  
  
ACT：先把 RGB 转成更适合压缩的 YCgCo，压缩完再无损转回 RGB，既减少颜色失真又降低数据量  

Palette Mode：  把 CU（编码单元）里出现最多的几种颜色做成一张“小色卡”，每个像素只用记录“第几号颜色”，大幅减少需要编码的数据，适合文字、PPT、网页等大面积纯色场景  



# 基于 Vulkan 计算着色器的编解码器
• 解码：FFv1、ProRes RAW  

• 编码：FFv1（新编码器 ffv1_vulkan）  

• 即将合并：ProRes（编+解）与 VC-2（编+解）  

这些编解码器完全依赖 Vulkan 1.3 的计算管线，无需专用硬件加速器；只要有支持 Vulkan 1.3 的 GPU 即可运行。  

• 解码器沿用现有 hwaccel API，启用 Vulkan 解码即可自动生效。  

• 编码器需显式指定 ffv1_vulkan（现阶段仅此一种）。  

• 仅易于并行化的编解码器才适合此实现，主流格式暂无计划。  



# 硬件加速解码
• Vulkan VP9  

• VAAPI VVC  

• OpenHarmony H.264 / H.265  



# 硬件加速编码
• Vulkan AV1  

• OpenHarmony H.264 / H.265  



# 新容器 / 格式
• MCC、G.728、Whip、APV  
MCC：一种 轻量级、可扩展的媒体封装/容器格式，专为 低延迟、高效率 场景设计，常用于 实时直播、云渲染、WebRTC 旁路转储 等，需要比 MP4 更小、比 TS 更灵活的“流媒体盒子”  
Whip：把 WebRTC 流“推”给服务器 的标准协议，相当于 “RTMP 的 WebRTC 版”，广泛用于 主播客户端 → 云直播 / 云游戏 / 远程桌面 等低延迟推流场景  




# 新滤镜
• colordetect、pad_cuda、scale_d3d11、Whisper 等  
colordetect：自动识别画面中主色、场景切换、黑场/彩条 并打印时间戳，相当于“机器眼”帮你读视频。应用场景：做内容审核、自动分段、色彩统计报告；跑大批量片源时先让它扫一遍。    

ffmpeg -i in.mp4 -vf colordetect -f null -  
  
pad_cuda：NVIDIA GPU 加速的画布扩展，把视频四周填满指定颜色或图案，处理速度≈CPU 的 5~10×。应用场景：需要把 16:9 补成 4:3、给竖屏视频加背景、直播加边框 且显卡是 NVIDIA 时。 
 
scale_d3d11：D3D11 硬件管线下的缩放，调用 GPU 的 Video Processor 把画面放大/缩小，几乎不占 CPU。应用场景：Windows 上用 D3D11VA 硬解时顺手做 分辨率适配、窗口缩放；播放器/转码都能用。  

Whisper：跑 OpenAI Whisper 语音转文字 的封装滤镜，直接输出字幕或文本，无需外部脚本。应用场景：给 会议录像、课程、vlog 自动生成中英字幕，一条命令搞定。  
ffmpeg -i in.mp4 -vf whisper=model=base,timestamp=word subs.srt



# 基础设施现代化
• 邮件列表服务器已全面升级  

• 新的代码托管平台 code.ffmpeg.org（Forgejo 实例）已启用并接受贡献
