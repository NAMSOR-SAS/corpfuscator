# Publishing to PyPI

This guide explains how to publish the `corpfuscator` package to PyPI.

## Prerequisites

Install build and upload tools:

```bash
pip install build twine
```

## Build the Package

From the project root directory:

```bash
python -m build
```

This creates distribution files in `dist/`:
- `corpfuscator-X.X.X-py3-none-any.whl` (wheel)
- `corpfuscator-X.X.X.tar.gz` (source distribution)

## Configure PyPI Credentials

### Create API Tokens

1. **Test PyPI**: https://test.pypi.org/manage/account/token/
2. **Production PyPI**: https://pypi.org/manage/account/token/

### Configure ~/.pypirc

Create or edit `~/.pypirc`:

```ini
[distutils]
index-servers = 
    pypi
    testpypi

[pypi]
username = __token__
password = pypi-YOUR_PRODUCTION_TOKEN_HERE

[testpypi]
repository = https://test.pypi.org/legacy/
username = __token__
password = pypi-YOUR_TEST_TOKEN_HERE
```

## Upload to PyPI

### Test PyPI (recommended first)

```bash
python -m twine upload --repository testpypi dist/*
```

Test installation from Test PyPI:

```bash
pip install --index-url https://test.pypi.org/simple/ corpfuscator
```

### Production PyPI

```bash
python -m twine upload dist/*
```

## Verify Installation

After upload, verify the package installs correctly:

```bash
pip install corpfuscator>=0.1.0
```

Or add to `requirements.txt`:

```
corpfuscator>=0.1.0
```

## Releasing New Versions

1. Update `version` in `pyproject.toml`
2. Clean old builds: `rm -rf dist/`
3. Build: `python -m build`
4. Upload: `python -m twine upload dist/*`

## Package URLs

- **PyPI**: https://pypi.org/project/corpfuscator/
- **Test PyPI**: https://test.pypi.org/project/corpfuscator/
- **GitHub**: https://github.com/NAMSOR-SAS/corpfuscator
