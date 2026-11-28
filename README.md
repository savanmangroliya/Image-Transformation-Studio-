# Image Transformation Studio

Linear Algebra-based image editor built with **Python, Streamlit, Matrix Operations, Inverse Mapping, SQLite and Data Structures**.

Linear Algebra Project 6 - School of Engineering, JG University (BTech CSE)

## Project overview
Image Transformation Studio is an interactive application that shows how Linear Algebra is used in
digital image processing. Every edit (rotate, flip, shear, scale) is a 3x3 matrix; a chain of edits is
a product of matrices; and the image is rendered with the **inverse** of that product so the output has
no holes. The matrix, determinant, inverse and interpolation code is written **from scratch** and
validated against NumPy/SciPy.

## Problem statement
Photo apps rotate, flip, shear and resize pictures. A digital image is a grid of
pixels and every one of these edits moves pixels according to a **matrix**. Moving
each input pixel forward leaves holes, so professional tools go backwards: for each
**output** pixel they use the **inverse matrix** to find the input pixel it came from.

This app lets a user upload a grayscale or colour image, apply rotation (any angle),
horizontal/vertical flip, shear and scaling, see before/after, undo/redo, and save
the whole chain of edits in a database so a session can be reopened.

## Features
- Upload grayscale or colour images (PNG, JPG, JPEG, BMP, WebP; downscaled to 1024 px on the long side) or use the built-in sample image.
- Rotate by any angle; horizontal and vertical flip; shear (x and y); scale (x and y).
- Before / after preview, with optional canvas expansion to fit the result.
- Nearest-neighbour and bilinear interpolation.
- **Undo / redo** of every edit.
- **Save and reopen sessions** (image + edit chain + undo/redo state) using SQLite.
- Save rendered results and download them as PNG.
- Rejects zero-determinant (non-invertible) edits.
- Educational tabs: *Why inverse mapping?* (forward vs inverse), *Zero determinant*, and *Batch (queue)* processing.

## Technology stack
| Area | Tools |
| --- | --- |
| Language | Python 3 |
| UI | Streamlit |
| Numerics / images | NumPy, Pillow (file I/O and downscaling only), Matplotlib (figures) |
| Storage | SQLite (`sqlite3` from the standard library) |
| Testing | pytest, SciPy (reference implementation for validation only) |

## Repository structure
```text
image-transformation-studio/
├── app/                  Streamlit UI and editor logic
│   ├── app.py            Streamlit interface
│   ├── session.py        EditorSession: apply / undo / redo / reopen
│   ├── chain.py          edit -> matrix, chain of edits -> one matrix
│   ├── batch.py          batch processing with a FIFO queue
│   └── imageio.py        image loading, PNG bytes, sample image
├── math_engine/          From-scratch linear algebra
│   ├── matrix.py         multiply, determinant, inverse
│   ├── transforms.py     rotation, flips, shear, scale, composition
│   └── warp.py           inverse mapping, interpolation, forward warp (for comparison)
├── ds/                   Data structures
│   ├── stack.py          Stack (linked list)
│   └── fifo_queue.py     FifoQueue (linked list)
├── db/                   SQLite layer
│   ├── schema.sql        3 tables
│   ├── queries.sql       example queries
│   ├── database.py       Database class
│   └── sample_data/sample.png
├── tests/                Unit tests + validation_results.md
├── report/               REPORT_TEMPLATE.md and figures/
├── demo_outputs.py       Regenerates figures and the validation table
├── requirements.txt
├── pytest.ini
└── README.md
```

| Folder | Contents |
| --- | --- |
| `math_engine/` | **From scratch**: matrix multiply, determinant, inverse, transformation matrices, composition, inverse mapping with nearest/bilinear interpolation |
| `db/` | `schema.sql` (3 tables), `database.py` (SQLite), `queries.sql`, `sample_data/` |
| `ds/` | `Stack` (undo/redo) and `FifoQueue` (batch processing), both on linked lists |
| `app/` | Streamlit UI (`app.py`), editor session logic, batch processing, image I/O |
| `tests/` | unit tests + `validation_results.md` |
| `report/` | `REPORT_TEMPLATE.md` and `figures/` for the final PDF report |

