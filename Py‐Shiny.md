# Py-Shiny

**Py-Shiny** is a framework for building interactive web applications in pure Python using the [Shiny](https://shiny.posit.co/py/) library by Posit.

## What is Py-Shiny?

Py-Shiny is a Python port of R's popular Shiny framework. You create web-based dashboards and applications **without needing to write JavaScript or HTML/CSS**.

If you know Python, you can build powerful, reactive, and interactive apps in minutes.

## Key Features

- **Reactive Programming Model:** Build apps using reactive expressions and UI bindings.

- **Native Python:** No need for HTML or JS (though you can integrate if you want to).

- **Data-Focused:** Seamlessly integrate with Pandas, Plotly, Matplotlib, Altair, and other Python data tools.

- **Mapping Support**: Create maps with ipyleaflet that can respond to user interactions.

- **Easy Deployment:** Run locally, on servers, or deploy to WFRC's shiny app webspace.

> Reactive programming connects inputs (like widgets) and outputs (like charts, text, or maps) so that when users interact with widgets (e.g., sliders, dropdowns, maps), the underlying data updates, and any connected UI elements update automatically (e.g., graphs refresh, tables re-calculate). No need for manual callbacks or refresh logic...it's all reactive.


## Getting Started

To install Py-Shiny:

```bash
pip install shiny
```

A minimal `app.py`:

```python
from shiny import App, ui, render

app_ui = ui.page_fluid(
    ui.input_slider("n", "Number of bins", 10, 100, 20),
    ui.output_text_verbatim("txt")
)

def server(input, output, session):
    @output
    @render.text
    def txt():
        return f"Selected: {input.n()} bins"

app = App(app_ui, server)
```

Run your first app:

```bash
shiny run --reload app.py
```

## Visual Studio Code Extension

In Visual Studio Code, you can install the [Shiny extension] (https://marketplace.visualstudio.com/items?itemName=Posit.shiny)

- **Run & Preview Apps**: Launch Shiny apps directly in VS Code with built-in preview panel.
- **Hot Reloading**: Automatically reloads the app on code changes.
- **Intellisense Support**: Autocompletion and tooltips for Shiny functions (`input`, `output`, `render`, etc.).
- **Easy Debugging**: One-click run/debug for Shiny apps from the editor.
- **App Detection**: Identifies files containing Shiny `App()` instances and adds Run buttons.
- **Environment Help**: Prompts to install missing Shiny dependencies.
- **Markdown & HTML Support**: Syntax highlighting for UI code that mixes Python with HTML/Markdown.

## File Structure Recommendation

```
my-shiny-app/
│
├── app.py
├── data/
│   └── sample.csv
├── static/
│   └── style.css
└── utils/
    └── helpers.py
```

## Development Tips

- Use `@render.plot`, `@render.text`, `@render.table`, etc. for output bindings.
- Use `reactive.value()` or `reactive.effect()` for custom logic.
- Structure code into UI, server, and utility functions for clarity.

## Helpful Resources

- <a href="https://shiny.posit.co/py/docs/overview.html" target="_blank">Py-Shiny Overview</a>
- <a href="https://shiny.posit.co/py/templates/" target="_blank">Py-Shiny Templates</a>
- <a href="https://shiny.posit.co/py/gallery/" target="_blank">Py-Shiny Gallery</a>
- <a href="https://rstudio.github.io/cheatsheets/html/shiny-python.html" target="_blank">Shiny Cheat Sheet</a>

## Contribution Guidelines

- Follow internal Python style guide (PEP8).
- Keep UI components modular.
- Document functions with docstrings.
- Commit often; test locally before pushing.


## Step-by-Step: Connect to WFRC ShinyApps.io Account in Python

**1. Install rsconnect-python: `pip install rsconnect-python`**

**2. Get Your Account Info from ShinyApps.io**

- Go to https://www.shinyapps.io/
- Log in to your account (shared wfrc account, see Chris for login information)
- Click your username → "Tokens"
- Click "Show" next to your token and secret
- Click the "With Python" tab
- Click Copy to clipboard 

The token should look something like this: 

```
    rsconnect add --account <your-account-name> \
                  --name <a-nickname-for-your-account> \
                  --token <your-token> \
                  --secret <your-secret>
```

**3. Set Up the Account in Python**

In your terminal paste and run the connect script from previous step. This creates a local config file storing your credentials securely.

**4. Deploy Your App**

Assuming your Py-Shiny app is in a folder (e.g., myapp/) and has an app.py, use the following syntax:

`rsconnect deploy shiny myapp/ --name my-first-app --title "My First Py-Shiny App"`

Options:

`--name`: the app's unique ID on ShinyApps.io (in URL)

`--title`: display title of the app

You can add `--python app.py` if the file name is something different.

Your app should now be live at: `https://wfrc.shinyapps.io/<your-app-name>`



# Some WFRC Shiny Apps

[2023 Utah Household Travel Survey](https://wfrc.shinyapps.io/2023-utah-household-travel-survey/)

[Bus Speeds Viewer](https://wfrc.org/bus-speeds-viewer/)

[CRT Boardings and Alightings](https://wfrc.shinyapps.io/apc-obs-board-alight/)

