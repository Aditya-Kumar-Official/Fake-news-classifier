# Fake News Predictor

A machine-learning and natural-language-processing project designed to
help users assess whether a news article or text may be **fake or
real**. The project includes a Streamlit interface so users can interact
with the predictor through a web browser.

> **Note:** The exact model, training dataset, evaluation scores, and
> supported input format depend on the files included in this
> repository. Update this README if those details change.

## Team Members

| Name | SIC |
|---|---|
| Aditya Kumar | 24BCSF11 |
| Kanha Raheja | 24BCSJ17 |

## Features

-   Streamlit-based user interface.
-   Text processing with NLTK.
-   Python-based machine-learning workflow.
-   Project files for datasets, models, and notebooks.
-   Runs locally on Windows, macOS, and Linux.

## Project structure

The repository is expected to have a structure similar to this:

``` text
fake-news-classification-and-clustering/
│
├── app/
│   └── app.py
├── dataset/
├── models/
├── notebooks/
├── main.ipynb
├── model_comparison.csv
├── requirements.txt
└── README.md
```

Some folders may contain additional files. Keep the repository's
existing structure when running the application.

## Requirements

Install the following before starting:

-   Python (Python 3.10--3.12 is a good starting point for compatibility
    with common data-science packages).
-   Git, if you want to clone the repository.
-   VS Code or another code editor (optional).

Check that Python and pip are available:

``` bash
python --version
python -m pip --version
```

On some systems, use `python3` instead of `python`:

``` bash
python3 --version
python3 -m pip --version
```

## 1. Get the project

### Option A: Clone using Git

Open a terminal and run:

``` bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd fake-news-classification-and-clustering
```

Replace `<YOUR_GITHUB_REPOSITORY_URL>` with the actual GitHub repository
URL. The folder name in `cd` should match the folder created by Git.

### Option B: Download ZIP

1.  Open the repository on GitHub.
2.  Select **Code → Download ZIP**.
3.  Extract the ZIP file.
4.  Open the extracted project folder in VS Code.
5.  Open a terminal in the project root --- the folder containing
    `requirements.txt`.

## 2. Create a virtual environment

A virtual environment keeps this project's Python packages separate from
other projects.

### Windows --- PowerShell

``` powershell
python -m venv .venv
```

Activate it:

``` powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, you can use Command Prompt instead:

``` cmd
.venv\Scripts\activate.bat
```

### macOS

``` bash
python3 -m venv .venv
source .venv/bin/activate
```

### Linux

``` bash
python3 -m venv .venv
source .venv/bin/activate
```

When activation works, you should usually see `(.venv)` at the beginning
of your terminal prompt.

## 3. Install dependencies

Make sure the virtual environment is activated and that your terminal is
in the project root (where `requirements.txt` is located).

### Windows, macOS, and Linux

``` bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If your system uses `python3` instead of `python`, run:

``` bash
python3 -m pip install --upgrade pip
python3 -m pip install -r requirements.txt
```

## 4. Run the application

The Streamlit application file is `app/app.py`. From the project root,
run:

``` bash
python -m streamlit run app/app.py
```

Streamlit will print a local address in the terminal. Open the address
shown there (usually):

``` text
http://localhost:8501
```

To stop the application, return to the terminal and press `Ctrl + C`.

**Important:** This is a Streamlit application. Start it with
`streamlit run`; do not use `uvicorn main:app`.

## 5. Running from VS Code

1.  Open the project folder in VS Code.

2.  Open the integrated terminal using **Terminal → New Terminal**.

3.  Confirm the terminal is in the project root (the folder containing
    `requirements.txt`).

4.  Create and activate the virtual environment using the instructions
    for your operating system above.

5.  Install dependencies using the command in Step 3.

6.  In VS Code, press `Ctrl + Shift + P` (Windows/Linux) or
    `Cmd + Shift + P` (macOS).

7.  Search for **Python: Select Interpreter** and choose the interpreter
    inside `.venv`.

8.  Run:

    ``` bash
    python -m streamlit run app/app.py
    ```

## Troubleshooting

### `requirements.txt` not found

Your terminal is probably not in the project root. Change directory to
the folder containing `requirements.txt`, then rerun the install
command.

### `streamlit` command not found

Activate the virtual environment and run Streamlit through Python:

``` bash
python -m streamlit run app/app.py
```

If Streamlit is not installed in the selected environment, install the
project requirements again:

``` bash
python -m pip install -r requirements.txt
```

### `Could not import module "main"`

That error commonly appears when trying to start this project with an
ASGI command such as `uvicorn main:app`. This project uses Streamlit, so
start it with:

``` bash
python -m streamlit run app/app.py
```

### NLTK resource error (for example, `stopwords`)

If the application reports that the NLTK `stopwords` corpus is missing,
run:

``` bash
python -c "import nltk; nltk.download('stopwords')"
```

Then restart the Streamlit application. If another NLTK resource is
named in the error, download that exact resource as well.

### Wrong Python interpreter in VS Code

Use **Python: Select Interpreter** and choose the `.venv` environment
created for this project. Then open a new terminal and try again.

### Port 8501 is already in use

Run Streamlit on another port:

``` bash
python -m streamlit run app/app.py --server.port 8502
```

Then open `http://localhost:8502`.

## Common command summary

Run these commands from the project root. First create and activate
`.venv` using the instructions for your operating system, then:

``` bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m streamlit run app/app.py
```

## Notes

-   Keep `requirements.txt`, `app/`, and the project's data/model
    folders in their expected locations.
-   Do not commit your virtual environment (`.venv/`) to GitHub.
-   Do not upload private datasets, credentials, API keys, or other
    sensitive files.
-   The prediction is a model-generated assessment, not proof that a
    news story is true or false. Verify important claims with reliable
    sources.

## Contributing

1.  Create a branch for your changes.
2.  Make and test your changes locally.
3.  Commit your changes with a clear message.
4.  Open a pull request describing what changed.

## License

Add the license used by this repository here. If no license has been
selected, do not assume that the project is open-source for reuse.
