The models are implemented in the following Jupyter Notebooks in the _notebooks_ folder of the repository:

| Notebook | Contents |
| ---| ---|
| maths.ipynb | Core mathematics for the log spiral and conical helix |
| shell_growth_2d.ipynb | 2D test plots of the log spiral and conical helix |
| shell_growth_3d.ipynb | 3D shell model builder |

The core mathematics notebook is referenced by the others and is not intended to be run independently. To run the 3D shell builder, first create a virtual environment. From the root of the project:

```bash
python -m venv venv
. venv/bin/activate
pip install --upgrade pip
pip install -e .
```

These commands are valid for Mac and Linux but will need modification for Windows.

Once the environment has been built, use Visual Studio Code to load the _shell_growth_3d.ipynb_ notebook and locate the final cell:

```python
NAME="ammonite"
main(NAME)
```

_NAME_ should be set to the name of one of the preset shell configuration files in the data folder.

Once the preset name has been set, run the notebook. You may be prompted to select the Python virtual environment created, above.

Once the notebook has completed, 3D chart windows for the non-transparent shell and, if configured in the preset file, the "cut-away" view with a transparent shell will be displayed under the final cell of the notebook.