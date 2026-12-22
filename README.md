# faceRecognize

> **C/S 架构的人脸考勤系统**：客户端 Qt 摄像头采集 + 人脸检测 + 编码发送；服务端 Qt TCP 接收 + SeetaFace2 识别 + SQLite 记录。
> 重点在 **Qt 跨线程 + 自定义帧协议 + 识别引擎集成 + 数据库业务闭环**，是一条完整的"客户端—服务器—数据库"链路。

**技术栈**：C++ · Qt 5（Widgets / Network / SQL / Thread） · OpenCV 4.5.2（采集、Haar 检测、JPG 编解码、Mat↔QImage） · SeetaFace2（FD/PD/FR 三模型） · SQLite（QSqlTableModel / QSqlQuery） · qmake

---

## 架构

```
┌──────────── FaceAttandence（客户端）────────────┐        ┌──────────── FaceServer（服务端）────────────┐
│ 100ms 定时器：VideoCapture.grab → resize 480×480 │        │ QTcpServer(9999) → MySocket(accept)          │
│ cvtColor 灰度 → Haar 检测人脸 → 画框              │        │ QDataStream >> quint64 size                  │
│ flag 计数：每 4~5 帧取一次原图 imencode(".jpg")   │  TCP   │ 若 bytesAvailable < size 则返回等待           │
│ QDataStream << quint64 size << QByteArray        ├───────▶│ 收到后 imdecode → QPixmap 显示                │
│ 断线检测：5s 定时器自动重连                        │        │ emit query(cv::Mat) ──▶ [识别线程] FaceModel  │
│ recvData：解析 JSON → 显示工号/姓名/部门/时间      │◀───────┤ SeetaFace2 Query(similarity>0.75) → faceId    │
│          → 加载人脸头像（圆形裁剪）                │  JSON  │ SQLite: employee 表按 faceId 查人           │
└──────────────────────────────────────────────────┘        │ attendance 表插入工号 → 回 JSON 给客户端       │
                                                            └─────────────────────────────────────────────┘
```

## 核心实现

### 1) 客户端：定时抓帧 + 检测 + 抽帧发送（`FaceAttandence/faceattandance.cpp`）

```cpp
startTimer(100);                                   // 100ms 一帧
cascade.load(".../haarcascade_frontalface_alt2.xml");
// timerEvent 中：
if (cap.grab()) cap.read(srcImage);
cv::resize(srcImage, srcImage, Size(480, 480));
cvtColor(srcImage, grayImg, COLOR_BGR2GRAY);
cascade.detectMultiScale(grayImg, faceRects);
if (faceRects.size() > 0 && flag >= 0) {
    if (flag > 2) {                                 // 约每 4~5 帧发一次，避免刷屏
        std::vector<uchar> buf; cv::imencode(".jpg", srcImage, buf);
        QByteArray byte((const char*)buf.data(), buf.size());
        QDataStream stream(&sendData, QIODevice::WriteOnly);
        stream << (quint64)byte.size() << byte;     // 长度前缀帧
        msocket.write(sendData);
        flag = -2;
    }
    flag++;
}
```

- **haarcascade_frontalface_alt2** 做粗检测（CPU 友好，实时性够）；
- **长度前缀帧**：`quint64 size + QByteArray`，服务端据此判断是否收全，解决 TCP 半包；
- **断线重连**：`disconnected` → 启动 5s 定时器 `connectToHost("127.0.0.1", 9999)`，`connected` → 停止定时器；
- 收包用 `split('\n')` 逐行解析 JSON，容错空行。

### 2) 服务端：QDataStream 粘包处理 + 线程拆分（`FaceServer/facewin.cpp`）

```cpp
QDataStream stream(msocket); stream.setVersion(QDataStream::Qt_5_14);
if (bSize == 0) {
    if (msocket->bytesAvailable() < (qint64)sizeof(bSize)) return;   // 长度还没到齐
    stream >> bSize;
}
if (msocket->bytesAvailable() < bSize) return;                      // 数据体还没到齐，等下次 readyRead
QByteArray data; stream >> data; bSize = 0;
cv::Mat faceImg = cv::imdecode(std::vector<uchar>(data.begin(), data.end()), cv::IMREAD_COLOR);
emit query(faceImg);            // 识别耗时 → 丢给识别线程
```

```cpp
QThread *thread = new QThread();
fModel.moveToThread(thread);    // FaceModel 整体移到子线程
thread->start();
connect(this, &faceWin::query, &fModel, &FaceModel::faceQuery);
connect(&fModel, &FaceModel::sendFaceId, this, &faceWin::recvFaceId);
```

**为什么这样拆**：`SeetaFace2::Query` 是 CPU/GPU 重计算，放在 UI 线程会让窗口卡死；用 `moveToThread` + 跨线程信号槽（`cv::Mat` 由 Qt 元对象系统按值传递）是 Qt 里最干净的线程模型。

### 3) 识别与业务闭环（`FaceServer/facemodel.cpp` + `facewin.cpp`）

```cpp
seeta::ModelSetting FDmode("fd_2_00.dat",  seeta::ModelSetting::GPU, 0);
seeta::ModelSetting PDmode("pd_2_00_pts5.dat", ...);
seeta::ModelSetting FRmode("fr_2_10.dat", ...);
fEngin = new seeta::FaceEngine(FDmode, PDmode, FRmode);
fEngin->Load("./face.db");                         // 已有特征库
// 识别：
int64_t id = fEngin->Query(sImg, &similarity);
if (similarity > 0.75) emit sendFaceId(id); else emit sendFaceId(-1);
```

```cpp
// 人脸命中后：QSqlTableModel 过滤 faceId → 取 employee 记录 → 写入 attendance
tModel.setTable("employee");  tModel.setFilter(QString("faceId=%1").arg(faceId)); tModel.select();
QString insertSql = QString("insert into attendance(employeeId) values('%1')").arg(record.value("employeeId").toString());
// 回复 JSON：{"employeeId","name","department","time","headfile"}
```

- 数据库两张表：`employee`（工号/姓名/faceId/头像路径）、`attendance`（工号/时间），SQLite 持久化；
- 注册界面（`registerwin.cpp`）采集人脸 → `FaceModel::faceRegister` → `fEngin->Save("./face.db")`；
- 查询界面（`querywin.cpp`）用 `QSqlTableModel + QTableView` 展示考勤记录。

## 构建运行

```bash
# 依赖：Qt 5（含 QtSql）、OpenCV 4.5.2、SeetaFace2
# 注意：源码里模型/分类器路径写死为 D:/OpenCV/4.5.2/...，运行前改成自己的路径
qmake FaceServer.pro && make && ./FaceServer      # 先起服务端（9999）
qmake FaceAttandence.pro && make && ./FaceAttandence
```

## 目录结构

```
FaceAttandence/   客户端：faceattandance.*（采集/检测/发送/接收）、main.cpp
FaceServer/       服务端：main.cpp（建表/启动）、facewin.*（TCP + 线程调度 + JSON 回复）、
                  facemodel.*（SeetaFace2 封装）、registerwin.*、querywin.*
```
