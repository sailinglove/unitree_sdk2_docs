# 宇树机器狗Go2接口介绍

## 多媒体服务接口

### 视频服务接口

机器狗配备摄像头，可以通过OpenCV获取图像流数据。

视频帧率为15Hz。相机分辨率为1280*720，水平视角100度，垂直视角56度。

通过OpenCV获取视频拉流如下面代码所示：

```python
import cv2
gstreamer_str = "udpsrc address=230.1.1.1 port=1720 multicast-iface=eth0 ! application/x-rtp, media=video, encoding-name=H264 ! rtph264depay ! h264parse ! avdec_h264 ! videoconvert ! video/x-raw,width=1280,height=720,format=BGR ! appsink drop=1"
cap = cv2.VideoCapture(gstreamer_str, cv2.CAP_GSTREAMER)
while(cap.isOpened()):
    ret, frame = cap.read()
    if ret:
        cv2.imshow("Input via Gstreamer", frame)
        if cv2.waitKey(25) & 0xFF == ord('q'):
            break
    else:
        break
cap.release()
cv2.destroyAllWindows()
```

留意代码中第二行中`multicast-iface=eth0`，其中`eth0`为使用机器狗拓展坞计算机运行程序时的网络端口，其他配置注意因应情况调整。

### 音量灯光服务接口

#todo

## LiDAR 服务接口

#todo
