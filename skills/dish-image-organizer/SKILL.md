---
name: dish-image-organizer
description: Organize a folder of food/dish photos by renaming each image after the dish it shows and sorting it into a per-dish or per-category subfolder. Use when the user has a messy folder of menu or dish photos (e.g. "整理して" / "organize these dish images" / "rename my food photos" / "menu photos folder") and wants consistent, predictable filenames and structure.
---

# Dish Image Organizer

Turn a pile of unsorted food photos into a clean, consistently named library. Given a folder of dish images, identify each dish, rename the file with a normalized slug, and group the images into subfolders.

## Instructions

1. **List the target folder.** Confirm with the user which folder to process and whether to rename in place or copy into a new output folder (default: copy, so originals are preserved).
2. **Inspect each image.** Read the image to identify the dish. Use any existing filename, EXIF, or accompanying menu/data as hints.
3. **Build a slug** for each dish: lowercase, words joined with hyphens, ASCII where possible (e.g. `Chicken Teriyaki Don` → `chicken-teriyaki-don`). Keep the original file extension.
4. **Disambiguate duplicates.** If two images map to the same dish, append a zero-padded index: `chicken-teriyaki-don-01.jpg`, `chicken-teriyaki-don-02.jpg`.
5. **Sort into subfolders.** Default grouping is per category (e.g. `mains/`, `sides/`, `desserts/`, `drinks/`). If the user prefers per-dish folders, use one folder per slug instead.
6. **Report.** Show a before → after table of every rename/move, and flag any image you could not confidently identify (leave those untouched and list them for manual review).

## Examples

Input folder:

```
photos/
├── IMG_2931.jpg        # chicken teriyaki don
├── IMG_2932.jpg        # miso soup
└── IMG_2933.jpg        # chicken teriyaki don (second shot)
```

Output (category grouping):

```
photos-organized/
├── mains/
│   ├── chicken-teriyaki-don-01.jpg
│   └── chicken-teriyaki-don-02.jpg
└── sides/
    └── miso-soup.jpg
```

## Guidelines

- Never overwrite an existing file — always disambiguate with an index.
- Preserve the original extension and image bytes; this skill only renames and moves, it does not re-encode.
- Default to copying into a new folder unless the user explicitly asks to rename in place.
- If a dish cannot be identified with confidence, do not guess — leave the file as-is and surface it for manual review.
