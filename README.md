# 🧩 megatron-lm-supa - Run Big AI Models on Biren Hardware Easily

[![Download megatron-lm-supa](https://img.shields.io/badge/⬇️_Download-megatron--lm--supa-blueviolet?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SULTANSSHEKH/megatron-lm-supa/releases)

[![Version](https://img.shields.io/badge/Version-1.0.0-orange?style=flat-square)](https://github.com/SULTANSSHEKH/megatron-lm-supa/releases)
[![Platform](https://img.shields.io/badge/Platform-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://github.com/SULTANSSHEKH/megatron-lm-supa/releases)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](https://github.com/SULTANSSHEKH/megatron-lm-supa/releases)

## 🌟 What Is megatron-lm-supa?

megatron-lm-supa (also written as 壁仞™ Megatron-LM-SUPA™) is a ready-made adapter package that lets you run Megatron-LM — a well-known framework for training very large AI models — on BR2xx series Biren hardware.

In plain terms: Megatron-LM was originally written for a different kind of hardware. This package is the "translator" that lets the same code run correctly on your Biren device. You do not have to rewrite anything. You install the adapter, and your existing Megatron-LM setup starts working on Biren hardware.

What you get by installing this package:

- ✅ Full support for BR2xx series Biren devices
- ✅ A drop-in adapter layer — your original Megatron-LM workflow stays the same
- ✅ Pre-built components (torch_supa, flashattn_train, megatron_supa) so you do not have to compile anything yourself
- ✅ A complete, self-contained software stack image so every piece matches
- ✅ Megatron-LM bundled inside as a submodule — nothing else to fetch

If you have never used a terminal before, do not worry. Every step below is written as a simple "type this, press Enter" instruction.

## 📥 Download & Install

Visit this link to download the application:

👉 **[https://github.com/SULTANSSHEKH/megatron-lm-supa/releases](https://github.com/SULTANSSHEKH/megatron-lm-supa/releases)**

That page is the official download area. Open it in your browser, pick the newest release listed at the top, and download the files offered there. Save the download to a folder you can find again easily, such as your Desktop or your Downloads folder.

Once the download has finished, keep the release page open in a browser tab — you will come back to it if you need the adapter package files referenced in the installation steps further down this page.

## 🖥️ What You Need Before You Start

Please check that you have the following ready. If something on this list is unfamiliar, that is fine — each item is explained in plain words below.

| Item | Why you need it | How to check |
| --- | --- | --- |
| A computer with a BR2xx series Biren device | This adapter only works with BR2xx hardware | Your hardware invoice or device documentation lists the model |
| Docker Desktop or Docker Engine | It runs the software in a sealed, ready-made box called a container | Type "docker --version" in your terminal; if you see a version number, you are ready |
| The FULL_STACK_IMAGE address | This is the location of Biren's complete software stack image | Your Biren software package or account page provides this address, including the tag at the end |
| Roughly 60 GB of free disk space | The image and the Python packages are large | Check "This PC" on Windows or "df -h" in a terminal |
| About 20 minutes | The image download takes time | — |

The single most important item is the FULL_STACK_IMAGE address. It is a text value that looks like a web address pointing at a software image, and it always ends with a colon followed by a version tag. Ask your Biren contact or check your Biren software package if you do not have it yet.

## 🚀 Getting Started

These are the first three steps. Follow them in order and do not skip ahead.

### Step 1 — Set your image address

Open a terminal window:

- On Windows: press the Windows key, type "PowerShell", and press Enter.
- On Linux or macOS: open the Terminal application.

Then set the address you were given. Replace the placeholder in angle brackets with your real address, including the tag:

Set FULL_STACK_IMAGE to your Biren software stack image address (with tag)

### Step 2 — Pull the software stack image

This downloads the complete, pre-built software environment. It is the largest step and may take several minutes.

    docker pull ${FULL_STACK_IMAGE}

You will see progress bars moving. When the download finishes, you will see a message saying the image is up to date or that the pull is complete. That means the image is now stored on your computer.

### Step 3 — Start a container

A container is a working copy of that image — a sealed box where all your commands will run.

    docker run -it --name megatron-supa --gpus all [image name:tag] /bin/bash

Replace [image name:tag] with the same address you used in Step 2, or simply the image name and tag that Docker reported after the pull. Replace megatron-supa with any name you like — it is just a label for your container.

After you press Enter, your prompt will change. You are now inside the container. Everything from here on happens inside it. When you want to leave the container, type "exit" and press Enter.

## 📦 Install the Pieces

You are still inside the container. Install these three components one at a time, in this exact order. Each one depends on the one before it.

### Install torch_supa

torch_supa is the core foundation that lets PyTorch understand your Biren device. First install the standard CPU version of PyTorch, then add the Biren support package downloaded from the release page:

    pip install torch==2.12.0 torchvision==0.27.0 torchaudio==2.11.0 --index-url https://download.pytorch.org/whl/cpu

    pip install [path to the torch_supa package]

Replace [path to the torch_supa package] with the actual file path of the torch_supa package you downloaded. Wait for both commands to finish and confirm there are no red error messages before moving on.

### Install flashattn_train

flashattn_train is the acceleration component that makes training much faster on Biren hardware:

    pip install [path to the flashattn_train package]

Again, replace the bracketed text with the real file path of the flashattn_train package from the release page. This step is usually quick.

### Install megatron_supa

This is the main adapter itself. Start by fetching the adapter repository, which automatically includes Megatron-LM as a submodule:

    git clone --recursive https://github.com/BIRENSUPA/megatron-lm-supa.git

    cd megatron-lm-supa

    export PYTHONPATH=${PWD}/third-party/megatron-lm:$PYTHONPATH

The "--recursive" part matters. It tells git to also fetch the Megatron-LM source code, which is stored inside the third-party/megatron-lm folder as a submodule. If you forget that flag, the third-party folder will be empty and nothing will work.

Once the clone finishes, you are ready to run Megatron-LM on your Biren device.

## ✅ Check That Everything Works

Before starting real work, confirm that the adapter is visible to Python. Run this simple test inside the container:

Check that torch_supa imports and reports a Biren device

If the test completes without errors and reports your device, your installation is healthy. If it fails, jump to the Troubleshooting section below.

## 💡 Tips for Best Results

- 🧭 Keep the container name simple and memorable, such as megatron-supa, so you can find it later with "docker ps -a".
- 🔁 If you close your terminal, your container still exists. Restart it with "docker start -ai megatron-supa" instead of creating a new one.
- 📁 Your container keeps its own files. Anything you download outside the container is not automatically visible inside it, so download the release packages before starting the container, or copy them in afterwards.
- 🧠 The PYTHONPATH setting lasts only for the current terminal session. If you open a new shell inside the container, run the "export PYTHONPATH=..." line again.
- 📝 Write down your FULL_STACK_IMAGE address somewhere safe so you can pull the same image again on another machine.
- 🔍 Always use the exact version numbers shown above. Newer PyTorch versions may not be compatible with this adapter.

## 🛠️ Troubleshooting

**The pull command fails or says the image is not found.**
Check the FULL_STACK_IMAGE value. It must include the version tag after the colon, and there should be no spaces. Copy it again from your Biren software package.

**Docker says it cannot find a GPU or the container starts without a device.**
The "--gpus all" part of the run command is what hands your Biren device to the container. Make sure it was included exactly as shown.

**The pip commands fail with "no such file or directory".**
The package path is wrong. Use the full path to the downloaded file, not just its file name. You can also drag the file into the terminal window to paste its full path automatically.

**The third-party/megatron-lm folder is empty.**
The repository was cloned without its submodule. Inside the megatron-lm-supa folder, run "git submodule update --init --recursive" to fetch it.

**Python cannot find megatron_supa even though you installed it.**
The PYTHONPATH line was not run in the current shell session. Re-run the "export PYTHONPATH=..." command inside the megatron-lm-supa folder, then try again.

**Everything looks installed, but training is still slow.**
Confirm that flashattn_train was installed without errors and that the --gpus all flag was used. Both are required for acceleration to take effect.

## 🆘 Getting Help

If you get stuck, collect these details before asking for help — they make a solution much faster to find:

1. The exact command you ran
2. The full text of the error message
3. The output of "docker --version"
4. Your Biren device model
5. The FULL_STACK_IMAGE address you used

Then open an issue on the repository page where you downloaded the software, or contact your Biren support representative. Include all five items above in your message.

## 📚 Learn More

megatron-lm-supa builds directly on the official Megatron-LM project. For background reading on what Megatron-LM can do, how model parallelism works, and the full configuration reference, see the official documentation at https://github.com/NVIDIA/Megatron-LM.

## 📄 About This Project

Repository: megatron-lm-supa
Author: BIRENSUPA
Supported devices: BR2xx series
Documentation also available in English: README.en.md
Download page: https://github.com/SULTANSSHEKH/megatron-lm-supa/releases

Keywords: megatron-lm-supa, megatron-lm, biren, supa, br2xx, torch-supa, flashattn-train, megatron-supa, ai-training, large-language-model, model-parallelism, gpu-adapter, deep-learning, docker, pytorch, python, windows, download, installation, setup guide