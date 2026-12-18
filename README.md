# ObjectDetection

**A Web Application for Object Detection, Tracking and Counting**

ObjectDetection is a web-based application developed as a final-year Computer Engineering degree project. It combines software engineering, artificial intelligence and computer vision to detect, track and count objects in images, videos and live streams.

The system was designed with a modular architecture, allowing its components to operate independently and enabling its application across different industries and monitoring scenarios.

## Features

- Object detection in images, videos and live streams.
- Multi-object tracking using unique object identifiers.
- Object counting through configurable crossing lines.
- Configurable regions of interest (ROI).
- Real-time processing and communication through WebSockets.
- User authentication and access control.
- Team management and collaboration.
- Detection history and data storage.
- PDF report generation.

## System Architecture

The system is divided into three main components:

```mermaid
flowchart LR
    U[User] <--> F[Frontend]
    F <-->|REST API / WebSocket| A[API]
    A <-->|HTTP / WebSocket| P[Processing Service]
    A <--> D[(Database)]
    A <--> R[(Redis)]
```

## Project Repositories

| Component | Description                                                                                                 | Repository                                                            |
| --------- | ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Frontend  | Web interface for interacting with the system and visualising detection results.                            | [Repository](https://github.com/FLampreia/object-detection-frontend)  |
| API       | Backend responsible for authentication, business logic, data management and communication between services. | [Repository](https://github.com/FLampreia/object-detection-api)       |
| Processor | Computer vision service responsible for object detection, tracking and counting.                            | [Repository](https://github.com/FLampreia/object-detection-processor) |

## Technologies

### Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS

### Backend

- Python
- FastAPI
- SQLAlchemy
- SQLite
- Redis
- JWT Authentication

### Computer Vision

- Ultralytics YOLO
- BoT-SORT
- OpenCV

### Infrastructure and Communication

- Docker
- REST API
- WebSockets
- Cloudinary

## Repository Structure

This repository uses Git submodules to integrate the three independent components of the system.

```text
ObjectDetection/
├── frontend/
├── api/
├── processor/
├── .gitmodules
└── README.md
```

## Getting Started

Clone the repository together with all its submodules:

```bash
git clone --recurse-submodules https://github.com/FLampreia/ObjectDetection.git
```

If the repository has already been cloned, initialise and update the submodules:

```bash
git submodule update --init --recursive
```

Refer to the documentation of each component for its installation and configuration instructions.

## Academic Context

This project was developed as the final-year project of a Bachelor's degree in Computer Engineering at the Polytechnic University of Portalegre, Portugal.

**Year:** 2026

## Author

**Francisco Lampreia**

[GitHub Profile](https://github.com/FLampreia)
