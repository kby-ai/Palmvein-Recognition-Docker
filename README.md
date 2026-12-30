<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# Palm Vein Recognition Server SDK for Linux and Docker

This repository demonstrates the KBY-AI palm vein recognition server SDK for Linux, delivered as a Dockerized Flask API. It extracts palm vein features and compares two hands, using either image files or base64-encoded images.

The SDK can be customized to meet your specific requirements.

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/r/kbyai/palmvein-recognition)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

### Palm Recognition SDK Repositories

  | No.      | Repository | SDK Details | Status |
  |------------------|------------------|------------------|------------------|
  | 1        | [Palmprint Recognition - Linux](https://github.com/kby-ai/Palmprint-Recognition-Docker)    | Palmprint Comparison Linux SDK | Available |
  | 2        | [Palmprint Recognition - Docker](https://hub.docker.com/r/kbyai/palmprint-recognition)    | Palmprint Comparison Docker Image | Available |
  | ➡️        | <b>[Palmvein Recognition - Linux](https://github.com/kby-ai/Palmvein-Recognition-Docker)</b>    | <b>Palmvein Comparison Linux SDK</b> | <b>Available</b> |
  | 4        | [Palmprint Recognition - Android](https://github.com/kby-ai/Palmprint-Recognition-Android)    | Palmprint Comparison Android SDK | Available |
  | 5        | [Palmprint Recognition - iOS](https://github.com/kby-ai/Palmprint-Recognition-iOS)    | Palmprint Comparison iOS SDK | Available |
  | 6        | [Palmvein Recognition - Docker](https://hub.docker.com/r/kbyai/palmvein-recognition)    | Palmvein Comparison Docker Image | Available |

> Explore more KBY-AI SDKs in the [KBY-AI product catalog](https://github.com/kby-ai/Product).

## Try the API

### Online Demo

Test the SDK in the [online demo](https://huggingface.co/spaces/kby-ai/PalmVeinRecognition).

  ![Palm vein recognition server example](https://github.com/user-attachments/assets/78916d28-87ac-4313-8128-b25825af42d8)

### Postman

  You can test the API with Postman using these endpoints:
  - Image file: send a `POST` request to `http://127.0.0.1:8081/palmvein`.
  - Base64-encoded image: send a `POST` request to `http://127.0.0.1:8081/palmvein_base64`.
    ![Palm vein recognition server example](https://github.com/user-attachments/assets/dfaf0151-db84-4330-bffc-8c5a41d66fa3)

## SDK License

This SDK requires a license for each machine it runs on.

This code shows how to activate the SDK with your license key:

https://github.com/kby-ai/Palmvein-Recognition-Docker/blob/c92c8d923c51591d869773f81a2af30dc309667e/app.py#L17-L29

To request a license, send us the machine code returned by the `getMachineCode` function:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>

## How to Run

### 1. System Requirements

  - CPU: 2 cores or more (Recommended: 2 cores)
  - RAM: 4 GB or more (Recommended: 8 GB)
  - HDD: 4 GB or more (Recommended: 8 GB)
  - OS: Ubuntu 20.04 or later
  - Dependencies: ncnn 2024.12.26

### 2. Setup and Test

  - Clone the repository:
    ```bash
    git clone https://github.com/kby-ai/Palmvein-Recognition-Docker.git
    ```
    ```bash
    cd Palmvein-Recognition-Docker
    ```
  - Build the Docker image:
    ```bash
    sudo docker build --pull --rm -f Dockerfile -t kby-ai-palmvein:latest .
    ```
  - Get the machine code:
    ```
    sudo docker run -e LICENSE="xxxxx" kby-ai-palmvein:latest
    ```
  - Send us the machine code to receive your license key.
    ![Palm vein recognition server example](https://github.com/user-attachments/assets/3c84f49a-1a8a-4b4e-832b-a4e23b46d357)
  - Replace the contents of `license.txt` with the license key you received from KBY-AI.
  - Run the Docker container:
    ```bash
    sudo docker run -v ./license.txt:/home/openvino/kby-ai-palmvein/license.txt -p 8081:8080 -p 9001:9000 kby-ai-palmvein:latest
    ```
    ![Palm vein recognition server example](https://github.com/user-attachments/assets/008fcf4d-8cf6-4e16-890b-e69d36d3d324)
  - Test the API with Postman using these endpoints:
    Image file: send a `POST` request to `http://{xx.xx.xx.xx}:8081/palmvein`.  
    Base64-encoded image: send a `POST` request to `http://{xx.xx.xx.xx}:8081/palmvein_base64`.

### 3. Run the Gradio Demo

  - Install Gradio
    Make sure the required dependencies are installed.
    Gradio requires Python 3.6 or later.
    Install Gradio with pip:
    ```bash
    pip install gradio
    ```
  - Run the demo:
    ```bash
    cd gradio
    python demo.py
    ```
  - Open the demo at `http://127.0.0.1:9000`.

## About SDK

### 1. Initializing the SDK

- Get the machine code and use it to request a license
  ```python
  machineCode = getMachineCode()
  print("\nmachineCode: ", machineCode.decode('utf-8'))
  ```
- Activate the SDK with the license key
  ```python
  ret = setActivation(license.encode('utf-8'))
  print("\nactivation: ", ret)
  ```  
  When `ret` is `0`, the SDK is ready to use.

### 2. APIs

  - Extract the ROI
    A single function detects the hand and extracts the palm vein region of interest (ROI) from the full hand image.  
    Example:
    ```python
    roi, label = get_roi_image(cv2.flip(image, 1))
    ```
    * `image`: input image.
    * `label`: left or right hand.
    * `roi`: hand ROI image used to extract palm features.
  - Create Features
    The `getFeature` function extracts palm vein features from the ROI image.
    ```python    
    cnt = getFeature(roi_byte, len(roi_byte), feature_array)
    ```
    * `roi_byte`: ROI image in byte format. Convert the image with the `mat_to_bytes()` function.
    * `feature_array`: palm vein features extracted from the ROI image.
  - Calculate Similarity
    The `getScore()` function compares two sets of palm vein features and returns a score that indicates whether both hands belong to the same person.
    ```python
    score = getScore(feature_array1, cnt1, feature_array2, cnt2)
    ```

### 3. Threshold

  The default threshold is `0.65`.

  https://github.com/kby-ai/Palmvein-Recognition-Docker/blob/a3553eea9a2eda08b73ac66e08c2bd7b2225e866/app.py#L109-L110
