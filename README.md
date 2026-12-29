![Bdex — AI Engineering, Machine Learning, and Systems Programming](assets/header.svg)

I build multimodal neural networks and systems software. I like working through the math in code, whether I’m implementing backpropagation in C or estimating motion in a GPU shader.

# BLUE · Multimodal AI

Does adding an image or a text label improve a time series forecast? I designed **BLUE**, an experimental multimodal architecture in PyTorch, to isolate what each input contributes.

<picture>
  <source media="(max-width: 640px)" srcset="assets/blue-architecture-mobile.svg">
  <img src="assets/blue-architecture.svg" width="100%" alt="BLUE training run. Image and time series encoders feed a shared latent representation. Text embeddings enter the decoder directly. The model predicts tokens, classes, and future values.">
</picture>

**Inside the decoder**  
Separate encoders process images and time series. A resampler compresses their outputs into a fixed set of shared vectors, which the decoder reads through cross-attention as it processes text.

Each decoder block combines self-attention and causal convolution with a sparse mixture of experts. A router selects a subset of experts for each token. A shared expert processes every token regardless of the router’s choice.

**Local experiment**  
I trained the **549M-parameter** model from scratch on a local CPU. Each synthetic example pairs a noisy waveform with a striped image and a short label. All three describe the same class. The model learns to predict the next token, identify the class, and forecast future values of the signal.

<details>
<summary><strong>What changed when I removed an input?</strong></summary>

I compared forecasts on the same held-out synthetic examples, varying only which inputs the model could use. The image and time series together gave the lowest forecast error in this run. Adding the text label made the forecast slightly worse.

The label names the class directly, but it says nothing about the exact phase of the waveform. The experiment tests how the model uses related signals in a controlled setting. It doesn’t establish accuracy on real sensor data.

</details>

<details>
<summary><strong>Eight modalities and experimental decoder variants</strong></summary>

The architecture also has encoders for audio, video, graphs, point clouds, and tabular data. The training run above used only text, images, and time series.

Other configurations add Gated DeltaNet state updates, test-time training, or adaptive computation with PonderNet. The training code supports both CPU and CUDA. I used PyTorch’s meta device to count parameters in the largest configurations without allocating weights or training those models.

</details>

## Applied AI and machine learning

**Law AI** · `Python` `Next.js` `PostgreSQL` `pgvector`  
The web app combines full-text and vector search, reranks passages, and links generated answers to source excerpts so readers can check a claim against the original contract. A separate Python assistant keeps case histories and checks legal citations.

**Arch Anomaly Detector** · `Python` `Linux` `SQLite`  
To distinguish a temperature spike at idle from one under load, the collector logs CPU and GPU readings alongside active processes and kernel events. I can score readings against a statistical baseline or use an experimental autoencoder.

**MyTorch** · `C17` `Adam`  
I wrote the forward pass, backpropagation, and Adam optimizer in C. A chess position classifier uses the library to distinguish check from checkmate.

<details>
<summary><strong>More work in video, language learning, and prediction</strong></summary>

**Videocam** · `Whisper` `OpenCV` `FFmpeg`  
A language model picks highlights from a timestamped transcript. Face tracking keeps the speaker in frame as FFmpeg renders vertical clips with synchronized captions.

**Natur AI** · `Python` `Text-to-speech` `FFmpeg`  
A Python pipeline turns a generated script into a narrated nature video. Word timestamps from the synthesized speech drive subtitle highlighting during editing.

**Sensai** · `Python` `Ollama`  
A local language tutor turns course material into exercises and uses practice history to revisit difficult vocabulary.

**CS2 Prediction Model** · `Python` `NumPy`  
Logistic regression combines team and map-specific Elo ratings. Walk-forward tests check whether predicted probabilities match observed win rates on later matches. The demo history is synthetic.

</details>

## Systems and graphics

**Phi Game Engine** · `C++23` `Vulkan 1.3` `CMake`  
The engine loads windowing and rendering modules at startup. The same scene can run in a window, render offscreen, or simulate without a GPU.

**Chuds-FG** · `C++20` `Vulkan` `GLSL`  
A Vulkan layer for Linux estimates motion by matching blocks across two frames at progressively finer resolutions. Compute shaders warp both frames toward an intermediate instant and blend them using motion confidence.

## Applications and collaboration

**Up CRM 2.0** · `NestJS` `React` `Prisma` `PostgreSQL`  
I worked on this multi-company ERP and CRM during an internship. My end-to-end tests check role permissions and verify that switching companies keeps company data separate.

**[Project BLUE · NASA Space Apps](https://github.com/kha-adam/nasa-health)** · `FastAPI` `Next.js` `TypeScript`  
Our hackathon team prototyped a dashboard for tracking astronaut well-being on long missions. I implemented FastAPI routes and updated the dashboard to show out-of-range readings first.

## Technical focus

| Area | Methods and tools |
| --- | --- |
| Machine learning | PyTorch, NumPy, multimodal learning, time series forecasting |
| Applied AI | Retrieval-augmented generation, speech recognition, computer vision |
| Systems | C, C++, Linux, Vulkan compute shaders, multithreading |
| Applications | Python, TypeScript, FastAPI, NestJS, React, PostgreSQL |

*Most projects have private source code. I link to public repositories where available.*
