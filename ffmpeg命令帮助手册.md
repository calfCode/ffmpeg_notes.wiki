基于ffmpeg version N-120818-gf62d878911-20250822 的doc目录的ffmpeg.html （ffmpeg8/doc/ffmpeg.html）

# 1 概要  
    ffmpeg [全局选项] {[输入文件选项] -i 输入URL} ... {[输出文件选项] 输出URL} ...
# 2 描述  

FFmpeg 是一个通用的媒体转换器。它可以读取各种各样的输入源 - 包括实时抓取/录制设备 - 进行过滤，并将它们转码成多种输出格式。

FFmpeg 可以从任意数量的输入源读取（可以是常规文件、管道、网络流、抓取设备等），这些**输入源通过 -i 选项指定**，并写入到任意数量的输出目标，这些输出目标由普通的输出 URL 指定。命令行中任何无法解释为选项的内容都被视为输出 URL。

原则上，每个输入或输出可以包含任意数量的不同类型的基本流（视频/音频/字幕/附件/数据），尽管容器格式可能会限制允许的流数量和/或类型。选择哪些输入的哪些流将进入哪些输出，可以自动完成，也可以**使用 -map 选项**（参见"流选择"章节）。

要在选项中引用输入/输出，必须使用它们的索引（从0开始）。例如，第一个输入是 0，第二个是 1，依此类推。同样，输入/输出中的流也通过它们的索引引用。例如，2:3 指的是第三个输入或输出中的第四个流。另请参阅"流指定符"章节。

作为一般规则，选项应用于下一个指定的文件。因此，顺序很重要，同一个选项可以在命令行中多次出现。每次出现都会应用于下一个输入或输出文件。此规则的例外是全局选项（例如详细级别），应该首先指定这些选项。

**不要混合输入和输出文件** - 首先指定所有输入文件，然后指定所有输出文件。也不要混合属于不同文件的选项。所有选项仅适用于下一个输入或输出文件，并在文件之间重置。

以下是一些简单的例子。

将输入媒体文件转换为不同格式，通过重新编码媒体流：  

ffmpeg -i input.avi output.mp4  

设置输出文件的视频比特率为 64 kbit/s：  

ffmpeg -i input.avi -b:v 64k -bufsize 64k output.mp4  

强制输出文件的帧率为 24 fps（每秒帧数）：  

ffmpeg -i input.avi -r 24 output.mp4  

强制输入文件的帧率为 1 fps（仅对原始格式有效），并将输出文件的帧率设为 24 fps：  

ffmpeg -r 1 -i input.m2v -r 24 output.mp4  


# 3 详细描述
FFmpeg 构建了一个由以下组件组成的转码管道。程序的操作过程是输入数据块从源头沿着管道流向接收端，同时在途中被遇到的组件进行转换。

以下是可用的组件类型：

## 解复用器（Demuxers）
解复用器（"demultiplexers"的简称）读取输入源以提取：

    全局属性，如元数据或章节信息
    输入基本流列表及其属性  

每个 -i 选项会创建一个解复用器实例，并将编码后的数据包发送给解码器或复用器。  


在其他文献中，解复用器有时被称为分离器（splitters），因为它们的主要功能是将文件分离成基本流（尽管有些文件只包含一个基本流）。

解复用器的示意图如下：  

<img width="628" height="528" alt="image" src="https://github.com/user-attachments/assets/45b39cb1-7b21-4261-8305-1f82e270c566" />  

## 解码器（Decoders）
解码器接收音频、视频或字幕基本流的编码（压缩）数据包，并将它们解码为原始帧（视频的像素数组，音频的 PCM）。解码器通常与解复用器中的基本流相关联（并从中接收输入），但有时也可以独立存在（参见回环解码器）。

解码器的示意图如下：  
<img width="362" height="177" alt="image" src="https://github.com/user-attachments/assets/f5518afc-af71-4751-9732-8fea5a1a21bc" />  

## 过滤器图（Filtergraphs）
过滤器图处理和转换原始音频或视频帧。过滤器图由一个或多个链接成图的单独过滤器组成。过滤器图有两种类型 - 简单和复杂，分别通过 -filter 和 -filter_complex 选项配置。

简单过滤器图与输出基本流相关联；它从解码器接收要过滤的输入，并将过滤后的输出发送到该输出流的编码器。

