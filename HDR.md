# 基础知识

位深度 BitDepth，PCM一般采用16
动态范围DynamicRange = 20 Log10(A/A_FS) ， 16BD音频的幅度范围为[0, 65535]，对应的动态范围为(-96DBFS，0]
现实世界的动态范围大约是(0,190db)，对应声压范围为(20*10^-6Pa, 2000Pa)，BD=32

# 基础逻辑
https://www.audiokinetic.com/zh/library/edge/?source=Help&id=understanding_hdr
根据当前最响声音计算HDR窗口（窗口范围=输出设备的动态范围，约-96DB），然后将窗口映射到[-96, 0]，低于窗口最小响度的声音不可听见。
动态调节时，AttackTime=0，ReleaseTime大于0


# Wwise参数
## Threshold
用于定义音频信号在HDR处理中的响亮和安静部分。
当出现超出Threshold的声音时，调整HDR滑动窗口对齐最大响度，窗口以外的声音不被听到。
Threshold以内响度的最大音量：0 - Threhold + OriginalVolume

## Ratio
输入信号超出阈值时，输出信号的变化程度。
用于保持相对动态范围的同时，恢复一些绝对动态范围。
问题：会导致出现超出HDR Threshold的头部空间，需要小心失真。

Ballistics
Attack:：瞬时
Release Time + Release Mode：自选
Amplitude Envelope

不开启：根据一个音频的最大响度计算HDR窗口；开启：更细致，根据包络计算窗口。保存在sound的metadata中，Runtime时据此计算HDR窗口。
应用场景：动态范围大的声音，比如枪声，爆炸声等（-96,0）
Sensitivity：包络精度，越大越耗。每个sound根据其形状应该是需要不一样的精度，用在项目中时建议精度选择能够包裹住样本的最小数值。
Active Range：声音峰值开始的分贝范围。还是针对动态范围大的声音，可将HDR窗口限制在响度大的部分。



Wwise实践
注意事项
响度最大的声音会按照其峰值缩放，但不会收其Envelope的影响
使用Envelope时，输入声音之间的电平差不会被严格保留
HDR窗口大范围移动时，会失去真实感。需要小心处理响度高于Threshold的音频，仔细设置电平和包络线，以便在混音中留出空间。
只对动态范围大的声音启用Envelop，降低消耗；并且尽量使用点数较少的简单包络线（越少越好）
Voice Pipeline

HDR系统计算时，采用不是样本的幅度，而是逻辑音量，Voice Volume = Actor-Mixer Hierarchy, control busses of the Master-Mixer Hierarchy, actions, RTPC and distance attenuation

Make-Up Gain & Source Normalization：独立于HDR系统

Make-Up Gain：调整上限，本来超出Threshold的声音最终都以相同的电平输出，但是Make-Up Gain能够超出该上限。用例：响度极高的声音，如1P枪声。

Attenuation

如果一个3D样本在衰减曲线作用下，会在近距离出现超出Threshold的音量，那么在这段距离内，输出的响度都等于Threhold。

这段距离内，衰减曲线其实是用来Duck掉低响度声音，而非调整输出响度。

方案：
















GPT参考案

2 设置Threshold（阈值）
动态范围管理：对关键音效设置较低的阈值（例如，-24 dBFS），确保它们在任何情况下都能被清晰地听到。
背景音效阈值：对背景音效设置稍高的阈值（例如，-18 dBFS），以便在混音中保持其适当的响度而不干扰关键音效。

3. 设置Ratio（比率）
关键音效比率：使用较低的压缩比率（例如，2:1到3:1），以维持关键音效的自然动态，同时确保它们不会被其他音效掩盖。

背景音效比率：使用稍高的比率（例如，3:1到4:1），以确保背景音效在激烈的游戏场景中不会分散玩家注意力。


4. 实时处理与响应
动态调整：根据游戏场景动态调整音效的阈值和比率。例如，在激烈战斗场景中，可能需要降低背景音效的响度。


5. 头部空间与失真管理
头部空间：确保音频信号有足够的头部空间，避免在高峰时段信号过载。
失真控制：通过适当的限制和压缩，防止信号失真，同时保持音效的清晰度。




消耗