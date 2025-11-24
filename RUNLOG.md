项目运行记录（Windows / Conda / 清华源）

- 复制运行所需模块到本项目：
  - `Copy-Item -Recurse -Force _tmp_yolov5\models UAV_camera\models`
  - `Copy-Item -Recurse -Force _tmp_yolov5\utils UAV_camera\utils`
  - `Copy-Item -Recurse -Force _tmp_yolov5\data UAV_camera\data`

下载模型权重
- 下载 YOLOv5s 预训练权重：
  - `Invoke-WebRequest -Uri https://github.com/ultralytics/yolov5/releases/download/v7.0/yolov5s.pt -OutFile UAV_camera\yolov5s.pt`
- 说明：`UAV_camera/window.py` 已添加权重回退，缺省时自动使用 `yolov5s.pt`（见 `UAV_camera/window.py:59-61`）。

运行与验证
- 上游脚本验证（CPU）：
  - `conda run -n uav-gesture python _tmp_yolov5\detect.py --weights UAV_camera\yolov5s.pt --source UAV_camera\data\images --device cpu`
  - 结果：保存到 `_tmp_yolov5\runs\detect\exp`，示例输出包含 `person`, `bus`, `tie` 等类别，推理成功。
- 项目脚本兼容性说明：
  - `UAV_camera/detect.py` 旧版 API（如 `utils.datasets`, `scale_coords`）与当前 YOLOv5 版本存在差异；已将导入改为 `utils.dataloaders`，但仍有 API 变动。
  - 为保证稳定运行，本次验证使用上游 `detect.py` 完成推理；如需继续适配本地脚本，建议后续按当前 YOLOv5 API 重构 `scale_coords` 等调用。

后续可选
- 无人机控制（`PC_camera/detect.py`）依赖 `djitellopy` 与实机 Tello；脚本启动会连接并起飞（`PC_camera/detect.py:309-313`）。在无无人机环境下建议先使用图片/视频源验证。


git clone https://gitee.com/wang-minghaoNKU/UAV-Gesture-Control.git
cd UAV-Gesture-Control
git clone https://ghfast.top/https://github.com/ultralytics/yolov5.git

你实际上只需要做以下步骤：

环境准备
- 创建 Conda 环境：`conda create -y -n uav-gesture python=3.10`
- 使用清华源升级 pip 与安装基础：`conda run -n uav-gesture pip install -i https://pypi.tuna.tsinghua.edu.cn/simple --upgrade pip wheel`

获取 YOLOv5 依赖
- 克隆 YOLOv5 上游仓库：`git clone https://github.com/ultralytics/yolov5.git _tmp_yolov5`
- 安装依赖（清华源）：`conda run -n uav-gesture pip install -i https://pypi.tuna.tsinghua.edu.cn/simple -r _tmp_yolov5/requirements.txt PyQt5 djitellopy`

实在不行，可以直接把下面依赖丢给ai，给你命令
av                 16.0.1
certifi            2025.11.12
charset-normalizer 3.4.4
colorama           0.4.6
contourpy          1.3.2
control            0.10.2
cycler             0.12.1
djitellopy         2.5.0
filelock           3.20.0
fonttools          4.60.1
fsspec             2025.10.0
gitdb              4.0.12
GitPython          3.1.45
idna               3.11
Jinja2             3.1.6
kiwisolver         1.4.9
MarkupSafe         3.0.3
matplotlib         3.10.7
mpmath             1.3.0
networkx           3.4.2
numpy              2.2.6
opencv-python      4.12.0.88
packaging          25.0
pandas             2.3.3
pillow             12.0.0
pip                25.3
polars             1.35.2
polars-runtime-32  1.35.2
psutil             7.1.3
pyparsing          3.2.5
PyQt5              5.15.11
PyQt5-Qt5          5.15.2
PyQt5_sip          12.17.1
python-dateutil    2.9.0.post0
pytz               2025.2
PyYAML             6.0.3
requests           2.32.5
scipy              1.15.3
seaborn            0.13.2
setuptools         80.9.0
six                1.17.0
smmap              5.0.2
sympy              1.14.0
thop               0.1.1.post2209072238
torch              2.9.0+cu126
torchaudio         2.9.0+cu126
torchvision        0.24.0+cu126
tqdm               4.67.1
typing_extensions  4.15.0
tzdata             2025.2
ultralytics        8.3.231
ultralytics-thop   2.0.18
urllib3            2.5.0
wheel              0.45.1