一个执行去隔行（使用 yadif 去隔行器）然后调整大小（使用 scale 过滤器）的简单视频过滤器图可能如下所示：  
<img width="567" height="227" alt="image" src="https://github.com/user-attachments/assets/63de90f5-d230-4b50-9986-15ea57ffdb6d" />

复杂过滤器图是独立的，不与任何特定流相关联。它可以有多个（或零个）输入，可能是不同类型（音频或视频），每个输入都从解码器或另一个复杂过滤器图的输出接收数据。它还有一个或多个输出，这些输出提供给编码器或另一个复杂过滤器图的输入。

以下示例图表示一个具有 3 个输入和 2 个输出（全部为视频）的复杂过滤器图：  
<img width="752" height="430" alt="image" src="https://github.com/user-attachments/assets/deface56-f90f-4cee-a505-abbd913f40ce" />  

第二个输入的帧被叠加在第一个输入的帧上。第三个输入的帧被重新缩放，然后复制成两个相同的流。其中一个流被叠加在前两个组合输入上，结果作为过滤器图的第一个输出。另一个副本成为过滤器图的第二个输出。

## 编码器（Encoders）
编码器接收原始音频、视频或字幕帧，并将它们编码为编码数据包。编码（压缩）过程通常是有损的 - 它会降低流质量以使输出更小；一些编码器是无损的，但代价是输出大小要大得多。视频或音频编码器从某个过滤器图的输出接收输入，字幕编码器从解码器接收输入（因为尚不支持字幕过滤）。每个编码器都与某个复用器的输出基本流相关联，并将其输出发送到该复用器。

编码器的示意图如下：  
<img width="389" height="194" alt="image" src="https://github.com/user-attachments/assets/7cffa8c0-b746-469e-9d61-e64cc370ede2" />  

## 复用器（Muxers）
复用器（"multiplexers"的简称）从编码器（转码路径）或直接从解复用器（流复制路径）接收其基本流的编码数据包，对它们进行交错（当有多个基本流时），并将结果字节写入输出文件（或管道、网络流等）。

复用器的示意图如下：  
<img width="690" height="731" alt="image" src="https://github.com/user-attachments/assets/bd7bc933-4e84-4978-93c8-edc096758e73" />   
 
这个详细描述展示了 FFmpeg 如何通过一系列组件（解复用器、解码器、过滤器图、编码器和复用器）处理媒体数据，从而实现各种复杂的媒体转换和处理任务。  


## 3.1 流复制（Streamcopy）
FFmpeg 中最简单的管道是单流复制，即复制一个输入基本流的数据包，而不对其进行解码、过滤或编码。例如，考虑一个名为 INPUT.mkv 的输入文件，它有 3 个基本流，我们取其中的第二个并将其写入文件 OUTPUT.mp4。这样一个管道的示意图如下  
<img width="856" height="434" alt="image" src="https://github.com/user-attachments/assets/cff6fe2d-b034-4467-a1dd-715dc4da4126" />  
上述管道可以通过以下命令行构建：  
    ffmpeg -i INPUT.mkv -map 0:1 -c copy OUTPUT.mp4  
在这个命令行中：

有一个单一的输入 INPUT.mkv；
这个输入没有输入选项；
有一个单一的输出 OUTPUT.mp4；
这个输出有两个输出选项：
**-map 0:1 选择要使用的输入流 - 从索引为 0 的输入（即第一个）中选择索引为 1 的流（即第二个）；**
**-c copy 选择复制编码器，即不进行解码或编码的流复制。**
流复制对于更改基本流数量、容器格式或修改容器级元数据非常有用。**由于没有解码或编码，它非常快且没有质量损失。**然而，由于各种因素（例如，目标容器所需的某些信息在源中不可用），它可能在某些情况下不起作用。应用过滤器显然也是不可能的，因为过滤器是对解码后的帧进行操作的。

