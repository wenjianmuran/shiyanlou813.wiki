## 环境搭建

安装qtcreator:```sudo apt install qtcreator```

安装PyQt5:```pip install PyQt5```

## 基础入门

```python
import sys
from PyQt5 import uic, QtWidgets

# 从ui文件加载界面
(form_class, qtbase_class) = uic.loadUiType('mainwindow.ui')


class MainWindow(form_class, qtbase_class):
  def __init__(self):
    super(MainWindow, self).__init__()
    self.setupUi(self)


if __name__ == "__main__":
  app = QtWidgets.QApplication(sys.argv)
  ui = MainWindow()
  ui.show()
  sys.exit(app.exec_())
```

**事件绑定**

```
self.控件名.事件.connect(self.方法名)
```

如：

```python
self.pushButton.clicked.connect(self._showpic)
```

**使用QLabel显示图片**

QLabel只能识别PyQt下面QPixmap格式的图片

```python
pixmap = QtGui.QPixmap()
pixmap.loadFromData(pic)
self.label.setPixmap(pixmap)
```

**使用QTableWidget**

`setColumnCount`、`setRowCount`：设置列数和行数

`setCellWidget`:设置单元格控件

```c++
void QTableWidget::setCellWidget(int row, int column, QWidget *widget)
```

可以把QTableWidget理解为有很多可以放置Widget的格子，这些格子是表格布局。

