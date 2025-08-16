# Local Utilities MCP Tools 🛠️

This project provides a **Model Context Protocol (MCP)** server with simple but powerful utilities for local workflows. It demonstrates how to expose tools that interact directly with the local environment, including note-taking and screenshots.

## 📂 Project Structure

```
.
├── .gitignore
├── .python-version
├── README.md
├── local.py        # MCP tools for reading & writing notes
├── main.py         # Entry point (extend/launch server here)
├── notes.txt       # Local notes storage file
├── pyproject.toml  # Project metadata & dependencies
├── screenshot.py   # MCP tool for capturing screenshots
└── uv.lock         # Lockfile for reproducible environments
```

## ⚡ Features

* **Note Management**

  * `add_note_to_file(content)` → Append text to a local `notes.txt`.
  * `read_notes()` → Read and return all saved notes.

* **Screenshot Capture**

  * `capture_screenshot()` → Takes a screenshot of the current screen and returns it as a compressed JPEG.

* **MCP Integration**

  * Built with **FastMCP**, making the tools easy to extend and integrate.

## 🔧 Usage

1. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Run the MCP server with one of the tools:

   ```bash
   python local.py
   python screenshot.py
   ```

3. Example tool calls:

   ```python
   from local import add_note_to_file, read_notes
   add_note_to_file("Finish MCP README by tonight")
   print(read_notes())
   ```

   ```python
   from screenshot import capture_screenshot
   image = capture_screenshot()
   with open("screenshot.jpg", "wb") as f:
       f.write(image.data)
   ```
