# AGOL Backup Utility

A comprehensive backup and restore solution for ArcGIS Online (AGOL) and ArcGIS Portal items. This utility provides three main operations: scanning and cataloging authoritative layers, creating flexible backups in multiple formats, and restoring items from those backups.

![License](https://img.shields.io/badge/license-CC%20BY-blue)
![Python](https://img.shields.io/badge/python-3.13%2B-blue)
![ArcGIS](https://img.shields.io/badge/ArcGIS%20API-2.4.2-green)

## Table of Contents

- [Features](https://github.com/A-Charvin/AGOL-Backup-Utility/wiki/Features)
- [Disclaimer](https://github.com/A-Charvin/AGOL-Backup-Utility/wiki/Disclaimer)
- [System Requirements](#system-requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
  - [GUI Application](#gui-application)
  - [Command-Line Interface](#command-line-interface)
  - [Workflow Overview](#workflow-overview)
- [Components](#components)
  - [Application GUI (`ui.py`)](#application-gui-uipy)
  - [Layer Scanner (`scan.py`)](#layer-scanner-scanpy)
  - [Backup Engine (`backup.py`)](#backup-engine-backuppy)
  - [Restore Module (`restore.py`)](#restore-module-restorepy)
- [Backup Modes](#backup-modes)
- [File Structure](#file-structure)
- [Dependencies](#dependencies)
- [Troubleshooting](#troubleshooting)
- [Performance Considerations](#performance-considerations)
- [License](#license)
- [Contributing](#contributing)
