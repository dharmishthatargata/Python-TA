# Install pip on Windows

### 1. Install or enable pip

```bash
python -m ensurepip --upgrade
```

### 2. Upgrade pip

```bash
python -m pip install --upgrade pip
```

### 3. Verify pip installation

```bash
python -m pip --version
```

### If `python` is not recognized

Try replacing `python` with `py`:

```bash
py -m ensurepip --upgrade
py -m pip install --upgrade pip
py -m pip --version
```
