# PixelRNG Games Catalog - Asset Recommendations

## Current Status
The games catalog has been successfully deployed with two published games and one coming-soon title. All game metadata, store links, and responsive design are production-ready.

## Placeholder Assets
Branding-consistent SVG placeholder icons have been created for immediate deployment:
- `Assets/RailsAndMetal/icon.svg` (1.8 KB)
- `Assets/TrainClickerEvolution/icon.svg` (2.5 KB)
- `Assets/RailsAndMetalII/icon.svg` (2.8 KB)

These SVG icons display the game titles with thematic railway elements and PixelRNG branding colors.

## Recommended Official Assets

### Rails & Metal
**iOS App Store Icon:**
- Source: https://apps.apple.com/us/app/rails-and-metal-hd/id1222120593
- Recommended filename: `Assets/RailsAndMetal/icon.png`
- Recommended size: 1024x1024 pixels (square, app store standard)

**Google Play Icon:**
- Source: https://play.google.com/store/apps/details?id=com.turbulence101games.railsandmetal
- Recommended filename: `Assets/RailsAndMetal/icon.png` (or icon-android.png if versions differ)
- Recommended size: 512x512 pixels minimum

**Screenshots (Optional):**
- Up to 3-4 representative in-game screenshots can be added to `Assets/RailsAndMetal/screenshots/`
- Useful for future carousel/gallery features

### Train Clicker Idle Evolution
**iOS App Store Icon:**
- Source: https://apps.apple.com/us/app/trainclicker-idle-evolution/id1549726315
- Recommended filename: `Assets/TrainClickerEvolution/icon.png`
- Recommended size: 1024x1024 pixels (square, app store standard)

**Google Play Icon:**
- Source: https://play.google.com/store/apps/details?id=com.Turbulence101Games.trainclickerevolution
- Recommended filename: `Assets/TrainClickerEvolution/icon.png`
- Recommended size: 512x512 pixels minimum

**Screenshots (Optional):**
- Up to 3-4 representative in-game screenshots can be added to `Assets/TrainClickerEvolution/screenshots/`

### Rails & Metal II
**Icon:**
- Status: TBD (game not yet released)
- Recommended filename: `Assets/RailsAndMetalII/icon.png`
- Recommended size: 1024x1024 pixels (square, app store standard)

## Implementation Notes

1. **SVG to PNG Fallback:** Current SVG icons will display on all modern browsers. PNG files should be sourced when official promotional assets become available.

2. **Image Format:** 
   - Use PNG or WebP for best quality
   - Ensure square aspect ratio (1:1) for consistency
   - Apply subtle shadows/borders if needed to match card design

3. **Responsive Images:** The game card design automatically scales icons from 100x100px on mobile to larger sizes on desktop.

4. **Store Link Verification:** All four store links have been verified as active and accessible:
   - Rails & Metal iOS: ✓ Active
   - Rails & Metal Android: ✓ Active
   - Train Clicker iOS: ✓ Active
   - Train Clicker Android: ✓ Active

## Future Enhancements

As the Growth Services API is developed, consider:
1. Storing game metadata in a centralized database
2. Adding game ratings, review counts, and version info
3. Implementing dynamic screenshot galleries
4. Adding localization support for game descriptions
5. Integrating real-time update status from app stores

## File Locations
- Main catalog: `E:\PixelRNG\games.html`
- Asset directories: `E:\PixelRNG\Assets/RailsAndMetal/`, `.../TrainClickerEvolution/`, `.../RailsAndMetalII/`
- Current placeholder icons: `icon.svg` in each game directory

---
Updated: 2026-12-03
Status: Ready for Official Asset Integration
