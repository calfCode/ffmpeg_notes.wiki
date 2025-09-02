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

## 5.2 通用选项
这些选项在所有 ff* 工具中共享。  

-L  

显示许可证。  

-h, -?, -help, --help [arg]  

显示帮助。可以指定一个可选参数来打印关于特定项目的帮助。如果没有指定参数，则只显示基本（非高级）工具选项。  

    arg 的可能值为：  

        long  

        打印高级工具选项以及基本工具选项。  

        full  

        打印完整的选项列表，包括编码器、解码器、解复用器、复用器、过滤器等的共享和私有选项。  

        decoder=decoder_name  

        打印名为 decoder_name 的解码器的详细信息。使用 -decoders 选项可以获取所有解码器的列表。  

        encoder=encoder_name  

        打印名为 encoder_name 的编码器的详细信息。使用 -encoders 选项可以获取所有编码器的列表。  

        demuxer=demuxer_name  

        打印名为 demuxer_name 的解复用器的详细信息。使用 -formats 选项可以获取所有解复用器和复用器的列表。  

        muxer=muxer_name  

        打印名为 muxer_name 的复用器的详细信息。使用 -formats 选项可以获取所有复用器和解复用器的列表。  

        filter=filter_name  

        打印名为 filter_name 的过滤器的详细信息。使用 -filters 选项可以获取所有过滤器的列表。  

        bsf=bitstream_filter_name  

        打印名为 bitstream_filter_name 的比特流过滤器的详细信息。使用 -bsfs 选项可以获取所有比特流过滤器的列表。  

        protocol=protocol_name  

        打印名为 protocol_name 的协议的详细信息。使用 -protocols 选项可以获取所有协议的列表。  

-version  

显示版本。  

-buildconf  

显示构建配置，每个选项一行。  

-formats  

显示可用的格式（包括设备）。  

-demuxers  

显示可用的解复用器。  

-muxers  

显示可用的复用器。  

-devices  

显示可用的设备。  

-codecs  

显示 libavcodec 已知的所有编解码器。  

注意，文档中始终使用 “codec” 这个术语，作为更准确的媒体比特流格式的简称。  

-decoders  

显示可用的解码器。  

-encoders  

显示所有可用的编码器。  

-bsfs  

显示可用的比特流过滤器。  

-protocols  

显示可用的协议。  

-filters  

显示可用的 libavfilter 过滤器。  

-pix_fmts  

显示可用的像素格式。  

-sample_fmts  

显示可用的采样格式。  

-layouts  

显示通道名称和标准通道布局。  

-dispositions
显示流的处置方式。  

-colors  

显示已识别的颜色名称。  

-sources device[,opt1=val1[,opt2=val2]...]  

显示输入设备的自动检测源。某些设备可能提供系统依赖的源名称，这些名称可能无法自动检测。返回的列表不能假定总是完整的。  

ffmpeg -sources pulse,server=192.168.0.4  

-sinks device[,opt1=val1[,opt2=val2]...]  

显示输出设备的自动检测汇。某些设备可能提供系统依赖的汇名称，这些名称可能无法自动检测。返回的列表不能假定总是完整的。  

ffmpeg -sinks pulse,server=192.168.0.4  

-loglevel [flags+]loglevel | -v [flags+]loglevel  

    设置库使用的日志级别和标志。  

    可选的标志前缀可以包含以下值：  

        ‘repeat’  

        表示不应压缩重复的日志输出到第一行，并且将省略 “Last message repeated n times” 这一行。  

        ‘level’  

        表示日志输出应在每条消息行前添加 [级别] 前缀。这可以用作日志着色的替代方案，例如，当将日志转储到文件时。  

        ‘time’  

        表示日志行应以时间信息为前缀。  

        ‘datetime’  

        表示日志行应以日期和时间信息为前缀。  

        也可以通过添加 ‘+’/‘-’ 前缀单独设置/重置标志，而不影响其他标志或更改日志级别。当同时设置标志和日志级别时，最后一个标志值和日志级别之间应使用 ‘+’ 分隔符。
