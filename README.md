import sys
from PyQt5.QtCore import *
from PyQt5.QtWidgets import *
from PyQt5.QtWebEngineWidgets import *

class Navegador(QMainWindow):
    def __init__(self):
        super().__init__()
        self.setWindowTitle('Mi Navegador Simple')
        self.setGeometry(100, 100, 1200, 800)

        # Crear widget central
        self.browser = QWebEngineView()
        self.setCentralWidget(self.browser)

        # Barra de navegación
        nav_bar = QToolBar()
        self.addToolBar(nav_bar)

        # Botón atrás
        back_btn = QAction('Atrás', self)
        back_btn.triggered.connect(self.browser.back)
        nav_bar.addAction(back_btn)

        # Botón adelante
        forward_btn = QAction('Adelante', self)
        forward_btn.triggered.connect(self.browser.forward)
        nav_bar.addAction(forward_btn)

        # Botón recargar
        reload_btn = QAction('Recargar', self)
        reload_btn.triggered.connect(self.browser.reload)
        nav_bar.addAction(reload_btn)

        # Barra de URL
        self.url_bar = QLineEdit()
        self.url_bar.returnPressed.connect(self.navegar_a_url)
        nav_bar.addWidget(self.url_bar)

        # Actualizar barra de URL cuando cambia la página
        self.browser.urlChanged.connect(self.actualizar_url)

        # Cargar página inicial
        self.browser.setUrl(QUrl('https://www.google.com'))

    def navegar_a_url(self):
        url = self.url_bar.text()
        if not url.startswith('http'):
            url = 'http://' + url
        self.browser.setUrl(QUrl(url))

    def actualizar_url(self, q):
        self.url_bar.setText(q.toString())

if __name__ == '__main__':
    app = QApplication(sys.argv)
    ventana = Navegador()
    ventana.show()
    sys.exit(app.exec_())
