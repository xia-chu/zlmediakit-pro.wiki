简体中文 | [English](https://github.com/xia-chu/zlmediakit-pro/wiki/AI-Inference-Introduction_en)

## 功能介绍
- 支持yolo推理插件，支持人员、车辆等目标AI识别，支持目标跟踪，支持多边形布防，支持ocr，支持c++/python插件快速混合开发。
- 支持tensorRT 全cuda加速推理。
- 支持onnxruntime(cpu/gpu) 推理。
- python插件支持调用c++接口操作流媒体与绘制当前视频画面。

目前该功能通过视频处理插件实现，编译和依赖环境复杂，暂只支持合作定制开发。

## 目标识别
![Kapture 2025-11-03 at 21 34 35](https://github.com/user-attachments/assets/c90197ba-32e9-46be-b6b8-c3ef0cfb2f12)

## 目标跟踪
![Kapture 2025-11-05 at 19 22 17](https://github.com/user-attachments/assets/51b76a97-0c16-4b43-8489-43b4a019fd83)

## ocr识别
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/177220f7-8ec4-4962-a622-3221575f1005" />

## 极低延时
![Kapture 2025-11-06 at 10 47 43](https://github.com/user-attachments/assets/1cb2d400-91bf-448e-a3e0-9beb0c1c2a33)


## 支持的python api:
以下绘制接口都支持cuda加速，直接显存操作
```python
# 绘制半透明多边形填充区域
py_loader.plugin_loader.fillPoly(context, 0x8FFFFFFF, star_points)
# 绘制多边形
py_loader.plugin_loader.polylines(context, 0x00FF0000, 1, star_points)
# 绘制文字
py_loader.plugin_loader.draw_text(context, "ZLMediaKit pro AI演示", 48, 40, 2, 0x00FF0000, 0x00FFFFFF)
# 指定区域马赛克
py_loader.plugin_loader.draw_mosaic(context, bbox[0], bbox[1], bbox[2] - bbox[0] , bbox[3] - bbox[1], 10)
# 指定区域截图
py_loader.plugin_loader.crop_image(context, bbox[0], bbox[1], bbox[2] - bbox[0] , bbox[3] - bbox[1], 0)
# 录制事件视频
py_loader.plugin_loader.start_record(context, "/path/to/out.mp4", 5000, 5000)
# 绘制矩形
py_loader.plugin_loader.draw_rect(context, 300, 300, 500, 500, 0x00FF0000, 5)
# 获取指定区域的目标
py_loader.plugin_loader.get_detections(context, [])
# 更新目标信息
py_loader.plugin_loader.update_detections(context, detections)
# 获取当前视频相关元数据
py_loader.plugin_loader.get_meta(context, "height")
# 发送sei信息
py_loader.plugin_loader.send_sei(context, "sei data from python plugin sei data from python plugin sei data from python plugin")
# ... 其他接口不一一举例
```

## 详细文档
- [Windows ai推理](https://github.com/xia-chu/zlmediakit-pro/wiki/Windows-onnx-ai%E6%8E%A8%E7%90%86)
- [Linux tensorRT11.8 ai推理](https://github.com/xia-chu/zlmediakit-pro/wiki/Linux-tensorRT11.8%E6%8E%A8%E7%90%86%E6%95%99%E7%A8%8B)
- [Linux tensorRT12.9 ai推理](https://github.com/xia-chu/zlmediakit-pro/wiki/Linux-tensorRT12.9%E6%8E%A8%E7%90%86%E6%95%99%E7%A8%8B)
- [http接口文档](https://github.com/xia-chu/zlmediakit-pro/wiki/AI%E6%8E%A8%E7%90%86http%E6%8E%A5%E5%8F%A3%E6%96%87%E6%A1%A3)

