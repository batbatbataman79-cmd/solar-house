# Design QA — Solar House

Source: C:/Users/User/Downloads/Главная страница Solar House_ строительство домов.png (724 × 2172).
Implementation: http://localhost:4174/. Browser-rendered full-page captures are recorded inline in the task, at 724 × 1000 and 390 × 844 CSS viewports, DPR 1. Browser scrollbar occupies approximately 15 CSS pixels. Screenshot files have not been exported.

Checked: full-page composition, typography, layout rhythm, neutral palette, imagery and copy. All source sections are present. Arial is the available visual match; original font and original high-resolution photos were not supplied. Images extracted from the reference soften on large screens.

Iteration 1: P2 duplicated text in FAQ background and map. Fixed FAQ crop; removed duplicate HTML map label. Verified updated full-page browser capture. Reduced benefit card spacing and fixed card title wraps.

Interactions checked in browser: FAQ expands; technology dialog opens and closes; mobile menu opens and its catalog link works; no horizontal overflow at 390 CSS px. Browser logs contain Vite connection and React DevTools informational messages, no JavaScript errors.

Remaining: P2 hero uses cropped reference photography rather than full clean background, so composition differs. P2 overall page height and several text wraps differ from source. No same-input source/prototype comparison artifact exported. Strict pixel-fidelity sign-off remains incomplete. This is an implemented working draft, not a pixel-perfect delivery.

Build succeeds. Four existing worker/static routing checks pass. GitHub upload requires browser authentication because the connected GitHub tools do not include repository creation.

final result: blocked