例如：
Input #0, mov,mp4,m4a,3gp,3g2,mj2, from 'videoplayback_v.mp4':  

  Metadata:  

    major_brand     : isom  

    minor_version   : 512  

    compatible_brands: isomiso2avc1mp41  

    encoder         : Lavf62.4.100  

  Duration: 00:00:50.56, start: 0.000000, bitrate: 451 kb/s  

  Stream #0:0[0x1](und): Video: h264 (Main) (avc1 / 0x31637661), yuv420p(tv, bt709, progressive), 360x640 [SAR 1:1 DAR 9:16], 450 kb/s, 25 fps, 25 tbr, 12800 tbn (default)  

    Metadata:  

      handler_name    : ISO Media file produced by Google Inc. Created on: 09/13/2023.  

      vendor_id       : [0][0][0][0]  

   4.64 M-V:  0.008 fd=   0 aq=    0KB vq=   64KB sq=    0B  

从videoplayback.mp4提取音频流：  

ffmpeg -i videoplayback.mp4 -map 0:1 -c copy videoplayback_a.aac  

从videoplayback.mp4提取视频流：  

ffmpeg -i videoplayback.mp4 -map 0:0 -c copy videoplayback_v.mp4  



可以构建更复杂的流复制场景 - 例如，将两个输入文件的流合并到一个输出中：  
<img width="783" height="318" alt="image" src="https://github.com/user-attachments/assets/01b103fd-6758-49d7-afff-4f407883382e" />  
这可以通过以下命令行构建：  
ffmpeg -i videoplayback_a.aac -i videoplayback_v.mp4 -map 0:0 -map 1:0 -c copy videoplayback2.mp4  
  
这里输出的 -map 选项使用了两次，在输出文件中创建了两个流 - 一个由第一个输入提供，一个由第二个输入提供。-c 选项的单个实例为这两个流都选择了流复制。  
最终结果：  
Input #0, mov,mp4,m4a,3gp,3g2,mj2, from 'videoplayback2.mp4':  

  Metadata:  

    major_brand     : isom  

    minor_version   : 512  

    compatible_brands: isomiso2avc1mp41  

    encoder         : Lavf62.4.100  

  Duration: 00:00:50.57, start: 0.000000, bitrate: 584 kb/s  

  Stream #0:0[0x1](und): Audio: aac (LC) (mp4a / 0x6134706D), 44100 Hz, stereo, fltp, 128 kb/s (default)  

    Metadata:  

      handler_name    : SoundHandler  

      vendor_id       : [0][0][0][0]  

  Stream #0:1[0x2](und): Video: h264 (Main) (avc1 / 0x31637661), yuv420p(tv, bt709, progressive), 360x640 [SAR 1:1 DAR 9:16], 450 kb/s, 25 fps, 25 tbr, 12800 tbn (default)  

    Metadata:  

      handler_name    : ISO Media file produced by Google Inc. Created on: 09/13/2023.  

      vendor_id       : [0][0][0][0]    


您也可以结合流指定符使用此选项的多个实例，为每个流应用不同的值，这将在后续章节中演示。


相反的场景是将单个输入的多个流分割到多个输出中：  
<img width="860" height="346" alt="image" src="https://github.com/user-attachments/assets/a509064e-1cb7-42ef-8a9e-10c12d6aaf7b" />
通过以下命令构建：  
  
ffmpeg -i INPUT.mkv -map 0:0 -c copy OUTPUT0.mp4 -map 0:1 -c copy OUTPUT1.mp4    
ffmpeg -i videoplayback.mp4 -map 0:0 -c copy v.mp4 -map 0:1 -c copy a.aac  

注意，即使值相同，每个输出文件也需要一个单独的 -c 选项实例。这是因为非全局选项（大多数选项都是如此）仅在它们所放置的文件的上下文中应用。

这些示例当然可以进一步推广为任意数量的输入到任意数量的输出的任意重映射。  

## 3.2 转码
转码是解码流然后再次编码的过程。由于编码通常计算成本高，并且在大多数情况下会降低流质量（即有损），因此您应该只在需要时进行转码，否则执行流复制。转码的典型原因有：

应用过滤器 - 例如调整视频大小、去隔行或叠加视频；重新采样或混合音频；
您想将流输送到无法解码原始编解码器的设备。
**请注意，ffmpeg将转码所有音频、视频和字幕流，除非您为它们指定-c copy。**

考虑一个示例管道，它读取一个包含一个音频和一个视频流的输入文件，转码视频并将音频复制到单个输出文件中。这可以通过以下方式示意表示：  
<img width="911" height="594" alt="image" src="https://github.com/user-attachments/assets/9fdd0205-1229-4c8d-a929-d09142bc9741" />
  