日志级别是一个字符串或数字，包含以下值之一：  

        ‘quiet, -8’  

        完全不显示任何内容；保持沉默。  

        ‘panic, 0’  

        仅显示可能导致进程崩溃的致命错误，例如断言失败。目前这尚未用于任何内容。  

        ‘fatal, 8’  

        仅显示致命错误。这些是进程绝对无法继续的错误。  

        ‘error, 16’  

        显示所有错误，包括可以恢复的错误。  

        ‘warning, 24’  

        显示所有警告和错误。任何与可能不正确或意外事件相关的消息都将显示。  

        ‘info, 32’  

        在处理过程中显示信息性消息。这是在警告和错误之外的额外内容。这是默认值。  

        ‘verbose, 40’  

        与 info 相同，只是更加详细。  

        ‘debug, 48’  

        显示一切内容，包括调试信息。  

        ‘trace, 56’  

        例如，要启用重复的日志输出，添加级别前缀，并将日志级别设置为详细：  

        ffmpeg -loglevel repeat+level+verbose -i 输入 输出  

        另一个示例是启用重复的日志输出，而不影响当前级别前缀标志或日志级别的状态：  

        ffmpeg [...] -loglevel +repeat  

        默认情况下，程序会将日志输出到标准错误。如果终端支持着色，则会使用颜色标记错误和警告。可以通过设置环境变量 AV_LOG_FORCE_NOCOLOR 来禁用日志着色，或者通过设置环境变量 AV_LOG_FORCE_COLOR 来强制启用日志着色。  

-report  

将完整的命令行和日志输出转储到当前目录下一个名为 program-YYYYMMDD-HHMMSS.log 的文件中。此文件可用于错误报告。它还意味着 -loglevel debug。  

将环境变量 FFREPORT 设置为任何值都有相同的效果。如果值是一个以 ‘:’ 分隔的 key=value 序列，这些选项将影响报告；如果选项值包含特殊字符或选项分隔符 ‘:’（请参阅 ffmpeg-utils 手册中的 “引用和转义” 部分），则必须对选项值进行转义。  

以下选项被识别：  

file  

设置用于报告的文件名；%p 被扩展为程序的名称，%t 被扩展为时间戳，%% 被扩展为普通的 %  

level  

使用数值设置日志详细程度级别（参见 -loglevel）。  

例如，要将报告输出到名为 ffreport.log 的文件中，并使用日志级别 32（日志级别 info 的别名）：  

FFREPORT=file=ffreport.log:level=32 ffmpeg -i 输入 输出  

解析环境变量中的错误不是致命的，也不会出现在报告中。  

-hide_banner  

禁止打印横幅。  

所有 FFmpeg 工具通常会显示版权声明、构建选项和库版本。可以使用此选项来禁止打印这些信息。  

-cpuflags flags (全局)  

允许设置和清除 CPU 标志。此选项用于测试。除非你知道自己在做什么，否则不要使用它。  

    ffmpeg -cpuflags -sse+mmx ...  

    ffmpeg -cpuflags mmx ...  

    ffmpeg -cpuflags 0 ...  

    此选项的可能标志为：  

    ‘x86’  

        ‘mmx’  

        ‘mmxext’  

        ‘sse’  

        ‘sse2’  

        ‘sse2slow’  

        ‘sse3’  

        ‘sse3slow’  

        ‘ssse3’  

        ‘atom’  

        ‘sse4.1’  

        ‘sse4.2’  

        ‘avx’  

        ‘avx2’  

        ‘xop’  

        ‘fma3’  

        ‘fma4’  

        ‘3dnow’  

        ‘3dnowext’  

        ‘bmi1’  

        ‘bmi2’  

        ‘cmov’  

    ‘ARM’  

        ‘armv5te’  

        ‘armv6’  

        ‘armv6t2’  

        ‘vfp’  

        ‘vfpv3’  

        ‘neon’  

        ‘setend’  

    ‘AArch64’  

        ‘armv8’  

        ‘vfp’  

        ‘neon’  

    ‘PowerPC’  

        ‘altivec’  

    ‘特定处理器’  

        ‘pentium2’  

        ‘pentium3’  

        ‘pentium4’  

        ‘k6’  

        ‘k62’  

        ‘athlon’  

        ‘athlonxp’  

        ‘k8’  

