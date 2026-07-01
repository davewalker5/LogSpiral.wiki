## Entry-Point Notebooks

The entry-points for running the models are implemented in the following Jupyter Notebooks in the _notebooks_ folder of the repository:

| Notebook                    | Contents                                                                                                |
| --------------------------- | ------------------------------------------------------------------------------------------------------- |
| animated_render.ipynb       | Build a 3D shell and render a movie of its growth to the _movies_ folder                                |
| generate_shell_meshes.ipynb | Pre-generate shell, chamber septa and siphuncle meshes for all presets for the morphospace explorer     |
| interactive_render.ipynb    | Build a 3D shell and render in-notebook interactive views                                               |
| schematic_render.ipynb      | Build a 3D wireframe render of shell growth illustrating sweeping of the aperture along the growth path |
| static_render.ipynb         | Build a 3D shell and render static images of it to the _renders_ folder from differing viewpoints       |

## Virtual Environment

To run the 3D shell builder, first create a virtual environment. From the root of the project:

```bash
python -m venv venv
. venv/bin/activate
pip install --upgrade pip
pip install -e .
```

These commands are valid for Mac and Linux but will need modification for Windows.

## Running a Notebook

Once the environment has been built, use Visual Studio to load the rendering notebook of interest and locate the final cell. The contents differ between the notebooks but all of them define the name of the preset to render, for example:

```python
NAME="ammonite"
```

Change this to the name of the preset shell configuration file of interest. The presets are held in the data folder.

Once the preset name has been set, run the notebook. You may be prompted to select the Python virtual environment created, above.

## Image Export

The shell rendering pipeline uses Plotly for visualisation and Kaleido for image export. Kaleido renders figures using a local Chrome/Chromium engine before capturing the final image.

Consequently, systems generating PNG renders must have Google Chrome (or a compatible Chromium browser) installed. During export, Chrome may briefly appear in the dock, task list, or process monitor. This behaviour is expected and forms part of the rendering process.

This dependency affects only static image generation and animated shell growth generation (see below). Interactive notebook visualisations remain available without image export support.

## Animated Shell Growth

Animated shell growth works by first exporting each growth frame to an image file and then using ffmpeg to stitch the individual frames together to create a move.

Consequently, it has the same requirements as _Image Export_, above, and additionally requires that ffmpeg is installed.

Note that exporting an animation of shell growth can take some time.