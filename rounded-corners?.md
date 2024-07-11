![Logo](https://github.com/boyratata/Vancex.github.io/blob/main/img/red.png)

# Rounded Corners in Your Code

pizzaboxer edited this page yesterday · 75 revisions

## Introduction

This section provides an overview of how rounded corners are implemented in your codebase.

## Implementation Details

- Using [PySide6](https://pypi.org/project/PySide6/) ➔
- CSS Styling [➔](#css-styling)
- Handling Different Resolutions [➔](#handling-different-resolutions)

### handling-different-resolutions

```python
# Example Python code for rounded corners using PySide6
from PySide6 import QtWidgets, QtGui, QtCore

class RoundedWidget(QtWidgets.QWidget):
    def __init__(self):
        super().__init__()

    def paintEvent(self, event):
        painter = QtGui.QPainter(self)
        painter.setRenderHint(QtGui.QPainter.Antialiasing)

        rect = self.rect()
        painter.fillRect(rect, self.palette().color(QtGui.QPalette.Window))

    def resizeEvent(self, event):
        radius = 10
        self.update_mask(radius)

    def update_mask(self, radius):
        mask_region = self.rounded_mask(self.size(), radius)
        self.setMask(mask_region)

    def rounded_mask(self, size, radius):
        path = QtGui.QPainterPath()
        path.addRoundedRect(QtCore.QRectF(0, 0, size.width(), size.height()), radius, radius)
        return QtGui.QRegion(path.toFillPolygon().toPolygon())
```

```css
/* Example CSS for rounded corners */
background-color: #1C1C1C;
color: #FFFFFF;
font-size: 14px;
border-radius: 10px;
```
