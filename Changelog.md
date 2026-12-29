WPC Technical Center Changelog
==================================

v0.0.31 Date: 2026/12/29, Developer: Hok
---------------------------------------------------
### Changed
- Removed the extra "Drone Parts" (無人機零組件) level from the sidebar so its pages are listed directly, as in other product sections. The old `/docs/drone-parts` address redirects to Flight Controller.

### Fixed
- Fixed broken images on all Instrumentation pages (Traditional Chinese and English): the path used `img/Instrumentation/` while the folder is `img/instrumentation/`, which fails on case-sensitive hosting. Images now use `require` syntax so a missing file fails the deploy build.
- Fixed English Instrumentation module pages showing an unrelated pinout diagram as the module appearance; they now use the same images as the Chinese pages.
- Fixed navbar links overlapping the logo and language switcher (English) and wrapping one character per line (Traditional Chinese) on laptop-width screens.
- Fixed category page cards: the icon no longer shrinks or disappears beside long titles, and long titles wrap instead of being cut off.
- Fixed page titles becoming unreadable yellow blocks after opening a search result.
- Fixed the EDriveSRV maximum output power on the English Motion Getting Started page (400W, was "400400W").
- Fixed the oversized gap at the bottom of admonition boxes (note, tip, warning, danger) on all pages.
- Fixed English "1ch Programmable Gain Amplifier" page: corrected D3–D0 gain bit order, input (differential) and output (single-ended) types, and restored the warning not to connect D0–D3 to 24V.

v0.0.30 Date: 2026/12/21, Developer: Hok
---------------------------------------------------
### Added
- Added "RF Datalink Module" (無線數圖傳模組) WPC-DL003 documentation, converted from the engineering tutorial deck (R2, 2026/12/28):
  - Module overview, connector pinouts (power, Ethernet, UART, USB Camera) with 5G antenna power-on warning, link architecture, RTSP video streaming with QGC example, Ethernet to JST GH 4P adapter cable wiring, and Windows network settings.
  - Traditional Chinese (`docs/Drone Parts/WPC-DL003.md`) and English (`i18n/en/docusaurus-plugin-content-docs/current/Drone Parts/WPC-DL003.md`).
  - Images in WebP format under `static/img/drone-parts/wpc-dl003/` with a uniform label size; English pages use translated images in `wpc-dl003/en/`.
- Added "RF Datalink Module" (無線數圖傳模組) link to Sitemap page with English translation.

v0.0.29 Date: 2026/11/16, Developer: Hok
---------------------------------------------------
### Changed
- Updated GECO 24ch AI / 8ch AO (Differential) module documentation with Gen3 hardware images:
  - Replaced module appearance and pinout images with high-resolution Gen3 assets (`geco_module_24ch_AIO_Gen3.webp` and `geco_module_24ch_AIO_Gen3_pinout.webp`).
  - Standardized image imports using JSX dynamic `require` syntax across Traditional Chinese (`docs/embedded_systems/geco/modules/geco-ai-ao-diff.md`) and English (`i18n/en/docusaurus-plugin-content-docs/current/embedded_systems/geco/modules/geco-ai-ao-diff.md`) documentation in accordance with Docusaurus image path guidelines.

v0.0.28 Date: 2026/10/06, Developer: Hok
---------------------------------------------------
### Added
- Added demonstration video section to the bottom of the Drone Introduction page:
  - Traditional Chinese (`docs/Drone/intro.md`): "WPC Drone 無 GPS 懸停"
  - English (`i18n/en/docusaurus-plugin-content-docs/current/Drone/intro.md`): "WPC Drone hovering without GPS"

### Changed
- Standardized image require syntax in `docs/Drone/intro.md` to adhere to Docusaurus image path guidelines.

v0.0.27 Date: 2026/10/05, Developer: Hok
---------------------------------------------------
### Changed
- Updated "Flight Controller" (飛行控制器) documentation:
  - Specified FMU processor exact model as STM32H753IIK.
  - Clarified DShot and Bi-Directional DShot support scope (supported on A1–A6; A7–A8 support standard PWM only).
  - Expanded serial port mapping table with ArduPilot parameter mappings, PX4 device paths, and DMA/CTS/RTS hardware characteristics.
  - Added navigation recommendation regarding external compass priority over internal RM3100 to avoid high-current interference.
  - Added wiring and parameter setup guidelines for bidirectional RC receiver protocols (CRSF / ELRS, FPort via `SERIALx_PROTOCOL = 23`).
  - Added default ArduPilot DroneCAN battery monitor parameters for CAN PMU configuration.
  - Added "PWM Output & Timer Groups" section detailing hardware timer groupings (Groups 1–3) and protocol consistency constraints.
  - Added "GPIO Pin Mapping" reference table for all 16 IO/FMU servo outputs (M1–M8, A1–A8, FMU_CAP1, NFC_GPIO).
  - Synchronized all updates across Traditional Chinese and English documentation (`docs/` and `i18n/`).


