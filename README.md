# packora
Gestionnaire graphique de paquets RPM




#!/usr/bin/python3
import sys
import subprocess
import json
from dataclasses import dataclass
from typing import List, Optional

from PySide6.QtWidgets import (
    QApplication, QMainWindow, QWidget, QVBoxLayout, QHBoxLayout,
    QPushButton, QLineEdit, QListWidget, QLabel, QFileDialog,
    QMessageBox, QInputDialog, QProgressDialog, QListWidgetItem,
    QSplitter, QTextEdit
)
from PySide6.QtCore import Qt, QThread, Signal, QObject


# ------------------------------
#   DATA MODEL
# ------------------------------

@dataclass
class PackageInfo:
    name: str
    version: Optional[str] = None
    summary: Optional[str] = None
    repo: Optional[str] = None


# ------------------------------
#   BACKEND RPM / DNF5
# ------------------------------

class RPMBackend:
    def _run(self, cmd: list[str]):
        return subprocess.run(cmd, capture_output=True, text=True)

    def list_installed(self) -> List[PackageInfo]:
        result = self._run(["rpm", "-qa", "--qf", "%{NAME} %{VERSION}-%{RELEASE}\n"])
        pkgs = []
        for line in result.stdout.splitlines():
            parts = line.split(maxsplit=1)
            pkgs.append(PackageInfo(parts[0], parts[1] if len(parts) > 1 else None))
        return pkgs

    def get_details(self, pkg: str) -> str:
        result = self._run(["rpm", "-qi", pkg])
        return (result.stdout or result.stderr or "Aucun détail disponible.").strip()

    def get_requires(self, pkg: str) -> str:
        result = self._run(["rpm", "-qR", pkg])
        return (result.stdout or result.stderr or "Aucune dépendance trouvée.").strip()

    def search_repo(self, query: str) -> List[PackageInfo]:
        result = self._run(["dnf", "search", query, "--json"])
        if result.returncode != 0:
            return []
        data = json.loads(result.stdout or "{}")
        return [PackageInfo(p["name"], summary=p.get("summary")) for p in data.get("packages", [])]

    def list_updates(self) -> List[PackageInfo]:
        result = self._run(["dnf", "check-update", "--json"])
        if result.returncode not in (0, 100):
            return []
        data = json.loads(result.stdout or "{}")
        return [
            PackageInfo(
                name=p["name"],
                version=p["version"],
                repo=p.get("repo")
            )
            for p in data.get("packages", [])
        ]


# ------------------------------
#   GENERIC THREAD WORKER
# ------------------------------

class Worker(QObject):
    finished = Signal(object)
    error = Signal(str)

    def __init__(self, func, *args):
        super().__init__()
        self.func = func
        self.args = args

    def run(self):
        try:
            res = self.func(*self.args)
            self.finished.emit(res)
        except Exception as e:
            self.error.emit(str(e))


class CommandThread(QThread):
    finished = Signal(str, int)

    def __init__(self, cmd):
        super().__init__()
        self.cmd = ["pkexec"] + cmd

    def run(self):
        try:
            result = subprocess.run(self.cmd, capture_output=True, text=True)
            out = (result.stdout or "") + (result.stderr or "")
            self.finished.emit(out.strip(), result.returncode)
        except Exception as e:
            self.finished.emit(str(e), 1)


# ------------------------------
#   MAIN WINDOW
# ------------------------------

