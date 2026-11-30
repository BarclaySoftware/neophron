# Build Neophron from Python source code
Below are the steps you need to take in order to build Neophron on your host system. For official Windows binaries, visit the Neophron website. Users of macOS and Linux must build the apps from source on their own machines at this time.

## Windows
```python
pip install pyinstaller wxPython fonttools pillow cairosvg
python -c "import cairosvg, io; from PIL import Image; png = cairosvg.svg2png(url='icons/app.svg', output_width=256, output_height=256); Image.open(io.BytesIO(png)).convert('RGBA').save('icons/app.ico', sizes=[(256,256),(128,128),(64,64),(48,48),(32,32),(16,16)])"
pyinstaller --noconfirm --clean kinowright.spec
```

## macOS
```python
pip3 install pyinstaller wxPython fonttools pillow cairosvg
python3 -c "import cairosvg, io; from PIL import Image; png = cairosvg.svg2png(url='icons/app.svg', output_width=1024, output_height=1024); Image.open(io.BytesIO(png)).convert('RGBA').save('icons/app.icns')"
pyinstaller --noconfirm --clean neophron.spec
```

## Linux
```python
sudo apt install libgtk-3-dev libsdl2-dev   # wxPython build deps; or use a prebuilt wheel for your distro
pip3 install pyinstaller wxPython fonttools
pyinstaller --noconfirm --clean neophron.spec
```