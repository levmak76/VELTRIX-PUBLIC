# Showcase catalog

Content is described by JSON metadata. Each item must have:
- `id`: stable unique identifier
- `type`: wallpaper, live-wallpaper, icon-pack, cursor-pack, sound-pack, or theme
- `title` and `description`
- `version`
- `previewUrl`
- `downloadUrl`
- `sha256`
- `license` and attribution/author information

The client must display license and attribution before applying content. Downloads are data files and must never be treated as executable installers.