并通过以下命令行实现：

ffmpeg -i INPUT.mkv -map 0:v -map 0:a -c:v libx264 -c:a copy OUTPUT.mp4

注意它如何使用流指示符:v和:a来选择输入流并对它们应用-c选项的不同值；有关更多详细信息，请参阅流指示符部分。  
  
## 3.3 过滤
在转码过程中，音频和视频流可以在编码前通过简单或复杂的过滤图进行过滤处理。

### 3.3.1 简单过滤图
简单过滤图是那些只有一个输入和一个输出，且类型相同（音频或视频）的过滤图。它们通过每个流的 -filter 选项进行配置（分别使用 -vf 和 -af 作为 -filter:v（视频）和 -filter:a（音频）的别名）。请注意，简单过滤图与其输出流相关联，因此例如，如果您有多个音频流，-af 将为每个流创建一个单独的过滤图。

以上面的转码示例为基础，添加过滤（为了清晰起见，省略了音频）后，它看起来像这样：  
<img width="804" height="644" alt="image" src="https://github.com/user-attachments/assets/f439d473-538d-4629-a214-40311a1665de" />
  
### 3.3.2 复杂过滤图
复杂过滤图是那些不能简单地描述为应用于一个流的线性处理链的过滤图。例如，当图有多个输入和/或输出，或者当输出流类型与输入不同时，就会出现这种情况。复杂过滤图通过 -filter_complex 选项进行配置。请注意，此选项是全局性的，因为复杂过滤图本质上不能明确地与单个流或文件关联。每个 -filter_complex 实例都会创建一个新的复杂过滤图，并且可以有任意数量的复杂过滤图。

复杂过滤图的一个简单例子是叠加（overlay）过滤器，它有两个视频输入和一个视频输出，包含一个视频叠加在另一个之上。它的音频对应物是混音（amix）过滤器。

## 3.4 回环解码器
虽然解码器通常与解复用器流相关联，但也可以创建"回环"解码器，它们解码某些编码器的输出，并允许将其反馈到复杂过滤图中。这是通过 -dec 指令完成的，该指令以应该被解码的输出流的索引作为参数。每个这样的指令都会创建一个新的回环解码器，从零开始用连续的整数进行索引。然后，这些索引应该用于在复杂过滤图链接标签中引用回环解码器，如 -filter_complex 的文档中所述。  
ffmpeg -i videoplayback.mp4 -map 0:v:0 -c:v libx264 -crf 45 -f null - -threads 3 -dec 0:0 -filter_complex "[0:v][dec:0]hstack[stack]" -map [stack] -c:v ffv1 videoplayback_f1.mp4  
这条FFmpeg命令执行了一个复杂的视频处理操作，我将逐步解释：

-i videoplayback.mp4：指定输入文件为videoplayback.mp4。

-map 0:v:0：从第一个输入文件（索引0）中选择第一个视频流。

-c:v libx264 -crf 45：使用H.264编码器（libx264）对视频进行编码，并设置CRF（恒定速率因子）为45。CRF值越高，质量越低，文件越小。45是一个相当低的质量设置。

-f null -：将编码后的视频输出到空设备（null），这意味着这部分输出不会被保存到文件中。这里的破折号（-）表示这是一个输出，但不会被写入文件。

-threads 3：为后续的解码操作指定使用3个线程。

-dec 0:0：创建一个回环解码器，用于解码之前用libx264编码的低质量视频流。这里的0:0表示解码第一个输出（索引0）的第一个流。

-filter_complex "[0:v][dec:0]hstack[stack]"：设置一个复杂的过滤图：

[0:v]：原始输入视频流  

[dec:0]：通过回环解码器解码的视频流  

hstack：水平堆叠过滤器，将两个视频并排放置  

[stack]：给过滤器的输出命名为"stack"  

-map [stack]：将过滤图的输出（命名为"stack"的流）映射到最终输出文件。  

-c:v ffv1：使用FFV1编码器对最终视频进行无损编码。  


videoplayback_f1.mp4：指定输出文件名。  

