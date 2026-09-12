[简体中文](https://github.com/xia-chu/zlmediakit-pro/wiki/AI%E6%8E%A8%E7%90%86%E5%8A%9F%E8%83%BD%E4%BB%8B%E7%BB%8D) | English

## Features
- YOLO inference plugin with person/vehicle and other object recognition, object tracking, polygon arming zones, OCR, and rapid C++/Python hybrid plugin development.
- TensorRT full-CUDA-accelerated inference.
- ONNXRuntime (CPU/GPU) inference.
- Python plugins can call C++ APIs to operate media streams and draw on the current video frame.

This feature is currently delivered as a video-processing plugin. Compilation and the dependency environment are complex, so it is only offered through cooperative custom development for now.

## Object Detection
![Kapture 2025-11-03 at 21 34 35](https://github.com/user-attachments/assets/c90197ba-32e9-46be-b6b8-c3ef0cfb2f12)

## Object Tracking
![Kapture 2025-11-05 at 19 22 17](https://github.com/user-attachments/assets/51b76a97-0c16-4b43-8489-43b4a019fd83)

## OCR Recognition
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/177220f7-8ec4-4962-a622-3221575f1005" />

## Ultra-Low Latency
![Kapture 2025-11-06 at 10 47 43](https://github.com/user-attachments/assets/1cb2d400-91bf-448e-a3e0-9beb0c1c2a33)


## Supported Python APIs
All drawing APIs below are CUDA-accelerated and operate directly on VRAM.
```python
# Draw a semi-transparent filled polygon
py_loader.plugin_loader.fillPoly(context, 0x8FFFFFFF, star_points)
# Draw a polygon outline
py_loader.plugin_loader.polylines(context, 0x00FF0000, 1, star_points)
# Draw text
py_loader.plugin_loader.draw_text(context, "ZLMediaKit pro AI demo", 48, 40, 2, 0x00FF0000, 0x00FFFFFF)
# Mosaic a specific region
py_loader.plugin_loader.draw_mosaic(context, bbox[0], bbox[1], bbox[2] - bbox[0] , bbox[3] - bbox[1], 10)
# Snapshot a specific region
py_loader.plugin_loader.crop_image(context, bbox[0], bbox[1], bbox[2] - bbox[0] , bbox[3] - bbox[1], 0)
# Record an event video
py_loader.plugin_loader.start_record(context, "/path/to/out.mp4", 5000, 5000)
# Draw a rectangle
py_loader.plugin_loader.draw_rect(context, 300, 300, 500, 500, 0x00FF0000, 5)
# Get detections within a specific region
py_loader.plugin_loader.get_detections(context, [])
# Update detection information
py_loader.plugin_loader.update_detections(context, detections)
# Get metadata of the current video
py_loader.plugin_loader.get_meta(context, "height")
# Send SEI data
py_loader.plugin_loader.send_sei(context, "sei data from python plugin sei data from python plugin sei data from python plugin")
# ... other APIs are not enumerated here
```

## Detailed Documentation
- [Windows AI Inference](https://github.com/xia-chu/zlmediakit-pro/wiki/Windows-onnx-ai-inference_en)
- [Linux TensorRT 11.8 AI Inference](https://github.com/xia-chu/zlmediakit-pro/wiki/Linux-tensorRT11.8-Inference-Tutorial_en)
- [Linux TensorRT 12.9 AI Inference](https://github.com/xia-chu/zlmediakit-pro/wiki/Linux-tensorRT12.9-Inference-Tutorial_en)
- [HTTP API Documentation](https://github.com/xia-chu/zlmediakit-pro/wiki/AI-Inference-HTTP-API_en)
