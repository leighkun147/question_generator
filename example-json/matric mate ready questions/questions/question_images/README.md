# Question Images Directory

This directory contains images referenced in question JSON files.

## Purpose

Images placed here are **bundled with the app** and available immediately on first launch.

## Dual-Source Strategy

The app loads images from **TWO locations** with automatic fallback:

1. **App Storage** (Downloaded) - *Priority*
   - `/data/user/0/com.mehal.matricmate/app_flutter/assets/questions/question_images/`
   - Downloaded via `SecureDownloadService`
   - Can be updated without app update

2. **Bundled Assets** (This Directory) - *Fallback*
   - `assets/questions/question_images/`
   - Bundled with the app
   - Works immediately, even before downloading

## Usage in JSON

Reference images in JSON files using relative paths:

```json
{
  "imageUrl": "assets/questions/question_images/Commercial Bank of Ethiopia.jpg",
  "optionImages": [
    "assets/questions/question_images/option_a.png",
    null,
    "assets/questions/question_images/option_c.png",
    null
  ],
  "explanationImageUrl": "assets/questions/question_images/explanation_diagram.png"
}
```

## Supported Image Types

- **Question images**: Main question body visuals
- **Option images**: Images in answer choices
- **Explanation images**: Diagrams/charts in explanations

## File Naming

- Use descriptive names: `commercial_bank_of_ethiopia.jpg`
- Avoid spaces (use underscores): `bank_of_abyssinia_logo.png`
- Keep case-sensitive: JSON paths must match exactly

## Supported Formats

- `.jpg` / `.jpeg`
- `.png`
- `.webp`
- `.gif`

## Best Practices

1. **Optimize images**: Keep file sizes reasonable for app bundle
2. **Use bundled assets for**: Common/essential images that should work offline immediately
3. **Use downloaded images for**: Frequently updated content, large libraries
4. **Resolution**: Use appropriate image sizes (recommendation: max 1200px width for question images)