总结：这条命令的作用是将原始视频与其低质量版本（先编码再解码）并排显示，然后将这个并排的视频无损地保存到新文件中。这种操作通常用于视觉质量比较，可以直观地看出编码过程中的质量损失  
ffmpeg -i videoplayback.mp4 -map 0:v:0 -c:v libx264 -crf 45 -f null - -threads 3 -dec 0:0 -filter_complex "[0:v][dec:0]vstack[stack]" -map [stack] -c:v ffv1 videoplayback_fv.mp4  
垂直上下显示



ffmpeg -i INPUT                                        \
  -map 0:v:0 -c:v libx264 -crf 45 -f null -            \
  -threads 3 -dec 0:0                                  \
  -filter_complex '[0:v][dec:0]hstack[stack]'          \
  -map '[stack]' -c:v ffv1 OUTPUT  
读取输入视频并

（第2行）使用libx264以低质量进行编码；
（第3行）使用3个线程解码此编码流；
（第4行）将解码后的视频与原始输入视频并排放置；
（第5行）然后将组合视频进行无损编码并写入OUTPUT。
这样的转码管道可以用以下图表表示：  
<img width="1060" height="794" alt="image" src="https://github.com/user-attachments/assets/1dba3eec-1225-4e4c-86b7-368c00cd5638" />  

# 4 流选择
ffmpeg提供了**-map选项**，用于手动控制每个输出文件中的流选择。用户可以跳过-map，让ffmpeg按照下面描述的方式自动选择流。-vn / -an / -sn / -dn选项可以用来分别跳过包含视频、音频、字幕和数据流，无论是手动映射还是自动选择的流，除了那些作为复杂过滤图输出的流。

## 4.1 描述
以下小节描述了流选择中涉及的各种规则。随后的示例展示了这些规则在实践中如何应用。

虽然我们尽力准确反映程序的行为，但FFmpeg正在持续开发中，自本文撰写时起代码可能已经发生了变化。

### 4.1.1 自动流选择 
在没有为特定输出文件提供任何map选项的情况下，ffmpeg会检查输出格式，以确认可以包含哪些类型的流，即视频、音频和/或字幕。对于每种可接受的流类型，ffmpeg会从所有输入中选择一个可用的流。

它将根据以下标准选择流：

对于视频，选择分辨率最高的流，
对于音频，选择声道数最多的流，
对于字幕，选择找到的第一个字幕流，但有一个注意事项。输出格式的默认字幕编码器可以是基于文本的或基于图像的，只有相同类型的字幕流才会被选择。
在多个相同类型的流评分相等的情况下，会选择索引最低的流。

数据或附件流不会被自动选择，只能使用-map包含。

### 4.1.2 手动流选择
当使用-map时，只有用户映射的流会被包含在该输出文件中，下面描述的过滤图输出可能有一个例外。

### 4.1.3 复杂过滤图
如果有任何带有未标记垫（unlabeled pads）的复杂过滤图输出流，它们将被添加到第一个输出文件中。如果输出格式不支持该流类型，这将导致致命错误。在没有map选项的情况下，包含这些流会导致跳过它们类型的自动流选择。如果存在map选项，这些过滤图流会在映射流之外被包含。

带有标记垫（labeled pads）的复杂过滤图输出流必须且只能被映射一次。

### 4.1.4 流处理
流处理独立于流选择，下面描述的字幕有一个例外。流处理是通过-codec选项设置的，该选项针对特定输出文件中的流。特别是，编解码器选项是在流选择过程之后由ffmpeg应用的，因此不会影响后者。如果没有为流类型指定-codec选项，ffmpeg将选择由输出文件复用器注册的默认编码器。

字幕存在一个例外。如果为输出文件指定了字幕编码器，将包含找到的第一个任何类型的字幕流，无论是文本还是图像。ffmpeg不验证指定的编码器是否可以转换所选流，或者转换后的流是否可以在输出格式中接受。这一点也普遍适用：当用户手动设置编码器时，流选择过程无法检查编码后的流是否可以被复用到输出文件中。如果不能，ffmpeg将中止，所有输出文件都将无法处理。

## 4.2 示例
以下示例说明了ffmpeg流选择方法的行为、特性和限制。

它们假设有以下三个输入文件。
  
<img width="486" height="456" alt="image" src="https://github.com/user-attachments/assets/9b54e4bf-c252-4019-b4fa-bed140a60520" />
  
