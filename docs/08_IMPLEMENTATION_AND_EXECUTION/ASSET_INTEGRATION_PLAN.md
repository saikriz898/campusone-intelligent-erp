# ANVIL — Asset Integration Plan

**Version:** 1.0 | **Status:** Draft reconstructed from available audit context

## 1. Asset families
- Brand: primary, monochrome, light/dark logos, crest, favicon, app icon.
- Website: hero, admissions, academics, campus, facilities, clubs, events.
- ERP: role avatars only where licensed/approved, empty states, icons, illustrations.
- School facilities: entrance, academic block, reception, classrooms, labs, library, auditorium, canteen, medical room, playground, transport.
- Hostel: boys/girls spaces separately, only after operational approval.
- Video: scene reference stills, character references, backgrounds, end card and subtitles.

## 2. Suggested folder structure
```text
public/
  branding/{logos,favicon,icons}
  school/{campus,facilities,academics,activities,leadership,banners}
  assets/{fonts,illustrations,placeholders}
  video/{poster,thumbnails}
docs/
  assets/ASSET_MANIFEST.csv
```

## 3. Asset manifest fields
`asset_id`, `filename`, `category`, `description`, `source_type`, `source_owner`, `license_or_permission`, `created_at`, `dimensions`, `format`, `file_size`, `alt_text`, `target_screen`, `responsive_variants`, `approval_status`, `verified_by`, `notes`.

## 4. Production and review
1. Confirm school name, crest, tagline and palette.
2. Generate or obtain individual assets; avoid relying on collages.
3. Mark generated concept art as illustrative.
4. Never portray generated portraits as actual named school personnel.
5. Confirm that facilities shown actually exist before public marketing.
6. Optimize raster assets and prefer SVG for simple approved vector marks.
7. Provide descriptive alt text and responsive variants.
8. Run visual checks for text artifacts, logos, watermarks and misleading signage.
9. Obtain school authority approval before publishing.

## 5. Historical audit note
The available repository audit reported zero actual media assets in repository asset folders at that time. Several image collages are available in the conversation/library, but individual production-ready files and their approval status must be rechecked.
