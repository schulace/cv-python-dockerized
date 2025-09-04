# Dockerized CV Environment

This repository is the basis of a vscode dev container for working
with images for a computer vision class. It requires Docker to
be installed on the user's system.

## Usage

1. clone this repository and open it with visual studio code
2. install the dev containers extension for vscode
3. open the command palate, and search for `Dev Containers: Reopen in Container`
4. Create a new file with the `ipynb` extension, open it, and click
   `select kernel -> existing jupyter server` and enter `http://127.0.0.1:8888` as the URL.

You can now run your notebook without having to install python or
anaconda locally.