-cpucount count (全局)  

覆盖 CPU 数量的检测。此选项用于测试。除非你知道自己在做什么，否则不要使用它。  

ffmpeg -cpucount 2  

-max_alloc bytes  

设置 ffmpeg 的 malloc 函数族在堆上分配块的最大大小限制。使用此选项时要极度小心。如果你不了解这样做的全部后果，请不要使用。默认值是 INT_MAX。  



## 5.3 AVOptions
这些选项由 libavformat、libavdevice 和 libavcodec 库直接提供。要查看可用的 AVOptions 列表，请使用 -help 选项。它们被分为两类：  

通用  

这些选项可以设置给任何容器、编解码器或设备。通用选项在容器/设备的 AVFormatContext 选项下列出，在编解码器的 AVCodecContext 选项下列出。  

私有  

这些选项特定于给定的容器、设备或编解码器。私有选项在它们对应的容器/设备/编解码器下列出。  

例如，要将 MP3 文件的头部写为 ID3v2.3 而不是默认的 ID3v2.4，可以使用 MP3 复用器的 id3v2_version 私有选项：  

ffmpeg -i input.flac -id3v2_version 3 out.mp3  

所有编解码器的 AVOptions 都是按流设置的，因此应该附加流限定符：
ffmpeg -i multichannel.mxf -map 0:v:0 -map 0:a:0 -map 0:a:0 -c:a:0 ac3 -b:a:0 640k -ac:a:1 2 -c:a:1 aac -b:2 128k out.mp4  

在上面的例子中，一个多声道音频流被映射两次用于输出。第一个实例使用 ac3 编解码器和 640k 的比特率进行编码。第二个实例被下混到 2 个声道，并使用 aac 编解码器进行编码。使用输出流的绝对索引为其指定了 128k 的比特率。  

注意：对于布尔值 AVOptions，不能使用 -nooption 语法，应使用 -option 0/-option 1。  

注意：通过在选项名称前添加 v/a/s 来指定每个流的 AVOptions 的旧的、未被文档记录的方式现在已经过时，很快就会被移除。  


## 5.4 主要选项  

-f fmt (输入/输出)  

强制输入或输出文件格式。通常情况下，输入文件的格式会自动检测，输出文件的格式则根据文件扩展名猜测，因此在大多数情况下不需要使用此选项。  

-i url (输入)  

输入文件的 URL。  

-y (全局)  

在不询问的情况下覆盖输出文件。  

-n (全局)  

不覆盖输出文件，如果指定的输出文件已经存在，则立即退出。  

-stream_loop number (输入)
设置输入流循环的次数。循环次数为 0 表示不循环，循环次数为 -1 表示无限循环。  

-recast_media (全局)  

允许强制使用与解复用器检测或指定的媒体类型不同的解码器。对于作为数据流复用的媒体数据解码很有用。  

-c[:stream_specifier] codec (输入/输出，按流)  

-codec[:stream_specifier] codec (输入/输出，按流)  

选择一个编码器（在输出文件之前使用）或解码器（在输入文件之前使用）用于一个或多个流。codec 是解码器/编码器的名称，或者是一个特殊的值 copy（仅用于输出），表示该流不会被重新编码。  

例如：  

ffmpeg -i INPUT -map 0 -c:v libx264 -c:a copy OUTPUT  

将对所有视频流使用 libx264 进行编码，并复制所有音频流。  

对于每个流，最后匹配的 c 选项将被应用，因此：  

ffmpeg -i INPUT -map 0 -c copy -c:v:1 libx264 -c:a:137 libvorbis OUTPUT  

将复制所有流，除了第二个视频流，它将使用 libx264 进行编码，以及第 138 个音频流，它将使用 libvorbis 进行编码。  

-t duration (输入/输出)  

当作为输入选项使用（在 -i 之前）时，限制从输入文件中读取的数据持续时间。  

