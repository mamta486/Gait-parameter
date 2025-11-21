🏃 Human Gait Analysis & Feedback System

This project is a sophisticated computer vision system designed to analyze human gait (walking/running) in real-time or from video inputs. It provides quantitative metrics and visual feedback, making it suitable for applications in biomechanics, fitness tracking, and rehabilitation.

🌟 Key Features

Real-time Pose Estimation: Utilizes computer vision models (MediaPipe) to accurately detect and track 33 key joint points on the human body, even in complex movement.

Gait Parameter Extraction: Calculates critical metrics for movement analysis, including:

Stride Length

Cadence (steps per minute)

Joint Angles (e.g., knee and hip flexion)

Velocity and acceleration of limbs

Machine Learning Integration: Employs a Random Forest Classifier to analyze motion patterns and potentially classify different gait types (e.g., normal walking, abnormal gait, running).

Data Serialization: Uses the joblib library for efficient saving and loading of trained models and serialized motion data.

🛠️ Technology Stack

Category

Tool / Library

Purpose

Primary Language

Python

Core scripting language for the entire system.

Computer Vision

OpenCV, MediaPipe

Used for video processing, real-time input capture, and robust pose estimation.

Machine Learning

scikit-learn

Provides the framework for the Random Forest classification and metric calculations.

Data Handling

NumPy, Math

Efficient array manipulation and essential mathematical operations.

Model Management

joblib

Used to quickly save and load the trained Random Forest model.

💡 Usage and Installation

This project is contained within a single Jupyter Notebook (gait-parameter.ipynb).

Prerequisites

Python: Ensure you have Python 3.8+ installed.

Dependencies: Install the required libraries using pip:

pip install numpy opencv-python mediapipe scikit-learn joblib


Running the Notebook

Open Jupyter: Launch Jupyter Lab or VS Code with the Jupyter extension.

Load File: Open the gait-parameter.ipynb file.

Execute Cells: Run the cells sequentially to perform the following actions:

Load libraries and set up video capture.

Run pose estimation on input video/live camera feed.

Extract gait parameters and feed data into the pre-trained Random Forest model.

Display classification results and feedback.

🔗 Video Demonstration
You can see a full demonstration of the system's capabilities and output visualization here:

[Watch the project video demo here](https://drive.google.com/file/d/1CLnCQq0Oe4Bdq0NrLzkod1bheD14UQYJ/view?usp=drivesdk)

📝 Future Improvements

Implement a full graphical user interface (GUI) instead of relying solely on the notebook environment.

Expand the training data to include a wider range of activities and user demographics for better classification accuracy.

Integrate detailed reporting capabilities for long-term progress tracking.
