# DataRate UI System

## Overview

DataRate is a Streamlit application. The main entry point is `app.py`. Streamlit builds the interface from Python code and reruns the script whenever the user interacts with a widget such as an uploader, radio button, tab, or action button.

```mermaid
flowchart TD
    A[User opens app] --> B[Initialize session state]
    B --> C[Render sidebar]
    C --> D{Choose data source}
    D --> E[Local uploader]
    D --> F[Google Drive browser]
    E --> G[Load dataset]
    F --> G
    G --> H[Store dataset in session_state]
    H --> I[Select active dataset]
    I --> J{Dataset type}
    J --> K[Tabular analysis]
    J --> L[Image analysis]
    K --> M[Metrics, charts, score, cleaning]
    L --> N[Thumbnails, quality checks, score, fixes]
```

## 1. Page and Visual Design

The application configures Streamlit with:

- Wide page layout
- Expanded sidebar
- Custom page title and icon
- Dark gradient background
- Inter font loaded from Google Fonts
- Hidden Streamlit menu, toolbar, and footer

The CSS is inserted with:

```python
st.markdown(..., unsafe_allow_html=True)
```

The design uses custom CSS selectors targeting Streamlit components, including:

- `[data-testid="stSidebar"]` for the sidebar
- `[data-testid="stMetric"]` for metric cards
- `.stTabs` for analysis tabs
- `.stButton` for buttons
- `[data-testid="stExpander"]` for expandable sections

The visual style is a dark analytics dashboard with purple and indigo accents, glass-like panels, rounded borders, shadows, gradient buttons, and green success actions.

Custom HTML classes are also used:

- `.section-card`
- `.dataset-pill`
- `.grade-badge`
- `.feature-card`
- `.thumb-card`

## 2. Session State

At startup, `app.py` initializes `st.session_state`:

```python
_DEFAULTS = {
    "datasets": {},
    "active_dataset": None,
    "drive_folder_stack": [],
    "drive_current_folder_id": "root",
    "drive_items": [],
    "gauth": None,
    "gdrive": None,
    "working_df": None,
    "working_df_source": None,
}
```

This is important because Streamlit reruns the Python script after interactions. Normal local variables disappear during a rerun, but values in `st.session_state` remain.

The session state stores:

- Uploaded datasets
- The currently active dataset
- Google Drive authentication
- Google Drive folder navigation
- The editable working copy used by Quick Clean

## 3. Sidebar Workflow

The sidebar is rendered inside:

```python
with st.sidebar:
```

It contains:

1. Application title and description
2. Data source radio button
3. Local upload interface or Google Drive browser
4. Active dataset selector

The source choice controls which UI appears:

```python
source = st.radio(
    "Data Source",
    options=["Local Upload", "Google Drive"],
)
```

When the user selects **Local Upload**, `src/sources/local_source.py` displays `st.file_uploader`.

When the user selects **Google Drive**, `src/sources/drive_source.py` displays authentication and folder navigation controls.

## 4. Loading Local Datasets

The local uploader supports:

- CSV files
- TSV files
- ZIP files
- JPG, JPEG, PNG, BMP, WEBP, and other image formats

CSV files are parsed with pandas and stored as:

```python
st.session_state["datasets"][filename] = dataframe
```

ZIP files are inspected to determine whether they contain:

- CSV files
- Image files
- Both

Each loaded dataset receives a unique name. If two files have the same filename, the application creates a collision-safe name such as:

```text
data_local_1.csv
data_drive_1.csv
images_img_1.zip
```

Image loading is implemented in `src/sources/image_source.py`. Images are represented by `ImageDataset` and `ImageEntry` objects rather than pandas DataFrames.

For image ZIP files, immediate parent folders become class labels:

```text
cats/cat1.jpg       -> label: cats
dogs/dog1.jpg       -> label: dogs
```

Flat ZIP files use the label `unlabelled`.

## 5. Google Drive Interaction

The Google Drive interface uses PyDrive2.

When the user clicks **Connect to Google Drive**:

1. OAuth authentication starts.
2. `client_secrets.json` is used for first-time authentication.
3. Credentials are cached in `mycreds.txt`.
4. The root Drive folder is listed.
5. Folder and CSV information is stored in session state.

The user can then:

- Open folders
- Go back using the Back button
- Load CSV files
- Refresh folder contents
- Disconnect from Drive