当作为输出选项使用（在输出 URL 之前）时，在其持续时间达到 duration 后停止写入输出。  

duration 必须是一个时间持续时间的规范，详情请参阅 ffmpeg-utils(1) 手册中的时间持续时间部分。  

-to 和 -t 是互斥的，且 -t 优先。  

-to position (输入/输出)  

在 position 时停止写入输出或读取输入。position 必须是一个时间持续时间的规范，详情请参阅 ffmpeg-utils(1) 手册中的时间持续时间部分。  

-to 和 -t 是互斥的，且 -t 优先。  

-fs limit_size (输出)  

设置文件大小限制，以字节为单位表示。在超过限制后，不会再写入任何字节块。输出文件的大小会略大于请求的文件大小。  

-ss position (输入/输出)  

当作为输入选项使用（在 -i 之前）时，在输入文件中定位到 position。请注意，在大多数格式中，无法精确地定位，因此 ffmpeg 会定位到 position 之前的最近一个定位点。当进行转码且启用了 -accurate_seek（默认情况下启用）时，定位点与 position 之间的额外部分将被解码并丢弃。当进行流复制或使用了 -noaccurate_seek 时，该部分将被保留。
当作为输出选项使用（在输出 URL 之前）时，解码但丢弃输入，直到时间戳达到 position。
position 必须是一个时间持续时间的规范，详情请参阅 ffmpeg-utils(1) 手册中的时间持续时间部分。  

-sseof position (输入)  

与 -ss 选项类似，但相对于 “文件末尾”。也就是说，负值表示文件中的早期位置，0 表示文件末尾。  

-isync input_index (输入)  

将一个输入指定为同步源。  

这将计算目标输入和参考输入的起始时间差，并将目标文件的时间戳按该差值进行偏移。为了获得预期的结果，两个输入的时间戳应源自同一时钟源。如果设置了 copyts，则必须同时设置 start_at_zero。如果任一输入没有起始时间戳，则不会进行同步调整。  

可接受的值是指向有效的 ffmpeg 输入索引的值。如果同步参考是目标索引本身或 -1，则不会对目标时间戳进行调整。同步参考不能自身同步到其他输入。  

默认值为 -1。  

-itsoffset offset (输入)  

设置输入时间偏移。  

offset 必须是一个时间持续时间的规范，详情请参阅 ffmpeg-utils(1) 手册中的时间持续时间部分。  

该偏移量将被添加到输入文件的时间戳中。指定正值偏移量意味着相应的流将被延迟指定的时间持续长度。  

-itsscale scale (输入，按流)  

重新缩放输入时间戳。scale 应该是一个浮点数。  

-timestamp date (输出)  

在容器中设置录制时间戳。  

date 必须是一个日期规范，详情请参阅 ffmpeg-utils(1) 手册中的日期部分。  

-metadata[:metadata_specifier] key=value (输出，按元数据)  

设置一个元数据键值对。  

可以提供一个可选的 metadata_specifier 来在流、章节或程序上设置元数据。详情请参阅 -map_metadata 文档。  

此选项会覆盖使用 -map_metadata 设置的元数据。也可以通过使用空值来删除元数据。  

例如，设置输出文件的标题：  

ffmpeg -i in.avi -metadata title="my title" out.flv  

设置第一个音频流的语言：  

ffmpeg -i INPUT -metadata:s:a:0 language=eng OUTPUT  

-disposition[:stream_specifier] value (输出，按流)  

为流设置处置标志。  

默认值：默认情况下，所有处置标志都会从输入流复制过来，除非此选项适用的输出流是由复杂的过滤图提供的 - 在这种情况下，默认情况下不会设置任何处置标志。  

value 是一系列用 “+” 或 “-” 分隔的处置标志。以 “+” 为前缀会添加指定的处置标志，以 “-” 为前缀则会移除它。如果第一个标志也以 “+” 或 “-” 为前缀，则最终的处置标志是默认值更新为 value。如果第一个标志没有前缀，则最终的处置标志是 value。也可以通过将其设置为 0 来清除处置标志。  

