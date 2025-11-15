### ⚡ Flam R&D — Edge Detection Demo

### 📂 Directory Overview

app/ – Kotlin-based Android mock to simulate the native call workflow

jni/ – C++ implementation using OpenCV for edge detection

web/ – Minimal webpage to preview the processed frame

screenshots/ – Contains visual proofs and output captures

### 🧠 Key Capabilities

Demonstrates a full Android → JNI → C++ processing pipeline

Uses OpenCV’s Canny algorithm to detect edges in an input image

Renders the final output image through a simple web interface

 ### 🖼️ What Happens When You Run It

Executing native.cpp generates edge_result.jpg

Opening web/index.html displays the processed image

### Screenshot folder includes the entire flow for verification

⚙️ Steps to Run

Open VS Code and start a terminal

Navigate to the native code directory:

cd jni


Compile the C++ file with OpenCV:

g++ native.cpp -o edge -IC:\tools\opencv\build\include -LC:\tools\opencv\build\x64\vc16\lib -lopencv_world4100


Execute the compiled program:

edge.exe


Finally, open web/index.html in any browser to view the output image.