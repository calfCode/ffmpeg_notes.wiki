2025 年 8 月 22 日，FFmpeg 8.0 代号 “Huffman” 正式发布。主要新特性如下：

# 原生解码器
• APV、ProRes RAW、RealVideo 6.0、Sanyo LD-ADPCM、G.728

# VVC 解码器增强
• 支持 IBC、ACT、Palette Mode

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



# 新滤镜
• colordetect、pad_cuda、scale_d3d11、Whisper 等  



# 基础设施现代化
• 邮件列表服务器已全面升级  

• 新的代码托管平台 code.ffmpeg.org（Forgejo 实例）已启用并接受贡献
