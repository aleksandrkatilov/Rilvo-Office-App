# Rilvo Office

<img src="assets/rilvo-office.png" alt="Rilvo Office" width="96" />

[English](README.md) · [Русский](README.ru.md)

**RWrite for DOCX documents and RSheets for spreadsheets, together in one Windows installer.** Create and edit files locally with formatting tools, formulas, tables, images and document recovery. The installed apps require no account, Microsoft Office or separate Python installation.

[Product page](https://aleksandrkatilov.com/apps/rilvo-office/) · [Release notes](https://github.com/aleksandrkatilov/Rilvo-Office-App/releases/tag/rilvo-office-v1.0.3)

## Download

**[Download Rilvo Office Setup 1.0.3 for Windows x64](https://github.com/aleksandrkatilov/Rilvo-Office-App/releases/download/rilvo-office-v1.0.3/RilvoOffice-Setup-1.0.3.exe)**

- Windows 10 version 1809 or later, 64-bit; validated on Windows 11 x64.
- Includes **RSheets 3.3.1** and **RWrite**, with the required runtimes bundled.
- Installs for the current user without administrator rights by default. Choose the whole suite or just the component you need.
- English and Russian installer and interfaces; the apps start in English by default.
- The installer is not yet digitally signed by the publisher.

This is the original published **1.0.3** installer. File size: **63,619,626 bytes**. SHA-256:

```text
83aeeeaa46e57646ada9e6e614526c158763a2963b195e85ae10e345d89bf86c
```

## RWrite — Documents

- Create, open, edit and save **DOCX** documents, with multiple windows, undo/redo and find/replace.
- Format fonts, sizes, colors, highlighting, heading styles, lists, alignment and indentation.
- Work with tables, merged cells, PNG/JPEG images and hyperlinks.
- Set A4/Letter pages, margins, orientation, rulers, headers, footers and page numbers.
- Export PDF and use the print command with the editor's page layout.
- Use atomic saves, previous versions, recovery copies and warnings about external file changes.

## RSheets — Spreadsheets

- Open and save **XLSX, XLSM, XLTX and XLTM** workbooks; import and save **CSV/TSV**, and open delimited TXT tables.
- Format cells and numbers, merge cells, manage sheets, search/replace, sort and filter.
- Insert and delete rows/columns with reference updates; copy formulas, use paste special and undo/redo.
- Calculate **42 formula functions**, with cell, range and cross-sheet references.
- Freeze rows/columns, zoom, add hyperlinks, comments and basic bar, line or pie charts.
- Keep backups and receive warnings about external changes or Excel objects that may be lost when saving.

VBA macros in XLSM files are preserved but are **not executed**.

## Get Started

1. Save open work and run the installer. Select the installation language and the apps to install.
2. Choose whether to associate `.xlsx`/`.xlsm` with RSheets and `.docx` with RWrite. These options can be left unchecked.
3. Start **RWrite** or **RSheets** from the Start menu. Choose **File → Open** or **File → New**, and use **Ctrl+S** to save.
4. For Russian, use **RSheets → Help → Language** or **RWrite → Tools → Settings**. RWrite applies a language change after restarting.

## Files, Updates And Recovery

Documents stay in the folders you select. The installer replaces earlier standalone RSheets/RWrite installations while retaining settings, backups and recovery copies. Those data folders are also retained when uninstalling the suite.

For compatibility, RWrite settings use `%APPDATA%\Pero`, with backups and recovery copies in `%LOCALAPPDATA%\Pero`. RSheets uses `%APPDATA%\RSheets` and `%LOCALAPPDATA%\RSheets`.

For an important document or workbook, keep a separate copy before editing. Recovery copies and previous versions complement your own backups.

## Format And Platform Limits

- RWrite and RSheets implement a subset of Microsoft Word/Excel behavior. Full format fidelity and identical layout are not guaranteed.
- RWrite has limited support for footnotes, tables of contents and floating objects; some documents open read-only. Different margins across multiple sections are not separately represented on screen. Rich text from another application is pasted as plain text.
- RWrite PDF export can embed whole fonts and produce larger files. Physical-printer output has not been validated.
- RSheets does not support the old binary `.xls` format or every Excel formula. Unsupported formulas are retained; the app uses a valid cached result where possible and indicates when recalculation is unsupported.
- CSV/TSV saves a single sheet's values without formatting, converting formulas to results. The app warns before this conversion.
- Windows 10, ARM and every display-scaling configuration have not been fully validated. Current testing is centered on Windows 11 x64.

---

Developer: **Aleksandr Katilov**. This public repository provides downloads, product information and user documentation.

