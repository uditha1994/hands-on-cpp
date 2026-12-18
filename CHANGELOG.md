# Changelog

All notable changes to this book are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- Chapter 1: the flowchart rule "one arrow in, one arrow out" contradicted the book's own discount flowchart.
- Chapter 3: a tip suggested storing phone numbers as `long long`, right before advising strings for them.
- Chapter 5: integer division by zero does not crash on every system (ARM Macs return a meaningless number).
- Chapter 10: the banking example passed a `double` by const reference, against the chapter's own advice.
- Chapter 11: the array-reversal example used `left` and `right` as variable names, which hide the `std::left` and `std::right` manipulators.
- Chapter 13: the opening story had Uncle Ruwan quoting "my nephew" to Nuwan as if he were someone else.
- Chapter 17: the capstone now rejects product codes that contain a comma, which would corrupt the CSV file.
- Chapters 3 and 11: margin notes lost the header names `<string>` and `<utility>`, because the build read them as HTML tags.
- Smaller accuracy fixes: C++26 status, function signature versus header, `-Wall` coverage, string-from-number error, `class` versus `struct`.
- `npm ci` no longer fails on a mismatched `playwright-core` entry in `package-lock.json`.

### Changed

- Reworded dialogue and asides that read as forced, and replaced an example comment that did not make sense.

## [1.0.0] - 2026-11-17

### Added

- First edition: 17 chapters, 3 appendices and worked solutions.
- Interactive web edition with quizzes, code magnets, hidden solutions, progress tracking, and light and dark themes.
- Printable A4 PDF edition with a cover, a contents page with page numbers and branded footers.
- Ruwan Stores Manager capstone project as a standalone multi-file program.
- Automatic verification of every code example, run in CI on each pull request.
- Licensing: MIT for code, CC BY-NC-SA 4.0 for book content.
