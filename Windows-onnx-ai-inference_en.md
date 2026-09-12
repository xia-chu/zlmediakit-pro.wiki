[简体中文](https://github.com/xia-chu/zlmediakit-pro/wiki/Windows-onnx-ai%E6%8E%A8%E7%90%86) | English

## Download the Windows onnx Build
- 1. Open the tags list [web page](https://github.com/xia-chu/zlmediakit-pro/tags) in your browser.
- 2. Locate the Windows onnx build and click it:
<img width="500" alt="image" src="https://github.com/user-attachments/assets/e95d4b19-dd6b-4387-b57b-785d99305c67" />

- 3. Download the package:
<img width="500" alt="image" src="https://github.com/user-attachments/assets/b6c2aea1-2d7f-423e-ad7c-a819ee6947de" />

- 4. Extract to any directory (avoid Chinese characters or spaces in the path):
<img width="500" alt="image" src="https://github.com/user-attachments/assets/a530ed69-c1cc-4b54-aace-0ea97083b7d4" />


## Install Python 3.14
- 1. Download [Python 3.14](https://www.python.org/ftp/python/3.14.0/python-3.14.0-amd64.exe).
- 2. Double-click to install Python 3.14.
- 3. Locate the Python 3.14 installation path:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/a0f5df13-03cc-46b2-ade5-51063f461a57" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/11e24599-13c8-47f6-b9aa-32e876963ce1" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/b4ca3f02-c774-428d-a8f3-2bc615f615fa" />

- 4. Set the PATH environment variable:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/923403bf-164c-452c-82f8-0ae56c142b46" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/5857a90a-84bb-4e75-89b8-c16872e5e314" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/d6656cd8-d103-4556-9c33-b9943e15898a" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/6035312c-deb7-43f7-9f08-5b7fac9b946a" />

## Install CUDA and cuDNN
> Choose the CUDA version that matches your system.
- Download and install [CUDA](https://developer.nvidia.com/cuda-downloads).
- Download and install [cuDNN](https://developer.nvidia.com/cudnn-downloads).

## Copy the cuDNN DLLs into the zlm Extraction Directory
> Pick the cuDNN subdirectory that matches your CUDA version. If the cuDNN DLLs are not copied successfully, inference will fall back to CPU mode.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/79b5d28e-ea3d-475d-85da-a09740cfb6c4" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/4f8455d0-9ad9-4e73-88b0-5800eaf742b4" />

## Run zlm pro
- Hold the Shift key and right-click:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/72fd794a-a305-40c2-a9d5-2187737acc96" />

- Launch zlm pro:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/4adb8a15-4164-465b-b394-d8f022d5146c" />

## Test AI Inference
- Start pushing via WebRTC:

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/160dcf86-8900-4c81-abd9-de3316b55890" />

- Preview the AI-processed stream via WebRTC:

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/4e4cd526-b288-4fa0-aa5a-babdd594f3b5" />

## Python Secondary Development and Hot Reload
> Users can modify and save the Python file to test real-time hot-reload behavior.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/08d66363-edfd-4aba-9819-4d1b603b3448" />


## Python Plugin Interface Contract
```python
class PluginInstance:
    # Initialize the plugin. When context is None this is warm-up mode; otherwise it is real runtime.
    def __init__(self, context):
        pass

    # Callback after AI inference. pts is the frame timestamp in milliseconds; context is the per-frame context.
    def run(self, context, pts):
        pass

    # Plugin destruction callback
    def destory(self):
        pass

# Return the created Python plugin instance
def create_plugin(context):
    return PluginInstance(context)
```

## Python APIs Provided by zlm pro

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
# Record an event video; can be written directly to s3 cloud storage
py_loader.plugin_loader.start_record(context, "/path/to/out.mp4", 5000, 5000)
# Draw a rectangle
py_loader.plugin_loader.draw_rect(context, 300, 300, 500, 500, 0x00FF0000, 5)
# Get detections within a specific region
py_loader.plugin_loader.get_detections(context, [])
# Update detection information
py_loader.plugin_loader.update_detections(context, detections)
# Get metadata of the current video and configuration metadata of this task
py_loader.plugin_loader.get_meta(context, "height")
# Send SEI data
py_loader.plugin_loader.send_sei(context, "sei data from python plugin sei data from python plugin sei data from python plugin")
# Save the current frame as a snapshot file
py_loader.plugin_loader.save_snap(context, draw_snap: bool, paint_txt: bool)

# ... other APIs are not enumerated here
```

## Currently Implemented Capabilities

- C++ layer
  - 1. Video decoding, filter pre-processing, AI inference followed by re-encoding, or inference-only without re-encoding.
  - 2. YOLO inference acceleration with hardware-accelerated and CPU modes, object tracking, and (under CUDA) an all-VRAM pipeline that never touches system memory.
  - 3. Python plugin framework that exposes optimized (CUDA-accelerated) image-processing APIs to Python.

- Python layer
  - 1. Retrieve inference results, filter results by arming zone, modify results and push them back to the C++ layer to update the rendered video.
  - 2. Crop a video region to implement use cases such as license-plate OCR and face recognition.
  - 3. Rendering APIs including text, rectangles, semi-transparent polygon fills, polygon outlines, etc.
  - 4. C++ can pass extended configuration metadata through to Python for easy business extension.
  - 5. Video snapshot and retrospective event-video recording APIs.
  - 6. Sensitive-object mosaic API.