如果未为输出文件指定任何 -disposition 选项，ffmpeg 将自动在每个类型的第一个流上设置 “default” 处置标志，当输出文件中有多个这种类型的流且没有流已被标记为默认流时。
-dispositions 选项列出了已知的处置标志。  

例如，将第二个音频流设置为默认流：  

ffmpeg -i in.mkv -c copy -disposition:a:1 default out.mkv  

将第二个字幕流设置为默认流，并从第一个字幕流移除默认处置标志：  

ffmpeg -i in.mkv -c copy -disposition:s:0 0 -disposition:s:1 default out.mkv  

添加嵌入式封面/缩略图：  

ffmpeg -i in.mp4 -i IMAGE -map 0 -map 1 -c copy -c:v:1 png -disposition:v:1 attached_pic out.mp4  

为第一个音频流添加 “original” 处置标志并移除 “comment” 处置标志，同时不移除其他处置标志：  

ffmpeg -i in.mkv -c copy -disposition:a:0 +original-comment out.mkv  

为第一个音频流移除 “original” 处置标志并添加 “comment” 处置标志，同时不移除其他处置标志：  

ffmpeg -i in.mkv -c copy -disposition:a:0 -original+comment out.mkv  

仅在第一个音频流上设置 “original” 和 “comment” 处置标志（并移除其他处置标志）：  

ffmpeg -i in.mkv -c copy -disposition:a:0 original+comment out.mkv  

从第一个音频流移除所有处置标志：  

ffmpeg -i in.mkv -c copy -disposition:a:0 0 out.mkv  

并非所有复用器都支持嵌入式缩略图，而那些支持的复用器也仅支持少数几种格式，如 JPEG 或 PNG。  

-program [title=title:][program_num=program_num:]st=stream[:st=stream...] (输出)  

创建一个具有指定标题、program_num 并添加指定流的程序。  

-stream_group [map=input_file_id=stream_group][type=type:]st=stream[:st=stream][:stg=stream_group][:id=stream_group_id...] (输出)  

创建一个指定类型的 stream_group_id 的流组，或者通过映射输入组，添加指定的流和/或之前定义的流组。  

type 可以是以下之一：  

iamf_audio_element  

将属于同一 IAMF 音频元素的流分组  

对于这种组类型，有以下可用选项：  

audio_element_type  

音频元素类型。支持以下值：  

channel  

可扩展的声道音频表示  

scene  

环境声表示  

demixing  

用于重建可扩展的声道音频表示的解混信息。此选项必须与其余选项用 “,” 分隔，并接受以下 key=value 选项：  

parameter_id  

帧中的参数块可能引用的标识符


## 5.5 视频选项
-vframes number (输出)  

设置输出的视频帧数。这是一个过时的别名，用于替代 -frames:v，你应该使用后者。  

-r[:stream_specifier] fps (输入/输出，按流)  

设置帧率（Hz 值、分数或缩写）。  

作为输入选项时，忽略文件中存储的任何时间戳，而是假设帧率为 fps 来生成时间戳。这与用于某些输入格式（如 image2 或 v4l2）的 -framerate 选项不同（在 FFmpeg 的旧版本中曾相同）。如果不确定，请使用 -framerate 而不是输入选项 -r。  

作为输出选项时：  

视频编码：在编码之前复制或丢弃帧，以实现恒定的输出帧率 fps。  

视频流复制：向复用器表明 fps 是流的帧率。在这种情况下，不会丢弃或复制任何数据。如果 fps 与根据数据包时间戳确定的实际流帧率不匹配，则可能会产生无效文件。请参阅 setts 比特流过滤器。  

-fpsmax[:stream_specifier] fps (输出，按流)  

设置最大帧率（Hz 值、分数或缩写）。  

当输出帧率自动设置且高于此值时，限制输出帧率。在批量处理或输入帧率被错误检测为非常高时很有用。它不能与 -r 同时设置。在流复制期间会被忽略。  

-s[:stream_specifier] size (输入/输出，按流)  

设置帧大小。  

作为输入选项时，这是某些解复用器识别的 video_size 私有选项的快捷方式，这些解复用器的帧大小要么未存储在文件中，要么是可配置的（例如，原始视频或视频采集器）。  

