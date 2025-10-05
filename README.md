# Git Real-World Mistakes Documentation

This project is a collection of real-world mistakes and challenges that developers face while using Git. It provides explanations and solutions to common problems, along with stories from the internet about how developers have overcome these challenges.

## How to build and view the documentation

1.  **Install Python and pip.**
    You can download Python from [python.org](https://python.org).

2.  **Install MkDocs and the Material theme.**
    ```bash
    pip install mkdocs mkdocs-material
    ```

3.  **Start the local server.**
    Navigate to the `git-mistakes-docs` directory and run the following command:
    ```bash
    mkdocs serve
    ```
    This will start a local server, and you can view the documentation by opening your browser to `http://127.0.0.1:8000`.

4.  **Build the static site.**
    To build the static site, run the following command:
    ```bash
    mkdocs build
    ```
    This will create a `site` directory with the static HTML files.
