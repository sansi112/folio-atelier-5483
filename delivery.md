# Folio · 平板电脑使用演示
先看 07_output/Folio_v1.0.mp4 和 08_preview/Contact.jpg。试片是中间一镜，初版是完整低码率审片，均不另计时长。

抓取发生在总帧 149，松手在 320。SH02 第 149 帧落笔，总帧 525 结束勾线，574 显示 SAVED。选中 CTRL | Folio，在姿态模式查看 Carry 的复制变换约束及 Stylus 位移曲线。

请在 Blender 4.5.3 LTS 打开 01_project 中的独立镜头。每镜本地帧 1–240，输出至相对目录 04_render 对应镜号。按数字键盘 0 进入相机，空格播放。完整还原后打开 05_edit/Master.blend 复核 720 帧相对路径剪辑。工程使用 Cycles，原机为 RTX 3050 Laptop GPU。其他硬件请按设备选择渲染后端。舞台采用图形化材质，利用表面法线与视角控制轮廓高光和明暗。

08_preview/Checks 中的同帧核对图按原图、复渲、成片排列。Edit_test.jpg 对比副本改材质、相机关键帧及重烘后的画面与重开原件后的画面。逐镜文件和时间码见 shotlist.csv。