v0.0.26 Date: 2026/09/24, Developer: Hok
---------------------------------------------------
### Added
- Added "Drone Parts" (無人機零組件) link to BentoGrid drone section on homepage.
- Added "Drone Parts" (無人機零組件) and "Flight Controller" (飛行控制器) links to Sitemap page.
- Added i18n translation keys for Drone Parts across BentoGrid and Sitemap (`zh-Hant` and `en`).
- Increased the image width for Flight Controller in `flight-controller.mdx` (from 40% to 50%).
- Enhanced image contrast and reduced compression for all images in the `drone-parts` section for better visual clarity.

### Changed
- Replaced image assets for "Flight Controller" (飛行控制器) with properly formatted Docusaurus require imports according to image-path-skill guidelines.

v0.0.25 Date: 2026/09/21, Developer: Hok
---------------------------------------------------
### Added
- Added "Drone Parts" (無人機零組件) category to the top navbar and sidebar navigation.
- Added "Flight Controller" (飛行控制器) documentation with complete hardware specifications, pin definition, and wiring overview tables.
- Added bilingual documentation support (Traditional Chinese under `docs/` and English under `i18n/en/`).
- Added static image assets under `static/img/drone-parts/` with relative path resolution.

v0.0.24 Date: 2026/06/22, Developer: Hok
---------------------------------------------------
### Changed
- Update "網站導覽" to "sitemap" in footer.
- Update "Supported Modules" to "GECO Supported Modules" for GECO categories in sidebars and homepage grid.Update 24ch AI / 8ch AO (Differential) module page.
- Update Signal Conditioner BentoGrid and sidebar i18n.

v0.0.23 Date: 2026/06/18, Developer: Hok
---------------------------------------------------
### Changed
- Added 24ch AI / 8ch AO (Single-ended) and 24ch AI / 8ch AO (Differential) module pages.

v0.0.22 Date: 2026/05/26, Developer: Hok
---------------------------------------------------
### Changed
- Fixed an issue where inline code in titles was invisible in light mode.
- Google Analytics (gtag) introduced a defensive fallback mechanism to prevent execution-stage crashes during local development and ad blocking.
- Fixed an alignment issue between the borders of example programs and comments.
- Fixed product description titles for STEM & DAQ.
- Fixed the Signal Condition Getting Started Guide (improved product card descriptions in both Chinese and English, provided translations, and optimized Lucide icons).
- Changed the names of Signal Condition sidebar subdirectories and related links in the homepage's BentoGrid to Chinese and adjusted their order to align with card order. Also, completed the i18n translation configuration for the "Module Introduction" section of the English homepage, left sidebar, and Instrumentation sidebar.

v0.0.21 Date: 2026/05/22, Developer: Hok
---------------------------------------------------
### Changed
- Optimize site SEO and compress all images to WebP

v0.0.20 Date: 2026/05/22, Developer: Hok
---------------------------------------------------
### Fixed
- Fixed the broken links.

v0.0.19 Date: 2026/05/18, Developer: Hok
---------------------------------------------------
### Changed
- Updated the Drone Starter Guide.
- Fixed the home page active class.
- Fixed the broken links in Drone Starter Guide.
- Fixed the broken links in Signal Conditioner Starter Guide.

v0.0.18 Date: 2026/05/11, Developer: Hok
---------------------------------------------------
### Changed
- Ethan product series:
  - Add product series name and product type in the table.

v0.0.17 Date: 2026/05/08, Developer: Hok
---------------------------------------------------
### Changed
- EthernetDAQ, WiFiDA Q, USBDAQ Specifications for each model are listed in the table.
- Fixed issue: USB-DAQ-RD "4" 通道 -> "2" 通道
- Fixed issue: USB-DAQ-TC "4" 通道 -> "2" 通道

v0.0.16 Date: 2026/05/04, Developer: Hok
---------------------------------------------------
### Changed
- Updated product images and related information.
- Changed naming:
  - Ethernet-DAQ 使用說明書 → Ethernet-DAQ (Ethan) 使用說明書
  - 產品規格書 → 規格總覽
  - Ethan 產品型號 → 以型號分類
  - 外觀及 LED 狀態 → 基本操作(外觀及 LED 狀態)
