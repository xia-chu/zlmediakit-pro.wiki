[简体中文](https://github.com/xia-chu/zlmediakit-pro/wiki/S3%E4%BA%91%E5%AD%98%E5%82%A8%E5%8A%9F%E8%83%BD) | English

## Features
  - Direct in-memory stream writes to s3/minio cloud storage, eliminating the recording-file I/O bottleneck.
  - Download and on-demand playback of cloud-stored files directly through zlmediakit's built-in HTTP service.
  - Enumerate cloud-stored files and generate an HTTP menu web page.
  - Fully in-memory S3 read/write path — no disk involvement and no disk I/O bottleneck.
  - Record MP4/HLS to cloud storage; play MP4 back from cloud storage as rtsp/rtmp/flv/webrtc.
  - Cloud-storage read/write is supported for the vast majority of file types.

## Enabling the Feature
Enable via the config file:
```ini
[api]
# Download s3 cloud-storage files via the /index/api/downloadFile HTTP API. file_path
downloadRoot=s3://zlmediakit/www/

# s3 cloud-storage configuration
[awss3]
key=minioadmin
region=
secret=minioadmin
url=http://127.0.0.1:9000

[protocol]
# Write HLS into the www folder of the zlmediakit bucket on s3 cloud storage
hls_save_path=s3://zlmediakit/www/
# Write MP4 into the www folder of the zlmediakit bucket on cloud storage
mp4_save_path=s3://zlmediakit/www/
# Enable ts-hls
enable_hls=1
# Enable fmp4-hls
enable_hls_fmp4=1
# Enable MP4 recording
enable_mp4=1

[hls]
# Set HLS to recording mode
segNum=0
# One ts/fmp4 segment every 10 minutes
segDur=600

[http]
# Serve the HTTP root from the www folder of the zlmediakit bucket on s3 cloud storage
rootPath=s3://zlmediakit/www/
```

## HLS Write Test
- Publish or pull a stream so that zlmediakit registers any HLS stream.
- Check the log to confirm the write succeeded:
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/fbae4fba-15a1-49fd-8e89-c331ff72aef9" />

- Verify the write via the minio admin console:
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/0865265e-283e-4a52-8184-ed13891fb5ae" />

## HTTP Access to S3 Cloud Storage
Once the s3 cloud-storage path is set as the HTTP root, the experience matches that of a local disk — you can HTTP-download s3 cloud-storage files and browse the cloud-storage menu listing.
- HTTP file menu:
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/1afdcdb6-006b-4b82-9a81-bfddda086db5" />

- Files under `s3://zlmediakit/www/`:
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/ca2efe85-8814-4b96-9362-9c227aefc938" />

## HTTP Download or On-Demand Playback of S3 Files
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/47004b43-9be5-4396-8477-adcb6c91b5f4" />

## Using the `downloadFile` API to Download Cloud-Storage Files
<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/8b5a6f2c-6cc9-4c3c-af6f-583384bc8bc6" />
