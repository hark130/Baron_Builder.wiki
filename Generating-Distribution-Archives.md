# GENERATING DISTRIBUTION ARCHIVES

## 1. Install Latest Versions

```python3 -m pip install --user --upgrade setuptools wheel```

**Tip:**  IF you have trouble installing these, see the [Installing Packages](https://packaging.python.org/tutorials/installing-packages/) tutorial. 

## 2. Execute Setup

```cd Baron_Builder```

```python3 setup.py sdist bdist_wheel```

**NOTE:**  The ```tar.gz``` file is a [source archive](https://packaging.python.org/glossary/#term-source-archive) whereas the ```.whl``` file is a [built distribution](https://packaging.python.org/glossary/#term-built-distribution). Newer [pip](https://packaging.python.org/key_projects/#pip) versions preferentially install built distributions, but will fall back to source archives if needed. You should always upload a source archive and provide built archives for the platforms your project is compatible with.

## 3. Upload to the Python Package Index

1. Register an account on Test PyPI.  To register an account, go to [https://test.pypi.org/account/register/](https://test.pypi.org/account/register/) and complete the steps on that page.  For more details on Test PyPI, see [Using TestPyPI](https://packaging.python.org/guides/using-testpypi/).

2. Use Twine to Upload the Distribution Packages.

    a. Install Twine:  ```python3 -m pip install --user --upgrade twine```

    b. Run Twine to upload all of the ```dist``` archives:  ```twine upload --repository-url https://test.pypi.org/legacy/ dist/*```

    c. Authenticate

## 4. Install the Newly Uploaded Package

1.  Use [pip](https://packaging.python.org/key_projects/#pip) to install the package and verify it works.
```python3 -m pip install --index-url https://test.pypi.org/simple/ baron_builder```

2.  Test it was correctly installed by importing the module and referencing ```baron_builder``` (see: ```name``` property in [`__init__.py`](https://github.com/hark130/Baron_Builder/blob/wheel/baron_builder/__init__.py))

```
>>> import baron_builder
>>> baron_builder.name
'baron_builder'
```

## 5. Upload to the Real Python Package Index

If you want to upload your package to the real Python Package Index you can do it by registering an account on [https://pypi.org](https://pypi.org) and following the same instructions, however, use ```twine upload dist/*``` to upload your package and enter your credentials for the account you registered on the real PyPI. You can install your package from the real PyPI using ```pip install``` your-package.

**NOTE:**  Steps here are derived from https://packaging.python.org/tutorials/packaging-projects/