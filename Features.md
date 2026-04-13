### 🔍 Scanning & Inventory
- Scans ArcGIS Online/Portal for authoritative content
- Strict validation filters to ensure data integrity
- Incremental updates using change tracking (index-based)
- CSV-based inventory export with comprehensive metadata

### 💾 Flexible Backup Formats
- **Standard ZIP** - Per-item .zip files with full metadata and resources (For offline longterm backups)
- **OCM Per-Item** - Individual .contentexport files for each item (OCM format) - (Updated with the API, First implementation currently with limitations)
- **OCM Batch** - Single .contentexport file containing all items and dependencies (most efficient)

### 🔄 Advanced Restoration
- Supports both .zip and .contentexport formats
- Preserves original metadata and thumbnails
- Handles item-to-item relationships
- Feature layer data restoration with spatial data

### ⚙️ User Interface
- Professional GUI built with Tkinter
- Three-tab workflow: Scan → Backup → Restore
- Real-time progress monitoring and detailed logging
- Configurable backup settings with persistent preferences