- Restructured the order: common features first, then detailed model introductions.
- Fixed the deployment issue.
- Changed the default theme to light mode.
- Added FAQ sections to DAQ, Embedded Systems, and Software Tools on the homepage.
- Added WPC Device Driver, geco driver, gstackRIO Driver, and WPC Drone Driver to the Drivers section.
- EthernetDAQ, USBDAQ, Specifications for each model are listed in the table.

v0.0.15 Date: 2026/03/27, Developer: Hok
---------------------------------------------------
### Fixed
- Fixed broken links in `daq-intro.mdx` and `embedded_intro.mdx`.
- Fixed hardcoded path prefixes in `daq-intro.mdx`.
- Fixed trailing slash issues in `sitemap.tsx`.
- Fixed broken links in `daq-intro.mdx` and `embedded_intro.mdx`.
- Drones: Updated drone instructional images.
- Drone Guide Update: Significantly updated the drone battery charging guide (battery-charge.md), adding detailed operating steps.
- Instrumentation: Updated the WPC 1ch PGA product page and related display images.
- WPC Drone Driver: Added a WPC Drone Driver product page.
- Updated home sitemap.
- Updated sitemap.
- Updated footer.

v0.0.14 Date: 2026/03/19, Developer: Chunglee_people
---------------------------------------------------
### Added
- Added a new category "Signal Conditioner" for signal conditioning modules.
- Added `signal_condition_intro.mdx` as the introduction page for signal conditioning modules.
- Added 10 signal conditioning module pages with detailed specifications and English translations.

### Changed
- Updated `sidebars.ts` to include the new Signal Conditioner category and its pages.
- Updated `docusaurus.config.ts` to add the Signal Conditioner category to the navigation bar.

v0.0.13 Date: 2026/03/18, Developer: Chunglee_people
---------------------------------------------------
### Fixed
- Fix the deployment issue.

v0.0.12 Date: 2026/03/18, Developer: Chunglee_people
---------------------------------------------------
### Added
- Add all WPC product pages, including signal condition, DAQ, GECO, gstack.


v0.0.11 Date: 2026/03/06, Developer: Hok
---------------------------------------------------
### Added
- Mobile Navbar: Added a mobile-optimized navigation bar with social links and a floating dark mode toggle.
- Mobile Footer: Hid the footer on mobile devices.

### Changed
- Homepage Layout: Redesigned the homepage to a single-screen layout by compressing the Hero section padding and removing the `LatestChanges` component.
- Homepage BentoGrid: Adjusted the desktop grid layout from 3 columns to 4 columns to fit all cards in a single row.
- Background Visuals: Moved the `ParticleNetwork` animation from the Hero section to a full-page wrapper background.
- Navbar: Updated the navbar to hide social links on desktop and show them on mobile.
- Mobile Sidebar: Moved the dark mode toggle to the bottom of the mobile sidebar.
- Getting Started Guides: Updated `embedded_intro.mdx` and `drone_intro.mdx` by filling in missing content for development environments and example execution, fixing broken routing links, and correcting FAQ category links.

v0.0.10 Date: 2026/03/04, Developer: Hok
---------------------------------------------------
### Added
- Custom 404 Page: Created a customized 404 error page with brand styling, helpful navigation links, and a search tip.
- SEO & Crawling: Added a basic `robots.txt` pointing to the sitemap and improved the homepage's `description` meta tag.

### Changed
- Site Configuration: Updated tagline to "Precision, Integration, Performance", removed Facebook template `editUrl`, and applied `WPC_Logo.jpg` as the social card image.
- Sidebar Restructuring: Reorganized intro pages (`daq-intro`, `embedded_intro`, `drone_intro`) as the first items in their respective product sidebars and removed the empty "Motion" category.
- Package Config: Renamed the project `name` in `package.json` to "wpc-technical-center".
- Category Slugs: Explicitly defined english slugs (`drone-faq`, `pyco-faq`, `wdm-faq`) for FAQ categories to prevent auto-generated numeric suffixes.

### Fixed
- LatestChanges Component: Resolved an issue where the `LatestChanges` timeline incorrectly hid all recent updates due to overly aggressive commit message filtering in the `plugin-recent-docs` plugin.
- Broken Links: Removed the dead global "入門指南" link and temporarily replaced the LabVIEW SDK link with an "Upcoming" placeholder.
- Internal Paths: Fixed hardcoded path prefixes (`/WPC_Technical_Center/...`) in `daq-intro.mdx` and trailing slash issues in `sitemap.tsx` to use correct relative site URLs.

### Removed
- Homepage elements: Removed the unused search bar component, gradient divider, and QuickStartBanner from the homepage.
- Unused Assets: Deleted unused Docusaurus boilerplate images (`logo.svg`, `undraw_docusaurus_*.svg`) and cleaned up leftover build log files.