Each button changes session state and calls `st.rerun()` so the interface immediately reflects the new state.

## 6. Dataset Selector

The dataset selector is implemented in `src/ui/dataset_selector.py`.

It reads all loaded datasets from:

```python
st.session_state["datasets"]
```

The selector shows:

- `📊` for pandas DataFrames
- `🖼️` for image datasets

When the user selects a dataset, its name is saved as:

```python
st.session_state["active_dataset"]
```

The function `get_active_dataset()` then returns:

```python
(dataset, dataset_name)
```

The main application uses the dataset type to choose the correct interface.

## 7. Routing Between Tabular and Image UIs

The main routing logic is:

```python
if isinstance(dataset, pd.DataFrame):
    # Tabular analysis
elif isinstance(dataset, ImageDataset):
    # Image analysis
```

If no dataset is loaded, the user sees the welcome screen with feature cards explaining the available functionality.

Once a dataset is loaded, the application displays a dataset pill and the relevant analysis tabs.

## 8. Tabular Interface

For DataFrames, the interface has six tabs:

- Overview
- Missing Values
- Duplicates
- Full Report
- Score
- Quick Clean

### Overview

The Overview tab displays:

- Row count
- Column count
- Missing cells
- Duplicate rows
- Memory usage
- Data types
- Null counts
- Unique values
- Raw data preview

### Missing Values

The Missing Values tab calculates missing values using pandas and displays:

- A summary table
- A Plotly bar chart
- Missing percentages per column

### Duplicates

The Duplicates tab uses:

```python
df.duplicated()
```

It reports the number of duplicate rows and displays a preview.

### Full Report

The Full Report tab is generated only after the user clicks **Generate Report**. The report includes:

- Numeric histograms
- Correlation heatmap
- Categorical top-value charts
- Downloadable summary statistics

The report-ready state is stored in session state, so it remains visible after reruns.

## 9. Score System

The scoring logic is separated into `src/scoring.py`.

For tabular data, the score starts at 100 and subtracts penalties for:

- Missing values
- Duplicate rows
- Constant columns
- Mixed-type columns
- Outliers
- High-cardinality text columns

The final score is converted to a grade:

- A: 90–100
- B: 75–89
- C: 60–74
- D: 40–59
- F: below 40

The Score tab displays:

- A Plotly gauge chart
- Score out of 100
- Letter grade
- Penalty breakdown
- Grade reference

The score is calculated from the original DataFrame, not the modified Quick Clean working copy.

## 10. Quick Clean Behavior

When a DataFrame becomes active, the app creates a separate working copy:

```python
st.session_state["working_df"] = df.copy()
```

This protects the original uploaded dataset.

Quick Clean supports:

- Dropping duplicate rows
- Filling numeric missing values with the median
- Filling categorical missing values with the mode
- Resetting the working copy
- Downloading the cleaned CSV
- Previewing the cleaned data

Changes are cumulative within the current session. After an action:

1. The working DataFrame is updated.
2. It is saved to session state.
3. `st.rerun()` refreshes the metrics and preview.

Switching to another dataset resets the working copy to that dataset.

## 11. Image Interface

Image datasets have a separate set of tabs:

- Overview
- Quality Issues
- Duplicates
- Score
- Quick Fix

The Overview tab displays:

- Total images
- Valid images
- Corrupt images
- Number of classes
- Total file size
- Class distribution chart
- Resolution scatter plot
- Thumbnail grid

Image quality checks include:

- Corrupt or unreadable files
- Low-resolution images below `64 x 64`
- Blank images
- Duplicate images
- Class imbalance

Thumbnails are converted to Base64 and embedded directly into custom HTML so they can be displayed in the Streamlit page.

## 12. How the UI Reacts to Users

Streamlit uses a rerun-based interaction model:

- Selecting a radio button reruns the script.
- Uploading a file reruns the script.
- Clicking a button reruns the script.
- Changing the active dataset reruns the script.
- Session state restores the current application state during the rerun.
- `st.rerun()` is used explicitly after important mutations.
- `st.spinner()` shows progress during loading, authentication, scoring, and report generation.
- `st.success()`, `st.warning()`, `st.error()`, and `st.info()` provide immediate feedback.
- `st.download_button()` sends generated CSV or ZIP content to the browser.

In short, the UI is declaratively rebuilt on every interaction, while `st.session_state` provides the persistence needed to make it feel like a continuous application.