ffmpeg -i A.avi -i B.mp4 out1.mkv out2.wav -map 1:a -c:a copy out3.mov  

指定了三个输出文件，对于前两个，没有设置-map选项，因此ffmpeg将自动为这两个文件选择流。

out1.mkv是一个Matroska容器文件，接受视频、音频和字幕流，所以ffmpeg将尝试选择每种类型的一个流。
对于视频，它将选择来自B.mp4的流0，因为它在所有输入视频流中具有最高的分辨率。
对于音频，它将选择来自B.mp4的流3，因为它具有最多的声道数。
对于字幕，它将选择来自B.mp4的流2，这是A.avi和B.mp4中的第一个字幕流。

out2.wav只接受音频流，所以只选择来自B.mp4的流3。

对于out3.mov，由于设置了-map选项，不会进行自动流选择。-map 1:a选项将选择第二个输入B.mp4中的所有音频流。该输出文件中不会包含其他流。

对于前两个输出，所有包含的流都将被转码。选择的编码器将是每种输出格式注册的默认编码器，可能与所选输入流的编解码器不匹配。

对于第三个输出，音频流的编解码器选项已设置为copy，因此不会发生或不能发生解码-过滤-编码操作。所选流的数据包将从输入文件传送并在输出文件中进行复用。  
ffmpeg -i C.mkv out1.mkv -c:s dvdsub -an out2.mkv  
虽然out1.mkv是一个接受字幕流的Matroska容器文件，但只会选择一个视频流和一个音频流。C.mkv的字幕流是基于图像的，而Matroska复用器的默认字幕编码器是基于文本的，因此预计字幕的转码操作会失败，所以该流不会被选择。然而，在out2.mkv中，命令中指定了字幕编码器，因此除了视频流外，还选择了字幕流。-an的存在禁用了out2.mkv的音频流选择  
ffmpeg -i A.avi -i C.mkv -i B.mp4 -filter_complex "overlay" out1.mp4 out2.srt  
这里使用-filter_complex选项设置了一个过滤图，它由一个视频过滤器组成。overlay过滤器需要恰好两个视频输入，但没有指定，所以使用了前两个可用的视频流，即A.avi和C.mkv的视频流。过滤器的输出垫没有标签，因此被发送到第一个输出文件out1.mp4。由于这个原因，跳过了视频流的自动选择，否则会选择B.mp4中的流。声道数最多的音频流，即B.mp4中的流3，被自动选择。然而，没有选择字幕流，因为MP4格式没有注册默认的字幕编码器，并且用户没有指定字幕编码器。

第二个输出文件out2.srt只接受基于文本的字幕流。所以，尽管第一个可用的字幕流属于C.mkv，但它是基于图像的，因此被跳过。被选择的流，B.mp4中的流2，是第一个基于文本的字幕流。  

ffmpeg -i A.avi -i B.mp4 -i C.mkv -filter_complex "[1:v]hue=s=0[outv];overlay;aresample" \
       -map '[outv]' -an        out1.mp4 \
                                out2.mkv \
       -map '[outv]' -map 1:a:0 out3.mkv  
上述命令将会失败，因为标记为[outv]的输出垫已被映射两次。所有输出文件都不会被处理。  

ffmpeg -i A.avi -i B.mp4 -i C.mkv -filter_complex "[1:v]hue=s=0[outv];overlay;aresample" \
       -an        out1.mp4 \
                  out2.mkv \
       -map 1:a:0 out3.mkv  
上述命令也会失败，因为hue过滤器的输出有一个标签[outv]，但没有被映射到任何地方。

该命令应该按如下方式修改，  
ffmpeg -i A.avi -i B.mp4 -i C.mkv -filter_complex "[1:v]hue=s=0,split=2[outv1][outv2];overlay;aresample" \
        -map '[outv1]' -an        out1.mp4 \
                                  out2.mkv \
        -map '[outv2]' -map 1:a:0 out3.mkv  
来自B.mp4的视频流被发送到hue过滤器，其输出使用split过滤器克隆一次，并且两个输出都被标记。然后各自的副本被映射到第一个和第三个输出文件。  

overlay过滤器需要两个视频输入，使用了前两个未使用的视频流。这些是来自A.avi和C.mkv的流。overlay输出没有标记，所以它被发送到第一个输出文件out1.mp4，无论是否存在-map选项。  

