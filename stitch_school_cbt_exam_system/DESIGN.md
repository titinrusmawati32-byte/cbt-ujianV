---
name: Academic Integrity Interface
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#444653'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#757684'
  outline-variant: '#c4c5d5'
  surface-tint: '#3755c3'
  primary: '#00288e'
  on-primary: '#ffffff'
  primary-container: '#1e40af'
  on-primary-container: '#a8b8ff'
  inverse-primary: '#b8c4ff'
  secondary: '#006e2d'
  on-secondary: '#ffffff'
  secondary-container: '#7cf994'
  on-secondary-container: '#007230'
  tertiary: '#532a00'
  on-tertiary: '#ffffff'
  tertiary-container: '#743d00'
  on-tertiary-container: '#ffa85d'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dde1ff'
  primary-fixed-dim: '#b8c4ff'
  on-primary-fixed: '#001453'
  on-primary-fixed-variant: '#173bab'
  secondary-fixed: '#7ffc97'
  secondary-fixed-dim: '#62df7d'
  on-secondary-fixed: '#002109'
  on-secondary-fixed-variant: '#005320'
  tertiary-fixed: '#ffdcc3'
  tertiary-fixed-dim: '#ffb77d'
  on-tertiary-fixed: '#2f1500'
  on-tertiary-fixed-variant: '#6e3900'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 30px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
  code:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 0.5rem
  sm: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  container-max: 1280px
  sidebar-width: 320px
---

## Brand & Style
The design system is engineered for high-stakes assessment environments where clarity, focus, and trust are paramount. The brand personality is academic, reliable, and strictly functional, stripping away visual noise to minimize cognitive load during exams.

The design style follows a **Modern Corporate** approach with a focus on high legibility and clear information hierarchy. It utilizes a structured layout, subtle elevation to separate question content from navigation, and a systematic use of color to communicate test status at a glance. The interface aims to evoke a sense of calm under pressure through ample whitespace and a neutral background palette.

## Colors
This design system uses a logic-driven color palette to guide student behavior and status awareness:
- **Primary (Academic Blue):** Used for global navigation, headers, and active primary actions to reinforce the formal nature of the institution.
- **Success (Green):** Specifically reserved for "Answered" or "Completed" states in the question navigator.
- **Warning (Amber):** Utilized for "Doubtful" or "Flagged" questions, providing a high-contrast signal for students to return to later.
- **Danger (Red):** Used for critical alerts and the final 5 minutes of the countdown timer to create necessary urgency.
- **Neutral (Slate/Gray):** A cool-toned light gray background (`#f8fafc`) is used for the canvas to reduce eye strain over long testing periods, with white (`#ffffff`) reserved for question cards.

## Typography
The system utilizes **Inter** exclusively for its exceptional legibility and neutral, systematic tone. 

- **Question Content:** Always use `body-lg` for the stem of the question to ensure maximum readability. 
- **Timer:** The countdown should use `headline-md` with tabular figures (mono-spaced numbers) to prevent layout shifting as seconds pass.
- **Hierarchy:** Use `headline-lg` for exam titles and `label-md` for metadata like student names and subject codes.

## Layout & Spacing
The layout uses a **Fixed Grid** system for the main content area to maintain line lengths that are comfortable for reading long questions.

- **Desktop:** A two-column layout. The main content (8 columns) contains the question card, while the right sidebar (4 columns / `320px`) contains the question navigation grid.
- **Sticky Header:** A fixed top bar contains the timer and student profile, ensuring critical exam data is always visible.
- **Mobile:** The sidebar collapses into a bottom-drawer or a separate "Review" screen. Padding is reduced to `1rem` on mobile devices.
- **Spacing Rhythm:** Based on a 4px baseline, with `1.5rem` (`md`) being the standard gutter between the question card and navigation.

## Elevation & Depth
This design system uses **Tonal Layers** and subtle **Ambient Shadows** to define hierarchy without being distracting.

- **Background:** Level 0 (`#f8fafc`).
- **Question Cards:** Level 1. White background with a 1px border (`#e2e8f0`) and a soft, low-opacity shadow (4px blur, 2% opacity) to lift it slightly from the canvas.
- **Sticky Header:** Level 2. Uses a slightly stronger shadow to indicate it sits above the scrolling content.
- **Navigation Grid:** Flat. Uses background color fills (Success, Warning, Neutral) to indicate state rather than elevation.

## Shapes
The design system uses **Soft** geometry. This provides a modern, approachable feel while maintaining the professional rigor expected in an academic setting.

- **Buttons & Inputs:** `0.25rem` (4px) corner radius.
- **Question Cards:** `0.5rem` (8px) corner radius.
- **Status Indicators:** Small status dots use a full circle/pill shape to distinguish them from interactive buttons.

## Components
- **Question Cards:** The primary container for the test. It should have a white background, a clear `body-lg` question stem, and vertically stacked options.
- **Multiple Choice Options:** Use large hit areas. An option card should change its border color to `primary` and background to a very light blue when selected.
- **Navigation Sidebar Grid:** A grid of squares (approx 40x40px). 
    - *Default:* Gray border, white text.
    - *Answered:* Green background, white text.
    - *Doubtful:* Amber background, white text.
    - *Current:* Thick Blue border.
- **Sticky Timer:** Located in the top right. When time is < 5 minutes, the text should transition to `Danger Red` and include a subtle pulsing animation on the numbers.
- **Primary Actions:** "Next Question" and "Previous" should be clearly differentiated. "Next" uses a filled Primary Blue; "Previous" uses an outlined style.
- **Flag Button:** A secondary action within the question card that toggles the "Doubtful" state, accompanied by an amber icon.