作为输出选项时，这会在相应的过滤图的末尾插入 scale 视频过滤器。请直接使用 scale 过滤器将其插入到开头或其他位置。  

格式为 “wxh”（默认值与源相同）。  

-aspect[:stream_specifier] aspect (输出，按流)  

设置视频显示的宽高比。  

aspect 可以是一个浮点数字符串，或者是一个 num:den 形式的字符串，其中 num 和 den 分别是宽高比的分子和分母。例如，“4:3”、“16:9”、“1.3333” 和 “1.7777” 都是有效的参数值。  

如果与 -vcodec copy 一起使用，它将影响存储在容器级别的宽高比，但不会影响存储在编码帧中的宽高比（如果存在）。  

-display_rotation[:stream_specifier] rotation (输入，按流)  

设置视频旋转元数据。  

rotation 是一个十进制数字，指定在显示之前视频应逆时针旋转的度数。  

此选项将覆盖文件中存储的旋转/显示变换元数据（如果存在）。当视频正在转码（而不是复制）且启用了 -autorotate 时，视频将在过滤阶段进行旋转。否则，如果复用器支持，元数据将被写入输出文件。  

如果给出了 -display_hflip 和/或 -display_vflip 选项，则它们将在本选项指定的旋转之后应用。  

-display_hflip[:stream_specifier] (输入，按流)  

设置在显示时图像是否应水平翻转。  

请参阅 -display_rotation 选项以了解更多详细信息。  

-display_vflip[:stream_specifier] (输入，按流)  

设置在显示时图像是否应垂直翻转。  

请参阅 -display_rotation 选项以了解更多详细信息。  

-vn (输入/输出)  

作为输入选项时，阻止文件中的所有视频流被过滤或自动选择或映射到任何输出。请参阅 -discard 选项以单独禁用流。  

作为输出选项时，禁用视频录制，即自动选择或映射任何视频流。对于完全手动控制，请参阅 -map 选项。  

-vcodec codec (输出)  

设置视频编解码器。这是 -codec:v 的别名。  

-pass[:stream_specifier] n (输出，按流)  

选择通过次数（1 或 2）。它用于进行两遍视频编码。在第一遍中，视频的统计数据被记录到一个日志文件中（请参阅 -passlogfile 选项），在第二遍中，使用该日志文件以精确请求的比特率生成视频。在第一遍中，你可能只需要停用音频并将输出设置为 null，以下是 Windows 和 Unix 的示例：  

ffmpeg -i foo.mov -c:v libxvid -pass 1 -an -f rawvideo -y NUL  

ffmpeg -i foo.mov -c:v libxvid -pass 1 -an -f rawvideo -y /dev/null  

-passlogfile[:stream_specifier] prefix (输出，按流)  

将两遍日志文件名前缀设置为 prefix，默认文件名前缀为 “ffmpeg2pass”。完整的文件名将是 PREFIX-N.log，其中 N 是特定于输出流的数字。  

-vf filtergraph (输出)  

创建由 filtergraph 指定的过滤图，并用它来过滤流。  

这是 -filter:v 的别名，请参阅 -filter 选项。  

-autorotate  

根据文件元数据自动旋转视频。默认启用，使用 -noautorotate 禁用。  

-autoscale  

根据第一帧的分辨率自动缩放视频。默认启用，使用 -noautoscale 禁用。当禁用 autoscale 时，过滤图的所有输出帧可能不会具有相同的分辨率，并且可能不适用于某些编码器/复用器。因此，除非你确实知道自己在做什么，否则不建议禁用它。自行承担禁用 autoscale 的风险  

## 5.6 高级视频选项
-pix_fmt[:stream_specifier] format (输入/输出，按流)  

设置像素格式。使用 -pix_fmts 来显示所有支持的像素格式。如果选定的像素格式无法被选择，ffmpeg 将会打印一个警告并选择编码器支持的最佳像素格式。如果 pix_fmt 前缀为一个 +，ffmpeg 将会在无法选择请求的像素格式时退出，并且在过滤图中禁用自动转换。如果 pix_fmt 是一个单独的 +，ffmpeg 将选择与输入（或图输出）相同的像素格式，并禁用自动转换。  

