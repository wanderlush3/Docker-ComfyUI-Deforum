# ==============================================================================
# ComfyUI + Deforum — Production-Ready Docker Image
# Base: NVIDIA CUDA 13.0 (devel) — required for RTX 5080 (Blackwell / sm_120)
# PyTorch: Stable with cu130 wheels
# ==============================================================================

FROM nvidia/cuda:13.0.1-devel-ubuntu22.04

# Prevent interactive prompts during apt-get installs
ENV DEBIAN_FRONTEND=noninteractive

# ---- System dependencies ----------------------------------------------------
# python3 + pip — runtime & package management
# ffmpeg        — required by Deforum for video generation
# git           — required for cloning repos & pip installs from git
# libgl1        — OpenCV runtime dependency (cv2)
# libglib2.0-0  — additional OpenCV runtime dependency
# libsndfile1   — required by librosa (Deforum audio dep)
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    python3 \
    python3-pip \
    python3-dev \
    ffmpeg \
    git \
    libgl1 \
    libglib2.0-0 \
    libsndfile1 \
    && ln -sf /usr/bin/python3 /usr/bin/python \
    && rm -rf /var/lib/apt/lists/*

# ---- Install PyTorch with CUDA 13.0 support ---------------------------------
# RTX 5080 (Blackwell / sm_120) requires cu130 or higher
RUN pip install --no-cache-dir \
    torch torchvision torchaudio \
    --index-url https://download.pytorch.org/whl/cu130

# ---- Clone ComfyUI ---------------------------------------------------------
WORKDIR /app
RUN git clone https://github.com/comfyanonymous/ComfyUI.git .

# ---- Install ComfyUI Python dependencies ------------------------------------
RUN pip install --no-cache-dir -r requirements.txt

# ---- Install ComfyUI Manager ------------------------------------------------
# Allows installing/updating custom nodes from the UI
RUN git clone https://github.com/ltdrdata/ComfyUI-Manager.git \
    custom_nodes/ComfyUI-Manager && \
    cd custom_nodes/ComfyUI-Manager && \
    pip install --no-cache-dir -r requirements.txt || true

# ---- Clone & install Deforum ComfyUI Nodes -----------------------------------
# Repo: https://github.com/XmYx/deforum-comfy-nodes
# Uses install.py to install deps + deforum-studio from git
RUN git clone https://github.com/XmYx/deforum-comfy-nodes.git \
    custom_nodes/deforum-comfy-nodes && \
    cd custom_nodes/deforum-comfy-nodes && \
    python install.py

# ---- Ensure all Deforum runtime deps are present ----------------------------
# install.py can silently skip packages; this guarantees the critical ones
RUN pip install --no-cache-dir \
    pandas \
    einops \
    numexpr \
    matplotlib \
    av \
    pims \
    imageio-ffmpeg \
    rich \
    gdown \
    librosa \
    "numpy<2.0.0" \
    pydub \
    opencv-contrib-python \
    loguru \
    python-decouple \
    timm \
    scikit-image \
    "moviepy<2.0.0.dev1"

# ---- Expose ComfyUI default port --------------------------------------------
EXPOSE 8188

# ---- Entrypoint --------------------------------------------------------------
# --listen 0.0.0.0  → accessible from the host through the mapped port
# --port 8188       → default ComfyUI port
CMD ["python", "main.py", "--listen", "0.0.0.0", "--port", "8188"]