## Installation
Developed and tested on Python 3.12 (other Python 3 versions were not tested).
```bash
git clone https://github.com/<your-username>/image-transformation-studio.git
cd image-transformation-studio
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## How to run
```bash
streamlit run app/app.py          # start the studio
python demo_outputs.py            # regenerate figures + validation table
```
Run every command from the project root. The session database defaults to `/tmp/studio.db`;
set the `STUDIO_DB_PATH` environment variable to store it elsewhere (for example `STUDIO_DB_PATH=studio.db`).

## How to run the tests
```bash
pytest                            # run the tests (48)
```
`scipy` is only needed by the tests (it is used as a reference to validate the from-scratch code).

## Where Linear Algebra is used
| Concept | Where in the code | Why |
| --- | --- | --- |
| Linear transformations / matrices | `math_engine/transforms.py` | Each edit is a 3x3 matrix (homogeneous coordinates) acting on [x, y, 1] |
| Matrix multiplication | `matrix.mat_mul`, `transforms.compose` | A chain of edits = a product of matrices; order matters |
| Inverse | `matrix.inverse`, `warp.inverse_warp` | Output pixel -> input pixel without holes; undo = multiply by inverse |
| Determinant | `matrix.determinant`, `transforms.describe_determinant` | Sign = flip, magnitude = area scaling, zero = collapse (not invertible) |

## Database design
SQLite, created automatically from `db/schema.sql` on first run. A *session* is an image plus its chain of edits.

| Table | Purpose | Key columns |
| --- | --- | --- |
| `images` | One row per uploaded image | `id`, `name`, `width`, `height`, `mode` (`L` or `RGB`), `data` (original PNG bytes) |
| `transforms_applied` | The ordered chain of edits | `image_id` (FK), `step_no`, `name`, `params` (JSON), `matrix` (JSON 3x3), `determinant`, `undone` (1 = on the redo stack) |
| `results` | Rendered outputs the user saved | `image_id` (FK), `interpolation`, `out_width`, `out_height`, `matrix`, `data` (PNG bytes) |

Foreign keys use `ON DELETE CASCADE`, `UNIQUE (image_id, step_no)` keeps the chain ordered, and `CHECK` constraints restrict `mode`, `interpolation` and `undone`.
Example reporting queries are in `db/queries.sql`.

## Data structures used
| Structure | Implementation | Used for |
| --- | --- | --- |
| **Stack** (LIFO) | Singly linked list, `ds/stack.py` | Undo stack and redo stack |
| **Queue** (FIFO) | Linked list, `ds/fifo_queue.py` | Batch processing of several images in order |
| Matrices | Lists of lists (from scratch) + NumPy arrays for pixels | Transformations and image data |

## Design notes
* The **original image is never modified**. All edits are multiplied into one matrix and the original is
  warped once, so quality does not degrade with each edit.
* Every edit is applied about the **image centre** (translate to origin, apply, translate back).
* An edit with det = 0 is rejected (it would destroy information and has no inverse).
* Undo uses a **Stack**. Redo also uses a Stack, because redo must restore the most recently undone edit
  first (a FIFO queue would restore them in the wrong order). The **Queue** is used for batch processing.
* Pillow is used only to read, write and downscale image files (uploads are limited to 1024 px on the long side).

## Screenshots and figures
Figures generated by `demo_outputs.py` (stored in `report/figures/`):

**1. Chain of transformations and undo**

![Chain of transformations and undo](report/figures/1_chain_and_undo.png)

**2. Zero determinant - information is lost, no inverse**

![Zero determinant](report/figures/2_zero_determinant.png)

**3. Inverse mapping leaves no holes**

![Inverse mapping, no holes](report/figures/3_inverse_mapping_no_holes.png)

Validation of the from-scratch code against NumPy is in [`tests/validation_results.md`](tests/validation_results.md).
Add screenshots of the running app (Studio tab, "Why inverse mapping?" tab, "Zero determinant" tab) in `report/figures/` if desired.

## Contributors
| Name | Role | GitHub |
| --- | --- | --- |
| _Contributor name_ | _Role (e.g. math engine)_ | _@username_ |
| _Contributor name_ | _Role (e.g. Streamlit UI)_ | _@username_ |
| _Contributor name_ | _Role (e.g. database and tests)_ | _@username_ |

## License
No license has been chosen yet. Add a `LICENSE` file before reuse by others.
