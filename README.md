# Extract and Convert to FLAC 🎵📦

A powerful wrapper script that combines archive extraction and audio conversion into a single command. Extract compressed archives and automatically convert all audio files to high-quality FLAC format in one go!

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-Support-yellow?logo=buy-me-a-coffee)](https://buymeacoffee.com/succinctrecords)

## ✨ Features

- 🔄 **Two-in-One**: Extracts archives AND converts audio in a single command
- 🎯 **Automatic Directory Navigation**: Intelligently finds and processes extracted folders
- 🎵 **Universal Audio Support**: Converts M4A, MP3, WAV, AAC, OGG, OPUS, and more to FLAC
- 📦 **Universal Archive Support**: Handles ZIP, TAR, RAR, 7Z, and more
- 🗑️ **Smart Cleanup**: Optional deletion of original files and archives
- 🔓 **Auto Permissions**: Sets 777 permissions on all output
- 🎨 **Beautiful Output**: Colorful, step-by-step progress indicators
- ⚡ **Batch Processing**: Process multiple archives at once

## 📋 Prerequisites

This wrapper script requires two other tools to be installed first:

1. **[Universal Extractor](https://github.com/WB2024/Universal-Extractor-.git)** - For extracting archives
2. **[Convert Audio to FLAC](https://github.com/WB2024/Convert-Audio-to-FLAC.git)** - For audio conversion

## 🚀 Installation

### Step 1: Install Prerequisites

First, install the required system packages:

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install ffmpeg unrar p7zip-full python3
```

**macOS (using Homebrew):**
```bash
brew install ffmpeg unrar p7zip python3
```

### Step 2: Install Universal Extractor

```bash
# Clone the repository
git clone https://github.com/WB2024/Universal-Extractor-.git
cd Universal-Extractor-

# Install the script
sudo cp extractfile /usr/local/bin/
sudo chmod +x /usr/local/bin/extractfile

# Verify installation
extractfile --help
```

### Step 3: Install Convert Audio to FLAC

```bash
# Clone the repository
cd ..
git clone https://github.com/WB2024/Convert-Audio-to-FLAC.git
cd Convert-Audio-to-FLAC

# Install the script
sudo cp audio-to-flac.py /usr/local/bin/audio-to-flac
sudo chmod +x /usr/local/bin/audio-to-flac

# Verify installation
audio-to-flac --help
```

### Step 4: Install Extract and Convert

```bash
# Clone this repository
cd ..
git clone https://github.com/WB2024/Extract-And-Convert-to-Flac.git
cd Extract-And-Convert-to-Flac

# Install the script
sudo cp extract-and-convert /usr/local/bin/
sudo chmod +x /usr/local/bin/extract-and-convert

# Verify installation
extract-and-convert --help
```

## 📖 Usage

### Basic Usage

```bash
# Extract all archives in current directory and convert audio
extract-and-convert

# Extract and convert a specific archive
extract-and-convert album.zip

# Process multiple archives
extract-and-convert album1.zip album2.zip album3.zip
```

### Cleanup Options

```bash
# Delete original audio files after conversion (keep FLAC only)
extract-and-convert --delete-audio album.zip

# Delete archive file after extraction
extract-and-convert --delete-archive album.zip

# Delete EVERYTHING except FLAC files (recommended for clean workflow)
extract-and-convert --delete-all album.zip

# Short form
extract-and-convert -da album.zip
```

### Other Options

```bash
# Quiet mode (suppress output)
extract-and-convert --quiet album.zip

# Get help
extract-and-convert --help
```

## 💡 Examples

### Example 1: Clean Conversion Workflow

You have an album downloaded as `album.zip` containing `.m4a` files. You want only FLAC files with no clutter:

```bash
$ ls
album.zip

$ extract-and-convert --delete-all album.zip

# What happens:
# 1. album.zip is extracted to album/ folder
# 2. All .m4a files are converted to .flac
# 3. Original .m4a files are deleted
# 4. album.zip is deleted
# 5. You're left with clean FLAC files

$ ls
album/

$ ls album/
track01.flac  track02.flac  track03.flac
```

### Example 2: Process Multiple Albums

```bash
$ ls
album1.zip  album2.zip  album3.zip

$ extract-and-convert --delete-all

==================================================
STEP 1: EXTRACTING ARCHIVES
==================================================
Found 3 archive(s) to extract
📦 Extracting ZIP: album1.zip
📦 Extracting ZIP: album2.zip
📦 Extracting ZIP: album3.zip
✅ Extracted to 3 folder(s):
  • album1
  • album2
  • album3

==================================================
STEP 2: CONVERTING AUDIO FILES
==================================================
Converting audio files in: album1
📦 Extracting: track01.m4a → track01.flac
📦 Extracting: track02.m4a → track02.flac
✅ Successfully converted: 2 files

Converting audio files in: album2
📦 Extracting: track01.m4a → track01.flac
✅ Successfully converted: 1 file

Converting audio files in: album3
📦 Extracting: track01.mp3 → track01.flac
📦 Extracting: track02.mp3 → track02.flac
📦 Extracting: track03.mp3 → track03.flac
✅ Successfully converted: 3 files

==================================================
STEP 3: SUMMARY
==================================================
✅ Successfully processed 3/3 folder(s)

==================================================
STEP 4: CLEANING UP ARCHIVES
==================================================
🗑️  Deleted: album1.zip
🗑️  Deleted: album2.zip
🗑️  Deleted: album3.zip

==================================================
ALL DONE! ✨
==================================================
```

### Example 3: Keep Original Files

If you want to keep the original audio files for comparison:

```bash
$ extract-and-convert album.zip

# Result:
# album/
# ├── track01.m4a (original - kept)
# ├── track01.flac (converted)
# ├── track02.m4a (original - kept)
# └── track02.flac (converted)
```

## 🛠️ How It Works

The script performs the following steps:

1. **STEP 1: EXTRACTION**
   - Uses `extractfile` to extract all specified archives
   - Tracks which folders were created during extraction

2. **STEP 2: CONVERSION**
   - Automatically navigates into each extracted folder
   - Runs `audio-to-flac` to convert all audio files to FLAC
   - Optionally deletes original audio files (if `--delete-audio` flag is used)

3. **STEP 3: SUMMARY**
   - Reports success/failure for each folder processed

4. **STEP 4: CLEANUP** (optional)
   - Deletes archive files (if `--delete-archive` flag is used)

## 📁 What Gets Deleted?

### `--delete-audio`
- ✅ Deletes: Original audio files (.m4a, .mp3, .wav, etc.)
- ❌ Keeps: FLAC files (converted output)
- ❌ Keeps: Archive files
- ❌ Keeps: Folder structure

### `--delete-archive`
- ✅ Deletes: Archive files (.zip, .rar, etc.)
- ❌ Keeps: FLAC files
- ❌ Keeps: Original audio files
- ❌ Keeps: Folder structure

### `--delete-all`
- ✅ Deletes: Original audio files AND archive files
- ❌ Keeps: **FLAC files (your music!)**
- ❌ Keeps: Folder structure

**Important:** FLAC files are NEVER deleted. They are always protected!

## 🎵 Supported Audio Formats

All formats supported by `audio-to-flac`:
- M4A (Apple Lossless, AAC)
- MP3
- WAV
- AAC
- OGG
- OPUS
- WMA
- APE
- AIFF
- MKA (Matroska Audio)
- And more!

## 📦 Supported Archive Formats

All formats supported by `extractfile`:
- ZIP (`.zip`)
- TAR (`.tar`, `.tar.gz`, `.tgz`, `.tar.bz2`, `.tar.xz`)
- RAR (`.rar`)
- 7Z (`.7z`)
- GZIP (`.gz`)
- BZIP2 (`.bz2`)
- XZ (`.xz`)

## 🐛 Troubleshooting

### "extractfile: command not found"
Make sure you've installed Universal Extractor first:
```bash
which extractfile
```
If nothing is returned, follow Step 2 of the installation instructions.

### "audio-to-flac: command not found"
Make sure you've installed Convert Audio to FLAC first:
```bash
which audio-to-flac
```
If nothing is returned, follow Step 3 of the installation instructions.

### "ffmpeg is not installed"
Install ffmpeg:
```bash
# Ubuntu/Debian
sudo apt install ffmpeg

# macOS
brew install ffmpeg
```

### Permission Issues
If you get permission errors when installing:
```bash
# Make sure to use sudo
sudo cp extract-and-convert /usr/local/bin/
sudo chmod +x /usr/local/bin/extract-and-convert
```

## ⚙️ Technical Details

- **Language**: Python 3
- **Dependencies**: 
  - `extractfile` (Universal Extractor)
  - `audio-to-flac` (Convert Audio to FLAC)
  - `ffmpeg` (for audio conversion)
- **Permissions**: Automatically sets 777 on all output files and folders
- **Error Handling**: Continues processing even if individual files fail

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## 📄 License

This project is free and open-source. Feel free to use, modify, and distribute as needed.

## 🔗 Related Projects

- [Universal Extractor](https://github.com/WB2024/Universal-Extractor-) - Extract any archive format
- [Convert Audio to FLAC](https://github.com/WB2024/Convert-Audio-to-FLAC) - Convert audio files to FLAC

## ☕ Support

If you find this tool helpful, consider buying me a coffee!

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-Support-yellow?logo=buy-me-a-coffee)](https://buymeacoffee.com/succinctrecords)

## 🙏 Acknowledgments

This wrapper combines the power of:
- **Universal Extractor** - Universal archive extraction
- **Convert Audio to FLAC** - Intelligent audio conversion
- **FFmpeg** - Audio processing engine

---

**Made with ❤️ for streamlined audio archiving workflows**
