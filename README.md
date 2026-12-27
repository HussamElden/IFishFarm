# IFishFarm

IFishFarm is a computer vision system that monitors fish ponds and flags abnormal fish behavior. It enhances murky underwater video, detects and tracks each fish, and classifies how the fish are moving, so that farmers can react before fish are lost.

[![IFishFarm demo video](https://i.ytimg.com/vi/b4kqffDzEYQ/hqdefault.jpg)](https://www.youtube.com/watch?v=b4kqffDzEYQ)

*Click the image to watch the full demo on YouTube.*

## Contents

- [Why IFishFarm](#why-ifishfarm)
- [How it works](#how-it-works)
- [Web dashboard](#web-dashboard)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Known limitations](#known-limitations)
- [Publications](#publications)

## Why IFishFarm

Fish farms provide a reliable supply of fish worldwide and contribute significantly to the economy. Running one takes a lot of manual work, and gaps in monitoring lead to fish loss. IFishFarm automates the monitoring by looking for unusual movement in pond video.

## How it works

```mermaid
flowchart LR
    A[Pond video] --> B[Enhancement<br/>Retinex]
    B --> C[Detection<br/>YOLOv3-tiny]
    C --> D[Tracking<br/>nearest centre]
    D --> E[Movement features<br/>and trajectory image]
    E --> F[Classification<br/>Random Forest]
    F --> G[Web dashboard]
```

The pipeline processes every second frame and classifies behavior once per 10 seconds of video.

### 1. Image enhancement

Pond water is often turbid, which hides the fish. Each frame larger than 640×352 is resized to that size, then enhanced with a Multi-Scale Retinex algorithm at three Gaussian scales (15, 80 and 250). Single-Scale Retinex subtracts the logarithm of a blurred copy of the image from the logarithm of the original; the multi-scale version averages the result across the scales. A denoising step follows.

![A frame before and after enhancement](docs/images/enhancement.png)

*Original frame (left) and enhanced frame (right).*

### 2. Fish detection

Fish are detected with a YOLOv3-tiny network that has a single class, `fish`. It was trained on 2,000 labeled goldfish images, starting from the YOLO tiny weights. Training stopped at 9,000 iterations because the average loss had stopped improving significantly. The tiny model was chosen because it is lighter and suits a problem with only one class.

![Fish detected in an enhanced frame](docs/images/detection.png)

### 3. Fish tracking

YOLO treats every frame separately, so a tracking step gives each fish an ID. The centre of each detected box is compared with the centres from the previous 8 processed frames:

- If the nearest one is less than 50 pixels away, the detection takes that fish's ID.
- Otherwise, it gets a new ID.

When a tracked fish is missed in a frame, its position is estimated with linear regression on its recent positions. The path of each fish is also drawn on a black image, the *trajectory mask*.

![Tracked fish and their trajectories](docs/images/tracking.png)

*Tracked fish with their paths (left) and the trajectory mask (right) after 10 seconds.*

### 4. Movement features

Each time window is summarized by seven features:

| Feature | Meaning |
| --- | --- |
| Average X and Y | Mean position of the fish (two features) |
| Average speed | Distance moved between processed frames, divided by time |
| Average direction | Movement direction, encoded as 0 (still) to 8 |
| Movement count | Running score that increases when a fish moves |
| Spread | Distance between the extreme fish positions |
| Black pixels | Pixels in the trajectory mask that no fish passed through |

The features are scaled to the range 0 to 1 with Min-Max scaling.

### 5. Behavior classification

Several algorithms were compared, and Random Forest gave the best results. The model predicts one of three classes:

| Class | Behavior |
| --- | --- |
| 0 | Normal |
| 1 | Hunger |
| 2 | Obstacle in pond |

A second, simpler check compares the number of black pixels in the trajectory mask with the averages of the sample images in `normal10/` and `abnormal10/`, and picks the closer one.

When a window is flagged as abnormal, the system saves the fish coordinates (CSV) and the trajectory mask (PNG), and starts a new output video.

## Web dashboard

A Flask application presents the results:

| Route | Page |
| --- | --- |
| `/` | Login |
| `/home` | List of ponds and alerts |
| `/pond` | Video stream with water status and current behavior |
| `/alert` | Alert details, behavior selection and instructions |
| `/stats` | Reports |
| `/getYoloData` | Current status as JSON, polled by the pond page every second |

The reports were visualized with D3.js. They cover ammonia values over time, streaks of normal behavior, how often each behavior occurs, and the most common behavior per month.

![Example reports](templates/stats.png)

## Project structure

| Path | Purpose |
| --- | --- |
| `IFishFarm.py` | Runs the pipeline on a video from the command line |
| `app.py` | Flask web application, with its own copy of the pipeline |
| `VideoEnhancement.py`, `retinex.py` | Frame resizing and Retinex enhancement |
| `detector.py` | YOLOv3-tiny fish detection |
| `fishpredictor.py` | Position estimates for fish missed by the detector |
| `preproccesing.py` | Movement feature calculation |
| `randomforst.py` | Random Forest classification |
| `kmeancluster.py` | Normal/abnormal check based on trajectory masks |
| `yolov3-tiny-obj_9000327.weights`, `yolov3-tiny-obj326.cfg`, `obj.names.txt` | Trained YOLO model, configuration and class name |
| `RandomForest400`, `RandomForest150` | Trained Random Forest models with 400 and 150 trees (the code uses 400) |
| `scaler.pkl` | Fitted Min-Max scaler |
| `normal10/`, `abnormal10/` | Sample trajectory masks: 55 normal and 41 abnormal |
| `chaos1.avi` | Sample video (640×480, 30 fps, about 35 seconds) |
| `templates/`, `static/` | Web pages and styles |
| `app.yaml` | Google App Engine configuration |

## Getting started

### Requirements

The project was developed with **Python 3.7**, and its saved models depend on library versions from that time:

| Package | Version | Reason |
| --- | --- | --- |
| `scikit-learn` | 0.22.2.post1 | The Random Forest models were saved with it and do not load in current versions |
| `scipy` | 1.7.3 or earlier | `kmeancluster.py` passes single numbers to a distance function that newer versions reject |
| `opencv-python` | 4.5.3.56 or earlier 4.x | `detector.py` fails on newer 4.x releases, and OpenCV 5 cannot load Darknet models |

### Installation

```bash
git clone https://github.com/HussamElden/IFishFarm.git
cd IFishFarm

python3.7 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install scikit-learn==0.22.2.post1 opencv-python==4.5.3.56 \
    "scipy<=1.7.3" numpy pandas joblib flask mysql-connector-python
```

### Run the pipeline

Create the output folders first, because neither the script nor the dashboard creates them:

```bash
mkdir videonormal videotest exceltext
python IFishFarm.py
```

The script analyzes `chaos1.avi`. To use another video, change the path passed to `cv2.VideoCapture` in `IFishFarm.py`.

| Output | Content |
| --- | --- |
| `videonormal/`, `videotest/` | Annotated video |
| `exceltext/` | Fish coordinates for abnormal windows |
| `trajecstest*.png` | Trajectory masks for abnormal windows |

### Run the web dashboard

```bash
python app.py
```

Open <http://localhost:5000/home>. Login is not available until a database is configured, as described below.

## Known limitations

This is a research prototype, and the published code has some gaps:

- **Login:** the MySQL connection in `app.py` is commented out, so submitting the login form fails. It expects a database named `samak` with a `user` table. The code compares passwords as plain text, and the other pages do not check for a login.
- **Live analysis in the dashboard:** the video stream and the background analysis read from the same video capture, so each sees only part of the frames. Use `IFishFarm.py` to analyze a complete video.
- **Random Forest input:** both scripts pass the classifier only the detections from the last frame, not the coordinates collected over the whole window, so its live predictions may be unreliable.
- **Placeholder content:** water status, the pond list and the alerts on the home page are fixed values. The image on the `/stats` page points to an expired link.

## Publications

This project led to three published papers:

1. H. E. Mohamed, A. Fadl, O. Anas, Y. Wageeh, N. ElMasry, A. Nabil, and A. Atia, "MSR-YOLO: Method to Enhance Fish Detection and Tracking in Fish Farms," *Procedia Computer Science*, vol. 170, pp. 539–546, 2020. [DOI](https://doi.org/10.1016/j.procs.2020.03.123) · [ResearchGate](https://www.researchgate.net/publication/340636645_MSR-YOLO_Method_to_Enhance_Fish_Detection_and_Tracking_in_Fish_Farms)
2. O. Anas, Y. Wageeh, H. E. Mohamed, A. Fadl, N. ElMasry, A. Nabil, and A. Atia, "Detecting Abnormal Fish Behavior Using Motion Trajectories In Ubiquitous Environments," *Procedia Computer Science*, vol. 175, pp. 141–148, 2020. [DOI](https://doi.org/10.1016/j.procs.2020.07.023) · [ResearchGate](https://www.researchgate.net/publication/343497322_Detecting_Abnormal_Fish_Behavior_Using_Motion_Trajectories_In_Ubiquitous_Environments)
3. Y. Wageeh, H. E. Mohamed, A. Fadl, O. Anas, N. ElMasry, A. Nabil, and A. Atia, "YOLO fish detection with Euclidean tracking in fish farms," *Journal of Ambient Intelligence and Humanized Computing*, vol. 12, no. 1, pp. 5–12, 2021. [DOI](https://doi.org/10.1007/s12652-020-02847-6) · [ResearchGate](https://www.researchgate.net/publication/348181248_YOLO_fish_detection_with_Euclidean_tracking_in_fish_farms)

If you use this project in your research, please cite the relevant paper.