class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.backend = RPMBackend()
        self.cache = []
        self.dark = False

        self.setWindowTitle("Packora – Gestionnaire RPM (Complet Amélioré)")
        self.resize(1200, 700)

        # Widgets
        self.search = QLineEdit()
        self.search.setPlaceholderText("Rechercher un paquet…")

        self.list = QListWidget()
        self.details = QTextEdit()
        self.details.setReadOnly(True)

        self.history = QListWidget()

        # Buttons
        self.btn_install_file = QPushButton("Installer un fichier RPM…")
        self.btn_install_repo = QPushButton("Installer depuis les dépôts…")
        self.btn_remove = QPushButton("Supprimer")
        self.btn_update = QPushButton("Mettre à jour")
        self.btn_updates = QPushButton("Voir les mises à jour")
        self.btn_update_all = QPushButton("Tout mettre à jour")
        self.btn_clean = QPushButton("Nettoyer le cache DNF")
        self.btn_requires = QPushButton("Voir les dépendances")
        self.btn_dark = QPushButton("Mode sombre")

        # Layouts
        left = QVBoxLayout()
        left.addWidget(self.search)
        left.addWidget(self.list)
        left_widget = QWidget()
        left_widget.setLayout(left)

        right = QVBoxLayout()
        right.addWidget(QLabel("Détails :"))
        right.addWidget(self.details)
        right.addWidget(QLabel("Historique :"))
        right.addWidget(self.history)

        btns = QVBoxLayout()
        for b in [
            self.btn_install_file, self.btn_install_repo, self.btn_remove,
            self.btn_update, self.btn_updates, self.btn_update_all,
            self.btn_clean, self.btn_requires, self.btn_dark
        ]:
            btns.addWidget(b)
        btns.addStretch()
        right.addLayout(btns)

        right_widget = QWidget()
        right_widget.setLayout(right)

        splitter = QSplitter()
        splitter.addWidget(left_widget)
        splitter.addWidget(right_widget)

        central = QWidget()
        lay = QHBoxLayout()
        lay.addWidget(splitter)
        central.setLayout(lay)
        self.setCentralWidget(central)

        # Signals
        self.search.textChanged.connect(self.filter_list)
        self.list.itemSelectionChanged.connect(self.show_details_async)
        self.btn_install_file.clicked.connect(self.install_rpm)
        self.btn_install_repo.clicked.connect(self.install_from_repo)
        self.btn_remove.clicked.connect(self.remove_pkg)
        self.btn_update.clicked.connect(self.update_pkg)
        self.btn_updates.clicked.connect(self.show_updates_async)
        self.btn_update_all.clicked.connect(self.update_all)
        self.btn_clean.clicked.connect(self.clean_cache)
        self.btn_requires.clicked.connect(self.show_requires_async)
        self.btn_dark.clicked.connect(self.toggle_dark)

        # Load packages
        self.load_installed_async()

    # ------------------------------
    #   DARK MODE
    # ------------------------------

    def toggle_dark(self):
        self.dark = not self.dark
        if self.dark:
            self.setStyleSheet("""
                QWidget { background:#222; color:#eee; }
                QLineEdit, QListWidget, QTextEdit { background:#333; color:#eee; }
                QPushButton { background:#444; color:#eee; }
            """)
        else:
            self.setStyleSheet("")

    # ------------------------------
    #   ASYNC LOAD INSTALLED
    # ------------------------------

    def load_installed_async(self):
        self.list.clear()
        self.list.addItem("Chargement…")

        self.progress = QProgressDialog("Chargement des paquets…", None, 0, 0, self)
        self.progress.setCancelButton(None)
        self.progress.show()

        self.thread = QThread()
        self.worker = Worker(self.backend.list_installed)
        self.worker.moveToThread(self.thread)

        self.thread.started.connect(self.worker.run)
        self.worker.finished.connect(self.load_done)
        self.worker.error.connect(self.load_error)

        self.worker.finished.connect(self.thread.quit)
        self.worker.finished.connect(self.worker.deleteLater)
        self.thread.finished.connect(self.thread.deleteLater)

        self.thread.start()

    def load_done(self, pkgs):
        self.progress.close()
        self.cache = pkgs
        self.refresh_list()
        self.history.addItem(f"{len(pkgs)} paquets chargés.")

    def load_error(self, msg):
        self.progress.close()
        QMessageBox.critical(self, "Erreur", msg)

    # ------------------------------
    #   LIST / FILTER
    # ------------------------------

    def refresh_list(self, pkgs=None):
        self.list.clear()
        pkgs = pkgs or self.cache
        for p in sorted(pkgs, key=lambda x: x.name.lower()):
            item = QListWidgetItem(f"{p.name} ({p.version})")
            item.setData(Qt.UserRole, p.name)
            self.list.addItem(item)

    def filter_list(self):
        q = self.search.text().lower()
        if not q:
            self.refresh_list()
            return
        self.refresh_list([p for p in self.cache if q in p.name.lower()])

    # ------------------------------
    #   DETAILS (ASYNC)
    # ------------------------------

    def show_details_async(self):
        item = self.list.currentItem()
        if not item:
            return
        pkg = item.data(Qt.UserRole)
        self.details.setPlainText("Chargement…")

        self.thread = QThread()
        self.worker = Worker(self.backend.get_details, pkg)
        self.worker.moveToThread(self.thread)

        self.thread.started.connect(self.worker.run)
        self.worker.finished.connect(self.details.setPlainText)
        self.worker.error.connect(lambda e: self.details.setPlainText("Erreur : " + e))

        self.worker.finished.connect(self.thread.quit)
        self.worker.finished.connect(self.worker.deleteLater)
        self.thread.finished.connect(self.thread.deleteLater)

        self.thread.start()

    # ------------------------------
    #   DEPENDENCIES
    # ------------------------------

    def show_requires_async(self):
        item = self.list.currentItem()
        if not item:
            return
        pkg = item.data(Qt.UserRole)
        self.details.setPlainText("Chargement…")

        self.thread = QThread()
        self.worker = Worker(self.backend.get_requires, pkg)
        self.worker.moveToThread(self.thread)

        self.thread.started.connect(self.worker.run)
        self.worker.finished.connect(self.details.setPlainText)
        self.worker.error.connect(lambda e: self.details.setPlainText("Erreur : " + e))

        self.worker.finished.connect(self.thread.quit)
        self.worker.finished.connect(self.worker.deleteLater)
        self.thread.finished.connect(self.thread.deleteLater)

        self.thread.start()

    # ------------------------------
    #   UPDATES
    # ------------------------------

    def show_updates_async(self):
        self.progress = QProgressDialog("Recherche des mises à jour…", None, 0, 0, self)
        self.progress.setCancelButton(None)
        self.progress.show()

        self.thread = QThread()
        self.worker = Worker(self.backend.list_updates)
        self.worker.moveToThread(self.thread)

        self.thread.started.connect(self.worker.run)
        self.worker.finished.connect(self.show_updates_done)
        self.worker.error.connect(self.show_updates_error)

        self.worker.finished.connect(self.thread.quit)
        self.worker.finished.connect(self.worker.deleteLater)
        self.thread.finished.connect(self.thread.deleteLater)

        self.thread.start()

    def show_updates_done(self, updates):
        self.progress.close()
        if not updates:
            QMessageBox.information(self, "Mises à jour", "Aucune mise à jour.")
            return
        text = "\n".join(f"{u.name} → {u.version}" for u in updates)
        QMessageBox.information(self, "Mises à jour disponibles", text)

    def show_updates_error(self, msg):
        self.progress.close()
        QMessageBox.critical(self, "Erreur", msg)

    # ------------------------------
    #   DNF5 COMMANDS
    # ------------------------------

    def run_cmd(self, cmd, msg):
        self.progress = QProgressDialog(msg, None, 0, 0, self)
        self.progress.setCancelButton(None)
        self.progress.show()

        self.thread = CommandThread(cmd)
        self.thread.finished.connect(self.cmd_done)
        self.thread.start()

    def cmd_done(self, out, code):
        self.progress.close()
        if code == 0:
            QMessageBox.information(self, "Succès", out)
        else:
            QMessageBox.critical(self, "Erreur", out)
        self.load_installed_async()

    def install_rpm(self):
        path, _ = QFileDialog.getOpenFileName(self, "Choisir un RPM", "", "*.rpm")
        if path:
            self.run_cmd(["dnf", "install", "-y", path], "Installation…")

    def install_from_repo(self):
        query, ok = QInputDialog.getText(self, "Recherche", "Nom du paquet :")
        if not ok or not query:
            return
        results = self.backend.search_repo(query)
        if not results:
            QMessageBox.information(self, "Aucun résultat", "Aucun paquet trouvé.")
            return
        names = [f"{p.name} – {p.summary}" for p in results]
        choice, ok = QInputDialog.getItem(self, "Résultats", "Choisissez :", names, 0, False)
        if ok:
            pkg = results[names.index(choice)].name
            self.run_cmd(["dnf", "install", "-y", pkg], f"Installation de {pkg}…")

    def remove_pkg(self):
        item = self.list.currentItem()
        if not item:
            return
        pkg = item.data(Qt.UserRole)
        self.run_cmd(["dnf", "remove", "-y", pkg], f"Suppression de {pkg}…")

    def update_pkg(self):
        item = self.list.currentItem()
        if not item:
            return
        pkg = item.data(Qt.UserRole)
        self.run_cmd(["dnf", "upgrade", "-y", pkg], f"Mise à jour de {pkg}…")

    def update_all(self):
        self.run_cmd(["dnf", "upgrade", "-y"], "Mise à jour du système…")

    def clean_cache(self):
        self.run_cmd(["dnf", "clean", "all"], "Nettoyage du cache…")


# ------------------------------
#   MAIN
# ------------------------------

def main():
    app = QApplication(sys.argv)
    win = MainWindow()
    win.show()
    sys.exit(app.exec())


if __name__ == "__main__":
    main()

