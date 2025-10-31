# Python_HLS_Downloader
This project displays my simple Python script and showcases my "Understanding of streaming video protocols (HLS)" requirement. Below is a deeper description:

# 🐍 Python HLS Video Downloader

A command-line tool built with Python to download HLS (HTTP Live Streaming) videos from a `.m3u8` manifest file and combine them into a single, playable `.mp4` file.

---

## 🎯 Relevance to Content Distribution

This project was built to demonstrate a practical understanding of the core technologies listed in the **Sr. Content Distribution Engineer** role.

The job description emphasizes the need for a deep **"Understanding of streaming video protocols (HLS)."** This tool is a direct, hands-on demonstration of that skill.

This script proves proficiency in:
* **HLS Protocol:** Understanding how to parse a `.m3u8` manifest (both master and media playlists), identify all required media segments (`.ts` files), and fetch them in order.
* **Python Scripting:** Using Python for automation and tooling, a "Preferred Qualification" for the role.
* **HTTP & Networking:** Managing HTTP requests (`requests`) to download dozens or hundreds of files from a content server.
* **Media Tooling:** Using `ffmpeg` (called from Python) to remux (combine) media segments, a common task in media processing pipelines.
* **Debugging:** Troubleshooting the streaming process from a client's perspective.

---

## ✨ Features

* Parses remote `.m3u8` manifest files.
* Automatically detects and handles master playlists (variant streams) by selecting the first available stream.
* Downloads all individual `.ts` video segments to a temporary directory.
* Uses `ffmpeg` to losslessly combine all segments into a single, standard `.mp4` file.
* Cleans up all temporary segment files after the download is complete.

---

## 🚀 Getting Started

You can run this project in two ways: locally or in a cloud-based dev environment like GitHub Codespaces.

### Method 1: Run in GitHub Codespaces (Recommended)

This is the fastest way to run the script, as it includes `ffmpeg` and `python` in the environment.

1.  Click the **"Code"** button on this repository.
2.  Select the **"Codespaces"** tab and click **"Create codespace on main"**.
3.  Once the environment loads, open a new terminal.
4.  Install the required `ffmpeg` and Python packages:
    ```bash
    sudo apt-get update && sudo apt-get install -y ffmpeg
    pip install -r requirements.txt
    ```
5.  You're ready! Jump to the **Usage** section.

*(**Note:** You will need to create a `requirements.txt` file in your repository with the following content:)*

