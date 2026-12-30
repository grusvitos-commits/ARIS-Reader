# ARIS Reader: working with characters

## System requirements and first launch

**Tested configuration:** Windows 10 64-bit (x86-64), Intel Core i5-4590 (4 cores, AVX2), 16 GB RAM. Synthesis runs on the CPU; a discrete GPU is not required. We recommend 20 GB of free storage for the model (4.52 GB), Python runtime, temporary files and audio. Windows 11 x64 is expected to work but has not yet been tested; less than 16 GB RAM has not been tested. Android, iPadOS and Windows ARM are not supported by this build.

1. Run the installer from the official GitHub Releases page. Choose an installation folder and start ARIS Reader.
2. Click Models. The wizard checks existing components without downloading anything.
3. Click Prepare automatically. The wizard checks or installs Python 3.13 x64, dependencies, FFmpeg, and the official Qwen3-TTS VoiceDesign model. Supported partial downloads are retained and resumed after interruption.
4. Once Ready — 100% appears, offline work is possible. Initial downloads require internet access and may take time. Other models may require manual adaptation.

![Initial component check](screenshots/en-setup.png)

The screenshot uses a fresh profile on a PC with Python already installed. Your readiness count may differ.

1. Open a TXT or FB2 book. **Initial analysis** assigns clear dialogue lines to characters. Starred rows need review; this is not a narration error.
2. Select a character and voice in the upper panel. Voice preview creates a sample. Loading the voice model on first use can take some time.

## Method A — assign from the Studio panel
Click a line once. Choose the character from the upper Character field, then click Assign character under the table. The confirmed assignment is saved. Changing the Voice field changes that character's voice throughout the book, not merely one line.

![Selected line and character](screenshots/en-studio.png)

## Method B — quick assignment directly from the table
Double-click a cell in the Speaker column. A dialog shows the selected line, neighboring context and available characters. Choose a character and click Assign selected. Double-clicking the Chapter text column opens the text editor.

![Manual speaker selection](screenshots/en-review.png)

## Method C — review flagged lines in order
Click Review N to open the first unconfirmed line. Assign a character or leave the line unchanged. After confirming, click Review again for the next unconfirmed line. Manual review does not require a local language model.

## If a character is missing
Click + New character inside the speaker selection dialog, enter a name and choose a voice. Confirming adds the new character to the book. Alternatively, use + Character in the Studio panel.

![Adding a new character](screenshots/en-new-character.png)

## Optional AI review
Who is speaking? and AI chapter review can use a separate local Qwen2.5/llama.cpp language model. Manual assignment remains available without it; the voice model is used for speech generation. You do not need optional AI review to correct a few lines.

## Narration and export
Once you've checked the roles, choose a chapter or queue, speed, and CPU core count. Listen in the built-in player. Export saves MP3/WAV files, separate chapters or a whole book to a chosen folder. Audio metadata includes a comment identifying ARIS Reader as the tool, not its audio copyright holder. Observe the rights of source material and models.