-sws_flags flags (输入/输出)  

为 libswscale 库设置默认标志。这些标志将被自动插入的 scale 过滤器以及简单过滤图中的过滤器使用，除非在过滤图定义中被覆盖。  

请参阅 ffmpeg-scaler 手册以获取缩放器选项的列表。  

-rc_override[:stream_specifier] override (输出，按流)  

特定间隔的速率控制覆盖，格式为 “int,int,int” 列表，以斜杠分隔。前两个值是开始和结束的帧号，最后一个值是如果为正则使用的量化器，或者如果为负则是质量因子。  

-vstats  

将视频编码统计信息转储到 vstats_HHMMSS.log。请参阅 vstats 文件格式部分以获取格式描述。  

-vstats_file file  

将视频编码统计信息转储到文件。请参阅 vstats 文件格式部分以获取格式描述。  

-vstats_version file  

指定要使用的 vstats 格式版本。默认值为 2。请参阅 vstats 文件格式部分以获取格式描述。  

-vtag fourcc/tag (输出)  

强制视频标签/fourcc。这是 -tag:v 的别名。  

-force_key_frames[:stream_specifier] time[,time...] (输出，按流)  

-force_key_frames[:stream_specifier] expr:expr (输出，按流)  

-force_key_frames[:stream_specifier] source (输出，按流)  

force_key_frames 可以接受以下形式的参数：  

time[,time...]  

如果参数由时间戳组成，ffmpeg 将会把指定的时间四舍五入到最接近的输出时间戳（根据编码器时间基准），并在第一个时间戳等于或大于计算出的时间戳的帧上强制一个关键帧。请注意，如果编码器时间基准太粗糙，那么关键帧可能会被强制在时间戳低于指定时间的帧上。默认的编码器时间基准是输出帧率的倒数，但可以通过 -enc_time_base 来设置其他值。
如果其中一个时间是 “chapters[delta]”，它将被扩展为文件中所有章节的开始时间，偏移量为 delta，以秒为单位的时间表示。这个选项可以用来确保在输出文件的章节标记或其他指定位置有一个寻址点。  

例如，要在 5 分钟时插入一个关键帧，并且在每个章节开始前 0.1 秒插入关键帧：  

-force_key_frames 0:05:00,chapters-0.1  

expr:expr  

如果参数以前缀 expr: 开头，字符串 expr 将被当作表达式进行解释，并且对每一帧进行评估。如果评估结果非零，则会强制一个关键帧。  

expr 中的表达式可以包含以下常量：  

n  

当前正在处理的帧的编号，从 0 开始  

n_forced  

强制帧的数量  

prev_forced_n  

上一个强制帧的编号，如果没有强制过关键帧，则为 NAN  

prev_forced_t  

上一个强制帧的时间，如果没有强制过关键帧，则为 NAN  

t  

当前正在处理的帧的时间  

例如，要每 5 秒强制一个关键帧，可以指定：  

-force_key_frames expr:gte(t,n_forced*5)  

要在上一个强制帧的时间后 5 秒强制一个关键帧，从第 13 秒开始：  

-force_key_frames expr:if(isnan(prev_forced_t),gte(t,13),gte(t,prev_forced_t+5))  

source  

如果参数是 source，ffmpeg 将会在当前正在编码的帧在其源中标记为关键帧时强制一个关键帧。如果这个特定的源帧必须被丢弃，则强制下一个可用的帧成为关键帧。  

请注意，强制太多的关键帧对于某些编码器的前瞻算法是非常有害的：使用固定 GOP 选项或类似的选项会更有效。  

-apply_cropping[:stream_specifier] source (输入，按流)  

根据文件元数据在解码后自动裁剪视频。默认值为 all。  

none (0)  

不应用任何裁剪元数据。  

all (1)  

应用编解码器和容器级别的裁剪。这是默认模式。  

codec (2)  

应用编解码器级别的裁剪。  

container (3)  

应用容器级别的裁剪。  

