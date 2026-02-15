# AWS_PROJECT
AI-Based Real-Time Crowd Burst Detection System uses computer vision and machine learning to monitor live CCTV feeds, analyze crowd density and movement patterns, detect abnormal surges, and generate instant alerts. It transforms traditional surveillance into a proactive early-warning system for public safety.
🛑 AI-Based Real-Time Crowd Burst Detection System

An intelligent AI-powered system that detects early signs of crowd bursts and prevents stampede-like incidents using computer vision and cloud-based alerting.

📌 Overview

Large public gatherings such as festivals, concerts, railway stations, and political rallies are vulnerable to sudden crowd surges. Traditional CCTV monitoring is reactive and relies on human operators.

This project transforms conventional surveillance into a real-time AI-driven early-warning system that detects abnormal crowd behavior before it escalates into a disaster.

🚀 Features

Real-time person detection using YOLOv8

Multi-object tracking with DeepSORT

Optical Flow-based motion analysis

Crowd density and speed estimation

Statistical anomaly detection (Z-score based)

Instant alert generation

AWS cloud deployment support

🧠 System Workflow

Live CCTV Video Input

Frame Extraction

Person Detection (YOLOv8)

Multi-Object Tracking (DeepSORT)

Motion Analysis (Optical Flow)

Feature Extraction (Density, Speed, Variance)

Burst Detection

Real-Time Alert Generation

☁️ AWS Architecture

Amazon EC2 – AI Model Processing

Amazon S3 – Storage

AWS Lambda – Alert Trigger Logic

Amazon SNS – SMS / Email Notifications

Amazon CloudWatch – Monitoring

🛠️ Tech Stack

Python

OpenCV

NumPy

YOLOv8

DeepSORT

Optical Flow

AWS Cloud Services

💰 Prototype Cost (1 Camera)

One-Time Setup: ₹16,500 – ₹18,000

Monthly Cloud Cost: ₹5,000 – ₹7,000

🎯 Impact

Prevents stampede incidents

Enhances public safety

Enables proactive crowd management

Supports Smart City infrastructure

📌 Future Scope

Multi-camera scalability

AI model optimization

Real-time dashboard analytics

Integration with emergency response systems

🏁 Conclusion

This project shifts crowd monitoring from reactive observation to predictive prevention, enabling faster response and safer public environments.