v0.0.9 Date: 2026/03/02, Developer: Hok
---------------------------------------------------
### Added
- Device Manager Guide: Integrated WPC Device Manager installation step and a new dedicated feature section (with a 4-column card format) into the `daq-intro.mdx` documentation.

### Changed
- Homepage Navigation: Renamed the "入門指南" card to "資料擷取入門指南" and appended supplementary links for Embedded Systems and Drone getting started guides.
- Visual Layouts: Adjusted the DAQ hardware platform presentation from a 3-column row to a 2x2 grid format in `daq-intro.mdx`.
- UI Consistency: Unified hyperlink styling across markdown and Admonition sections to display without underlines by default, aligning with the SDK table style.

v0.0.8 Date: 2026/02/26, Developer: Hok
---------------------------------------------------
### Added
- Sitemap Page: Created a dedicated `/sitemap` page with categorized card-grid layout listing all documentation pages, including detailed sub-sections for specifications, tutorials, product models, and FAQs.
- Footer Sitemap Link: Added a "Sitemap" quick-link with Lucide map icon to the site footer.

### Changed
- Homepage BentoGrid: Replaced the rectangular/square mixed layout with a uniform 3-column card-grid design featuring category icons and direct link lists.
- Link Correction: Updated Getting Started link from `/docs/intro` to `/docs/daq-intro` across Homepage (BentoGrid), Sitemap, and QuickStartBanner.
- Breadcrumbs Styling: Fixed the home icon clipping issue and simplified the separator to a single `>`.

v0.0.7 Date: 2026/02/25, Developer: Hok
---------------------------------------------------
### Added
- Getting Started Guides: Introduced comprehensive guides for Data Acquisition (DAQ), Embedded Systems (GECO & PYCO), and Drone control.
- Homepage Enhancement: Added a QuickStartBanner to guide new users to the Getting Started pages.
- Homepage Timeline: Integrated `LatestChanges` component to display recent document updates.

### Changed
- Icons & Formatting: Replaced emojis with Lucide Icons across documentation and fixed Docusaurus Admonition styling issues (`:::tip`, `:::note`).
- Navigation: Updated navbar and sidebars to integrate the new Getting Started paths.

v0.0.6 Date: 2026/02/24, Developer: Hok
---------------------------------------------------
### Changed
- Sidebar UI: Added sticky scrolling, adjusted menu padding, and implemented a hover-only floating scrollbar.

v0.0.5 Date: 2026/02/23, Developer: Hok
---------------------------------------------------
### Added
- Global Local Search: Integrated `@cmfcmf/docusaurus-search-local` and optimized the search bar UI.
- Lucide Icons System: Adopted `lucide-react` and replaced emojis with icons in the Bento Grid.

### Changed
- Content Styling Adjustments: Optimized table hover effects, updated Navbar Logo style, and redesigned `DocCardList` appearance.

v0.0.4 Date: 2026/02/13, Developer: Hok
---------------------------------------------------
### Added
- New Homepage: Introduced Bento Grid layout and modernized Hero section.
- Dark Mode Optimization: Enhanced dark theme with specific brand colors.
- Content Experience: Added modern styles for tables, admonitions, and typography.

### Changed
- Global Styles: Updated default fonts, layout spacing, and navigation styles.
- Light Mode Adaptation: Fixed text contrast and removed image shadows.

v0.0.3 Date: 2026/02/12, Developer: Chunglee_people
---------------------------------------------------
### Changed
- Fixed broken image paths by including the repository base URL (/WPC_Technical_Center) in all image sources.

v0.0.2 Date: 2026/02/11, Developer: Chunglee_people
---------------------------------------------------
### Changed
- Updated CI to use Node.js 22

v0.0.1 Date: 2026/02/11, Developer: Chunglee_people
---------------------------------------------------
### Added
- Software
  - Added documentation for WPC Device Manager (Device management tool).
  - Added documentation for WPC Stand-alone Python Editor (Python development environment).
  - Added documentation for GECO Manager.
- DAQ (Data Acquisition)
  - Added Ethernet-DAQ (Ethan) series user guides and specifications.
  - Added USB-DAQ series user guides and specifications.
  - Added WIFI-DAQ series setup guides (AP Mode/Station Mode) and specifications.
  - Added STEM series user guides and specifications.
- Embedded Systems
  - Added documentation for GECO and RMC Breakout boards.
- Drone
  - Added flight control and drone-related documentation.
- System
  - Integrated i18n support for Traditional Chinese (zh-Hant) and English (en).
  - Added GitHub Actions workflow for automated deployment to GitHub Pages.

### Changed
- Refactored README.md for standard project documentation.
- Cleaned up repository by removing temporary scripts and unused files.