-copyinkf[:stream_specifier] (输出，按流)  
 
在进行流复制时，也复制在开头发现的非关键帧。  

-init_hw_device type[=name][:device[,key=value...]]  

初始化一个名为 name 的新硬件设备，类型为 type，使用给定的设备参数。如果没有指定名称，它将获得一个默认名称，形式为 “type%d”。  

device 的含义以及以下参数的含义取决于设备类型：  

cuda  

device 是 CUDA 设备的编号。  

以下选项被识别：  

primary_ctx  

如果设置为 1，则使用主设备上下文而不是创建一个新的上下文。  

示例：
-init_hw_device cuda:1  

选择系统中的第二个设备。  

-init_hw_device cuda:0,primary_ctx=1  

选择第一个设备并使用主设备上下文。  

dxva2  

device 是 Direct3D 9 显示适配器的编号。  

d3d11va  

device 是 Direct3D 11 显示适配器的编号。如果没有指定，它将尝试使用默认的 Direct3D 11 显示适配器，或者第一个硬件 VendorId 由 ‘vendor_id’ 指定的 Direct3D 11 显示适配器。  

示例：  

-init_hw_device d3d11va  

在默认的 Direct3D 11 显示适配器上创建一个 d3d11va 设备。  

-init_hw_device d3d11va:1  

在由索引 1 指定的 Direct3D 11 显示适配器上创建一个 d3d11va 设备。  

-init_hw_device d3d11va:,vendor_id=0x8086  

在第一个硬件 VendorId 为 0x8086 的 Direct3D 11 显示适配器上创建一个 d3d11va 设备。  

vaapi  

device 可以是一个 X11 显示名称、一个 DRM 渲染节点或一个 DirectX 适配器索引。如果没有指定，它将尝试打开默认的 X11 显示（$DISPLAY），然后是第一个 DRM 渲染节点（/dev/dri/renderD128），或者在 Windows 上的默认 DirectX 适配器。  

以下选项被识别：  

kernel_driver  

当未指定 device 时，使用此选项来指定与所需设备相关联的内核驱动程序的名称。只有在启用了硬件加速方法 drm 和 vaapi 时，此选项才可用。  

vendor_id  

当未指定 device 和 kernel_driver 时，使用此选项来指定与所需设备相关联的供应商 ID。只有在启用了硬件加速方法 drm 和 vaapi 并且未指定 kernel_driver 时，此选项才可用。  

示例：  

-init_hw_device vaapi  

在默认设备上创建一个 vaapi 设备。  

-init_hw_device vaapi:/dev/dri/renderD129  

在 DRM 渲染节点 /dev/dri/renderD129 上创建一个 vaapi 设备。  

-init_hw_device vaapi:1  

在 DirectX 适配器 1 上创建一个 vaapi 设备。  

-init_hw_device vaapi:,kernel_driver=i915  

在与内核驱动程序 ‘i915’ 相关联的设备上创建一个 vaapi 设备。  

-init_hw_device vaapi:,vendor_id=0x8086  

在与供应商 ID ‘0x8086’ 相关联的设备上创建一个 vaapi 设备。  

vdpau  

device 是一个 X11 显示名称。如果没有指定，它将尝试打开默认的 X11 显示（$DISPLAY）。  

qsv  

device 选择 ‘MFX_IMPL_*’ 中的一个值。允许的值有：  

auto  

sw  

hw  

auto_any  

hw_any  

hw2  

hw3  

hw4  

如果未指定，则使用 ‘auto_any’。（注意，通过创建平台适当的子设备（‘dxva2’ 或 ‘d3d11va’ 或 ‘vaapi’），然后从该设备派生 QSV 设备，可能更容易实现 QSV 的期望结果。）  

以下选项被识别：  

child_device
指定 Linux 上的 DRM 渲染节点或 Windows 上的 DirectX 适配器。  

child_device_type  

选择平台适当的子设备类型。在 Windows 上，如果在配置时指定了 --enable-libvpl，则默认子设备类型为 ‘d3d11va’；如果在配置时指定了 --enable-libmfx，则默认子  



