aresample过滤器被发送第一个未使用的音频流，即A.avi的音频流。由于这个过滤器输出也没有标记，它也被映射到第一个输出文件。-an的存在只抑制音频流的自动或手动流选择，而不是从过滤图发送的输出。这两个映射的流在out1.mp4中的顺序将排在映射流之前。  

映射到out2.mkv的视频、音频和字幕流完全由自动流选择决定。  

out3.mkv由来自hue过滤器的克隆视频输出和来自B.mp4的第一个音频流组成。  

# 5 选项
所有数值选项，如果没有另外指定，都接受一个表示数字的字符串作为输入，该字符串后面可以跟随一个SI单位前缀，例如：'K'、'M'或'G'。

如果在SI单位前缀后附加'i'，则完整的前缀将被解释为二进制倍数的单位前缀，它基于1024的幂而不是1000的幂。在SI单位前缀后附加'B'会将值乘以8。这允许使用例如：'KB'、'MiB'、'G'和'B'作为数字后缀。

不接受参数的选项是布尔选项，并将相应的值设置为true。可以通过在选项名称前加上"no"来将它们设置为false。例如，使用"-nofoo"将把名为"foo"的布尔选项设置为false。

接受参数的选项支持一种特殊语法，其中在命令行上给出的参数被解释为从中加载实际参数值的文件路径。要使用此功能，请在选项名称前（在前导破折号之后）立即添加一个正斜杠'/'。例如：  
ffmpeg -i INPUT -/filter:v filter.script OUTPUT  
将从名为filter.script的文件中加载过滤图描述。  
  
## 5.1 流指示符
某些选项是按每个流应用的，例如比特率或编解码器。流指示符用于精确指定给定选项属于哪个流或哪些流。

流指示符是一个通常附加在选项名称后面并用冒号与其分隔的字符串。例如，-codec:a:1 ac3包含a:1流指示符，它匹配第二个音频流。因此，它将为第二个音频流选择ac3编解码器。

一个流指示符可以匹配多个流，这样选项就会应用于所有这些流。例如，-b:a 128k中的流指示符匹配所有音频流。

空的流指示符匹配所有流。例如，-codec copy或-codec: copy将复制所有流而不重新编码。

流指示符可能的形式有：

stream_index
匹配具有此索引的流。例如，-threads:1 4将第二个流的线程数设置为4。如果stream_index用作附加流指示符（见下文），则它从匹配的流中选择编号为stream_index的流。流编号基于libavformat检测到的流的顺序，除非还指定了流组指示符或程序ID。在这种情况下，它基于组或程序中流的排序。

stream_type[:additional_stream_specifier]
stream_type是以下之一：'v'或'V'表示视频，'a'表示音频，'s'表示字幕，'d'表示数据，'t'表示附件。'v'匹配所有视频流，'V'只匹配不是附加图片、视频缩略图或封面艺术的视频流。如果使用additional_stream_specifier，则它匹配既具有此类型又匹配additional_stream_specifier的流。否则，它匹配指定类型的所有流。

g:group_specifier[:additional_stream_specifier]
匹配在具有指示符group_specifier的组中的流。如果使用additional_stream_specifier，则它匹配既是组的一部分又匹配additional_stream_specifier的流。group_specifier可能是以下之一：

group_index
匹配具有此组索引的流。

#group_id或i:group_id
匹配具有此组ID的流。

p:program_id[:additional_stream_specifier]
匹配在具有ID program_id的程序中的流。如果使用additional_stream_specifier，则它匹配既是程序的一部分又匹配additional_stream_specifier的流。

#stream_id或i:stream_id
通过流ID匹配流（例如MPEG-TS容器中的PID）。

m:key[:value]
匹配具有指定值的元数据标签key的流。如果未给出value，则匹配包含具有任何值的给定标签的流。key或value中的冒号字符':'需要用反斜杠转义。

disp:dispositions[:additional_stream_specifier]
匹配具有给定处置（disposition）的流。dispositions是用'+'连接的一个或多个处置（如-dispositions选项打印的那样）的列表。

u
匹配具有可用配置的流，必须定义编解码器，并且必须存在基本信息，如视频尺寸或音频采样率。

请注意，在ffmpeg中，通过元数据匹配只能在输入文件中正常工作。  























