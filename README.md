<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Amari Phuket — Guest Experience Journal | The Art of Every Stay</title>

  <!-- Google Fonts: Cormorant Garamond, Caveat & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Caveat:wght@400;500;600&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,300;1,400;1,500&family=Plus+Jakarta+Sans:wght@300;400;500;600&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <style>
    /* =========================================================================
       1. DESIGN TOKENS & BASE TYPOGRAPHY
    ========================================================================= */
    :root {
      --color-ivory: #FBF8F3;
      --color-cream: #F3EDE4;
      --color-beige: #E5DDD0;
      --color-warmwhite: #FFFDF9;
      --color-chocolate: #2C1E16;
      --color-espresso: #1E130D;
      --color-umber: #5E4B40;
      --color-taupe: #8C7A6E;
      --color-gold: #B89758;
      --color-goldlight: #D6BA82;
      --color-ocean: #2C5E6E;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      max-width: 100%;
      overflow-x: clip;
    }

    ::selection {
      background-color: var(--color-gold);
      color: var(--color-warmwhite);
    }

    body {
      background-color: var(--color-ivory);
      color: var(--color-chocolate);
      font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
      margin: 0;
    }

    .font-serif-editorial {
      font-family: 'Cormorant Garamond', Georgia, serif;
    }

    .font-sans-editorial {
      font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
    }

    .font-margin-note {
      font-family: 'Caveat', cursive;
    }

    /* Subtle Fine-Grain Archival Paper Texture */
    .paper-texture {
      background-image:
        radial-gradient(rgba(44, 30, 22, 0.03) 1px, transparent 0),
        linear-gradient(180deg, rgba(255, 253, 249, 0.72) 0%, rgba(243, 237, 228, 0.45) 100%);
      background-size: 24px 24px, 100% 100%;
    }

    /* Soft Atmospheric Blended Color Washes Between Sections */
    .soft-blend-wash {
      position: relative;
      overflow: hidden;
    }

    .soft-blend-wash::before {
      content: "";
      position: absolute;
      inset: 0;
      pointer-events: none;
      z-index: 0;
    }

    .soft-blend-wash > * {
      position: relative;
      z-index: 1;
    }

    .blend-cover-to-book::after {
      content: "";
      position: absolute;
      left: -8%;
      right: -8%;
      bottom: -56px;
      height: 112px;
      pointer-events: none;
      z-index: 12;
      filter: blur(22px);
      background: radial-gradient(
        ellipse at 50% 50%,
        rgba(243, 237, 228, 0.96) 0%,
        rgba(235, 226, 212, 0.72) 48%,
        rgba(243, 237, 228, 0) 78%
      );
    }

    .blend-book-to-toc::before {
      background:
        radial-gradient(
          ellipse 95% 130px at 50% 0%,
          rgba(243, 237, 228, 0.92) 0%,
          rgba(246, 240, 231, 0.55) 45%,
          rgba(251, 248, 243, 0) 78%
        ),
        radial-gradient(
          circle at 18% 12%,
          rgba(214, 186, 130, 0.14) 0%,
          transparent 42%
        ),
        radial-gradient(
          circle at 84% 18%,
          rgba(168, 192, 182, 0.14) 0%,
          transparent 44%
        );
    }

    .blend-toc-to-chapter1::before {
      background:
        radial-gradient(
          ellipse 96% 145px at 50% 0%,
          rgba(246, 240, 231, 0.95) 0%,
          rgba(248, 243, 235, 0.58) 48%,
          rgba(251, 248, 243, 0) 80%
        ),
        radial-gradient(
          circle at 22% 10%,
          rgba(236, 206, 196, 0.16) 0%,
          transparent 44%
        ),
        radial-gradient(
          circle at 78% 14%,
          rgba(214, 186, 130, 0.15) 0%,
          transparent 45%
        );
    }

    .blend-toc-to-chapter2::before {
      background:
        radial-gradient(
          ellipse 96% 145px at 50% 0%,
          rgba(245, 239, 229, 0.95) 0%,
          rgba(248, 243, 235, 0.58) 48%,
          rgba(251, 248, 243, 0) 80%
        ),
        radial-gradient(
          circle at 16% 12%,
          rgba(162, 190, 184, 0.15) 0%,
          transparent 45%
        ),
        radial-gradient(
          circle at 85% 10%,
          rgba(236, 206, 196, 0.14) 0%,
          transparent 44%
        );
    }

    .blend-chapter-to-footer {
      background:
        radial-gradient(
          ellipse 100% 95px at 50% 0%,
          rgba(251, 248, 243, 0.24) 0%,
          rgba(184, 151, 88, 0.12) 38%,
          rgba(44, 30, 22, 0) 76%
        ),
        linear-gradient(180deg, #3A271D 0%, #2C1E16 28%, #241811 100%);
    }

    /* =========================================================================
       2. OPENING CINEMATIC COVER & 3D HARDCOVER BOOK TRANSITION
    ========================================================================= */
    @keyframes kenBurnsCinematic {
      0% { transform: scale(1.04) translate3d(0, 0, 0); }
      50% { transform: scale(1.10) translate3d(-0.8%, -0.6%, 0); }
      100% { transform: scale(1.04) translate3d(0, 0, 0); }
    }
    .animate-cinematic-bg {
      animation: kenBurnsCinematic 28s ease-in-out infinite;
    }

    @keyframes scrollThread {
      0% { transform: translateY(-100%); opacity: 0; }
      45% { opacity: 1; }
      100% { transform: translateY(100%); opacity: 0; }
    }
    .animate-scroll-thread {
      animation: scrollThread 2.4s cubic-bezier(0.65, 0, 0.35, 1) infinite;
    }

    .book-3d-stage {
      perspective: 2200px;
      perspective-origin: 50% 48%;
      position: relative;
      z-index: 20;
      transition: transform 1.2s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .book-3d-stage.is-warping {
      transform: scale(1.14) translateY(-8px);
    }

    @media (min-width: 768px) {
      .book-3d-stage.is-warping {
        transform: scale(1.22) translateY(-10px);
      }
    }

    .book-3d-assembly {
      position: relative;
      transform-style: preserve-3d;
      transition: transform 0.9s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .book-3d-assembly:not(.is-book-open):hover {
      transform: rotateY(-6deg) rotateX(2deg) translateY(-6px);
    }

    .book-base-page {
      background:
        radial-gradient(circle at 20% 50%, rgba(44, 30, 22, 0.06) 0%, transparent 18%),
        linear-gradient(135deg, #FFFDF9 0%, #F5EFE6 100%);
      box-shadow:
        0 26px 65px -15px rgba(24, 15, 10, 0.35),
        inset 12px 0 24px rgba(44, 30, 22, 0.08);
    }

    .book-paper-sheet {
      position: absolute;
      top: 5px;
      bottom: 5px;
      left: 10px;
      right: 6px;
      transform-origin: left center;
      transform-style: preserve-3d;
      backface-visibility: visible;
      border-top-right-radius: 1.35rem;
      border-bottom-right-radius: 1.35rem;
      border-top-left-radius: 0.25rem;
      border-bottom-left-radius: 0.25rem;
      border-right: 1px solid rgba(184, 151, 88, 0.32);
      background:
        repeating-linear-gradient(
          180deg,
          transparent 0px,
          transparent 26px,
          rgba(184, 151, 88, 0.08) 27px
        ),
        linear-gradient(90deg, #E6DBC9 0%, #F7F1E7 10%, #FFFDF9 55%, #F5EEE3 100%);
      box-shadow:
        2px 6px 16px rgba(30, 19, 13, 0.12),
        inset 10px 0 18px rgba(44, 30, 22, 0.06);
      pointer-events: none;
      will-change: transform;
      transition:
        transform 0.72s cubic-bezier(0.32, 0.04, 0.2, 1) var(--close-delay, 0s),
        box-shadow 0.72s ease var(--close-delay, 0s);
    }

    .book-paper-sheet::before {
      content: "";
      position: absolute;
      top: 1.75rem;
      left: 2.25rem;
      right: 2.25rem;
      height: 1px;
      background: linear-gradient(90deg, rgba(184, 151, 88, 0.38), rgba(44, 94, 110, 0.22), transparent);
    }

    .book-paper-sheet::after {
      content: "";
      position: absolute;
      bottom: 1.75rem;
      right: 2.25rem;
      width: 3.5rem;
      height: 1px;
      background: rgba(184, 151, 88, 0.3);
    }

    .book-3d-assembly.is-book-open .book-paper-sheet {
      transition:
        transform 1.05s cubic-bezier(0.28, 0.05, 0.22, 1) var(--open-delay, 0.1s),
        box-shadow 1.05s ease var(--open-delay, 0.1s);
      box-shadow: -8px 12px 24px rgba(30, 19, 13, 0.16);
    }

    .book-3d-assembly.is-book-open .sheet-1 { --open-delay: 0.10s; transform: rotateY(-161deg); }
    .book-3d-assembly.is-book-open .sheet-2 { --open-delay: 0.18s; transform: rotateY(-158.5deg); }
    .book-3d-assembly.is-book-open .sheet-3 { --open-delay: 0.26s; transform: rotateY(-156deg); }
    .book-3d-assembly.is-book-open .sheet-4 { --open-delay: 0.34s; transform: rotateY(-153.5deg); }
    .book-3d-assembly.is-book-open .sheet-5 { --open-delay: 0.42s; transform: rotateY(-151deg); }
    .book-3d-assembly.is-book-open .sheet-6 { --open-delay: 0.50s; transform: rotateY(-148.5deg); }
    .book-3d-assembly.is-book-open .sheet-7 { --open-delay: 0.58s; transform: rotateY(-146deg); }

    .sheet-7 { --close-delay: 0.00s; }
    .sheet-6 { --close-delay: 0.05s; }
    .sheet-5 { --close-delay: 0.10s; }
    .sheet-4 { --close-delay: 0.15s; }
    .sheet-3 { --close-delay: 0.20s; }
    .sheet-2 { --close-delay: 0.25s; }
    .sheet-1 { --close-delay: 0.30s; }

    .journal-hardcover-3d {
      position: relative;
      z-index: 15;
      transform-origin: left center;
      transform-style: preserve-3d;
      cursor: pointer;
      touch-action: manipulation;
      transition: transform 1.2s cubic-bezier(0.32, 0.04, 0.2, 1);
    }

    .book-3d-assembly.is-book-open .journal-hardcover-3d {
      transform: rotateY(-165deg);
      pointer-events: none;
    }

    .hardcover-front-face {
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
      position: relative;
      z-index: 2;
      background: linear-gradient(145deg, rgba(44, 30, 22, 0.98) 0%, rgba(28, 17, 11, 1) 100%);
      box-shadow:
        -12px 22px 55px rgba(20, 12, 8, 0.45),
        inset 6px 0 14px rgba(255, 255, 255, 0.06),
        inset -2px 0 6px rgba(0, 0, 0, 0.5);
    }

    .hardcover-inner-face {
      position: absolute;
      inset: 0;
      pointer-events: none;
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
      transform: rotateY(180deg);
      background:
        radial-gradient(rgba(184, 151, 88, 0.08) 1px, transparent 0),
        linear-gradient(135deg, #F3EDE4 0%, #E8DFD1 100%);
      background-size: 22px 22px, 100% 100%;
      border: 1px solid rgba(184, 151, 88, 0.45);
      box-shadow: inset -14px 0 28px rgba(44, 30, 22, 0.14);
    }

    .book-spine-crease {
      background: linear-gradient(
        90deg,
        rgba(255, 255, 255, 0.08) 0%,
        rgba(0, 0, 0, 0.45) 35%,
        rgba(214, 186, 130, 0.18) 55%,
        rgba(0, 0, 0, 0.35) 80%,
        transparent 100%
      );
    }

    /* Locked Journal Interior State */
    #journal-interior.is-locked {
      display: none;
    }

    #journal-interior.is-unlocking {
      animation: interiorFadeArrive 0.85s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    @keyframes interiorFadeArrive {
      from { opacity: 0; transform: translateY(16px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .warp-veil {
      background: radial-gradient(circle at center, rgba(255, 253, 249, 0.96) 0%, rgba(251, 248, 243, 0.99) 70%);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.5s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .warp-veil.is-active {
      opacity: 1;
      pointer-events: auto;
    }

    /* =========================================================================
       3. OPEN-BOOK SPREAD (TABLE OF CONTENTS) & PAGE TRANSITIONS
    ========================================================================= */
    .open-book-spread {
      background: var(--color-warmwhite);
      box-shadow:
        0 25px 70px -20px rgba(44, 30, 22, 0.16),
        0 0 0 1px rgba(184, 151, 88, 0.3);
    }

    @media (min-width: 1024px) {
      .book-center-gutter {
        background: linear-gradient(
          90deg,
          transparent 0%,
          rgba(44, 30, 22, 0.06) 49%,
          rgba(44, 30, 22, 0.12) 50%,
          rgba(44, 30, 22, 0.05) 51%,
          transparent 100%
        );
      }
    }

    .toc-chapter-item {
      transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1), background-color 0.3s ease, border-color 0.3s ease, box-shadow 0.3s ease;
    }
    .toc-chapter-item:hover {
      transform: translateX(4px);
      background-color: rgba(243, 237, 228, 0.75);
    }
    .toc-chapter-item.is-selected-chapter {
      background-color: #FFFDF9;
      border-color: #B89758;
      box-shadow: 0 14px 34px -14px rgba(44, 30, 22, 0.16);
    }

    .chapter-view-panel {
      animation: chapterPanelReveal 0.55s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }
    @keyframes chapterPanelReveal {
      from { opacity: 0; transform: translateY(14px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .postcard-stamp-mark {
      border: 1px dashed rgba(184, 151, 88, 0.65);
    }

    /* =========================================================================
       4. HANDWRITTEN KEEPSAKE CARD (#afrah-ricky-keepsake)
    ========================================================================= */
    .review-body-clamped {
      display: -webkit-box;
      -webkit-box-orient: vertical;
      -webkit-line-clamp: 4;
      overflow: hidden;
      max-height: 6.85rem;
    }

    .keepsake-tape-left {
      position: absolute;
      top: -11px;
      left: 42px;
      width: 84px;
      height: 22px;
      background: rgba(226, 206, 168, 0.72);
      border: 1px solid rgba(184, 151, 88, 0.35);
      transform: rotate(-8deg);
      box-shadow: 0 2px 6px rgba(44, 30, 22, 0.08);
      z-index: 15;
    }

    .keepsake-tape-right {
      position: absolute;
      top: -11px;
      right: 92px;
      width: 84px;
      height: 22px;
      background: rgba(226, 206, 168, 0.72);
      border: 1px solid rgba(184, 151, 88, 0.35);
      transform: rotate(7deg);
      box-shadow: 0 2px 6px rgba(44, 30, 22, 0.08);
      z-index: 15;
    }

    .keepsake-lined-paper {
      background-color: #FBF8F3;
    }

    .keepsake-scan-crop {
      clip-path: inset(0 0 8% 0 round 0.5rem);
    }

    /* Modal & Lightbox Backdrop Blur */
    .journal-modal-backdrop {
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.35s ease;
    }
    .journal-modal-backdrop.is-open {
      opacity: 1;
      pointer-events: auto;
    }
    .journal-modal-sheet {
      transform: translateY(18px) scale(0.98);
      opacity: 0;
      transition: transform 0.45s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.4s ease;
    }
    .journal-modal-backdrop.is-open .journal-modal-sheet {
      transform: translateY(0) scale(1);
      opacity: 1;
    }

    /* =========================================================================
       5. INTERACTIVE EDITORIAL BRIDE & GROOM FIGURINES + NATURAL ANIMATION
    ========================================================================= */
    @keyframes figurineGentleFloat {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      25% { transform: translateY(-4px) rotate(1.8deg); }
      50% { transform: translateY(-6.5px) rotate(0.6deg); }
      75% { transform: translateY(-3px) rotate(-1.5deg); }
    }

    @keyframes groomGentleFloat {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      25% { transform: translateY(-3px) rotate(-1.6deg); }
      50% { transform: translateY(-6px) rotate(-0.5deg); }
      75% { transform: translateY(-4px) rotate(1.7deg); }
    }

    /* Subtle romantic nod / head tilt & veil/bouquet breeze */
    @keyframes brideHeadNod {
      0%, 100% { transform: rotate(0deg) translateY(0px); }
      35% { transform: rotate(3.2deg) translateY(0.8px); }
      70% { transform: rotate(-2.2deg) translateY(-0.5px); }
    }

    @keyframes groomHeadNod {
      0%, 100% { transform: rotate(0deg) translateY(0px); }
      30% { transform: rotate(-2.8deg) translateY(0.7px); }
      68% { transform: rotate(2.4deg) translateY(-0.5px); }
    }

    @keyframes veilBreezeSway {
      0%, 100% { transform: rotate(0deg) scaleX(1); }
      50% { transform: rotate(-2.8deg) scaleX(1.03); }
    }

    @keyframes bouquetSoftBreath {
      0%, 100% { transform: translate(0px, 0px) rotate(0deg) scale(1); }
      50% { transform: translate(0px, -1.6px) rotate(2.5deg) scale(1.02); }
    }

    @keyframes figurineJoyTap {
      0% { transform: scale(1) rotate(0deg); }
      25% { transform: scale(1.06, 0.95) rotate(-3.5deg); }
      55% { transform: scale(0.97, 1.05) rotate(3.5deg); }
      80% { transform: scale(1.02, 0.99) rotate(-1deg); }
      100% { transform: scale(1) rotate(0deg); }
    }

    @keyframes heartCelebrationPop {
      0% { opacity: 0; transform: translate(-50%, 6px) scale(0.5); }
      25% { opacity: 1; transform: translate(-50%, -10px) scale(1.12); }
      80% { opacity: 1; transform: translate(-50%, -20px) scale(1); }
      100% { opacity: 0; transform: translate(-50%, -28px) scale(0.85); }
    }

    @keyframes brideThrowHop {
      0% { transform: translateY(0) rotate(0deg) scale(1); }
      22% { transform: translateY(4px) rotate(-7deg) scale(0.97); }
      48% { transform: translateY(-14px) rotate(9deg) scale(1.04); }
      72% { transform: translateY(-3px) rotate(-2deg) scale(1); }
      100% { transform: translateY(0) rotate(0deg) scale(1); }
    }

    @keyframes bouquetArcFlight {
      0% { opacity: 1; transform: translate(0px, 0px) rotate(0deg) scale(1); }
      38% { opacity: 1; transform: translate(-58px, -112px) rotate(-210deg) scale(1.26); }
      72% { opacity: 1; transform: translate(-112px, -42px) rotate(-420deg) scale(1.12); }
      92% { opacity: 0.9; transform: translate(-136px, 24px) rotate(-530deg) scale(0.95); }
      100% { opacity: 0; transform: translate(-145px, 38px) rotate(-560deg) scale(0.8); }
    }

    @keyframes petalSparkleDrift {
      0% { opacity: 0; transform: translate(0, 0) scale(0.4) rotate(0deg); }
      20% { opacity: 1; transform: translate(var(--px, -20px), var(--py, -45px)) scale(1.05) rotate(90deg); }
      100% { opacity: 0; transform: translate(calc(var(--px, -20px) * 1.9), calc(var(--py, -45px) + 52px)) scale(0.65) rotate(260deg); }
    }

    .wedding-figurine-charm {
      touch-action: none;
      user-select: none;
      -webkit-user-select: none;
      cursor: grab;
      filter: drop-shadow(0 14px 22px rgba(44, 30, 22, 0.16));
      transition: filter 0.28s ease, transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .wedding-figurine-charm:hover {
      filter: drop-shadow(0 18px 26px rgba(184, 151, 88, 0.36));
      transform: translateY(-2px) scale(1.025);
    }

    .wedding-figurine-charm:active,
    .wedding-figurine-charm.is-dragging {
      cursor: grabbing;
      filter: drop-shadow(0 20px 30px rgba(44, 30, 22, 0.24));
      z-index: 35;
    }

    .wedding-figurine-charm:not(.is-dragging) .figurine-bob-inner {
      animation: figurineGentleFloat 4.2s ease-in-out infinite;
    }

    .wedding-figurine-charm.groom-charm:not(.is-dragging) .figurine-bob-inner {
      animation: groomGentleFloat 4.4s ease-in-out infinite;
      animation-delay: -1.8s;
    }

    .wedding-figurine-charm.is-tapped .figurine-bob-inner {
      animation: figurineJoyTap 0.65s cubic-bezier(0.22, 1, 0.36, 1) !important;
    }

    .bride-head-group {
      transform-origin: 55px 46px;
      animation: brideHeadNod 4.8s ease-in-out infinite;
    }

    .groom-head-group {
      transform-origin: 55px 45px;
      animation: groomHeadNod 5.1s ease-in-out infinite;
      animation-delay: -1.4s;
    }

    .bride-veil-breeze {
      transform-origin: 55px 38px;
      animation: veilBreezeSway 5.4s ease-in-out infinite;
    }

    #bride-held-bouquet {
      transform-origin: 55px 77px;
      animation: bouquetSoftBreath 3.6s ease-in-out infinite;
      transition: opacity 0.2s ease;
    }

    .wedding-figurine-charm:hover .bride-head-group {
      animation-duration: 2.6s;
    }

    .wedding-figurine-charm:hover .groom-head-group {
      animation-duration: 2.8s;
    }

    .bride-charm.is-tossing .figurine-bob-inner {
      animation: brideThrowHop 0.85s cubic-bezier(0.22, 1, 0.36, 1) !important;
    }

    .tossed-bouquet-flying {
      animation: bouquetArcFlight 1.35s cubic-bezier(0.22, 0.85, 0.36, 1) forwards;
    }

    .tossed-petal-particle {
      animation: petalSparkleDrift 1.35s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .figurine-heart-burst {
      animation: heartCelebrationPop 1.45s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    #wedding-figurines-playground {
      transition: opacity 0.65s cubic-bezier(0.22, 1, 0.36, 1);
    }

    @media (prefers-reduced-motion: reduce) {
      .wedding-figurine-charm .figurine-bob-inner,
      .bride-head-group,
      .groom-head-group,
      .bride-veil-breeze,
      #bride-held-bouquet {
        animation: none !important;
      }
    }
  </style>
</head>
<body class="antialiased">

  <!-- Page-Turn Transition Curtain -->
  <div id="page-turn-curtain" class="fixed inset-0 z-50 pointer-events-none opacity-0 bg-gradient-to-r from-transparent via-[#FFFDF9] to-transparent" aria-hidden="true"></div>

  <!-- Fullscreen Warm Ivory Warp Dissolve Veil -->
  <div id="warp-veil" class="warp-veil fixed inset-0 z-50" aria-hidden="true"></div>

  <!-- ======================================================================= -->
  <!-- TOP STICKY JOURNAL RIBBON NAVIGATION (NO TOP NAVIGATION LINK BAR)       -->
  <!-- ======================================================================= -->
  <header id="journal-ribbon-nav" class="fixed top-0 left-0 right-0 z-40 transition-all duration-500 text-[#FFFDF9] border-b border-white/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-8 lg:px-10 h-16 sm:h-20 flex items-center justify-between gap-2">

      <a href="#opening-cover" class="flex items-center shrink-0 focus:outline-none group" aria-label="Amari Phuket Home">
        <img
          id="nav-crest"
          src="https://i.postimg.cc/NjftsHf1/IMG-9509.png"
          alt="Amari Phuket Logo"
          class="h-11 sm:h-16 md:h-[72px] w-auto object-contain transition-transform duration-300 group-hover:scale-[1.03]"
        />
      </a>

      <div class="flex items-center gap-2 sm:gap-3 min-w-0">
        <span
          id="locked-status-pill"
          class="inline-flex items-center gap-1.5 sm:gap-2 text-[9px] sm:text-[10px] tracking-[0.14em] sm:tracking-[0.2em] uppercase px-2.5 sm:px-3.5 py-1.5 rounded-full border border-white/25 text-white/85 transition-colors duration-500 truncate"
        >
          <span class="w-1.5 h-1.5 rounded-full bg-[#D6BA82] shrink-0"></span>
          <span class="sm:hidden">Locked &bull; Tap Cover</span>
          <span class="hidden sm:inline">Locked &bull; Open Cover to Read</span>
        </span>

        <span
          id="active-page-badge"
          class="hidden text-[9px] sm:text-[10px] tracking-[0.16em] sm:tracking-[0.22em] uppercase px-2.5 sm:px-3.5 py-1.5 rounded-full border border-[#E5DDD0] text-[#2C5E6E] transition-colors duration-500 truncate max-w-[130px] sm:max-w-none"
        >
          Contents
        </span>

        <button
          id="close-book-btn"
          type="button"
          title="Close Journal Cover"
          class="hidden items-center gap-1.5 text-[9px] sm:text-[10px] tracking-[0.16em] sm:tracking-[0.2em] uppercase px-2.5 sm:px-3.5 py-1.5 rounded-full bg-[#2C1E16] text-[#D6BA82] border border-[#B89758]/50 hover:bg-[#B89758] hover:text-[#1E130D] transition-colors duration-300 cursor-pointer shrink-0"
        >
          <span>Close</span>
          <span class="hidden sm:inline">Book</span>
        </button>

        <button id="mobile-drawer-btn" type="button" aria-label="Open Journal Index" class="hidden p-2 rounded-lg focus:outline-none shrink-0">
          <svg id="burger-open" class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.4" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 7h16M4 12h16M4 17h10" />
          </svg>
          <svg id="burger-close" class="w-6 h-6 hidden" fill="none" stroke="currentColor" stroke-width="1.4" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile Journal Index Drawer -->
    <div id="mobile-drawer" class="hidden lg:hidden bg-[#FBF8F3] text-[#2C1E16] border-b border-[#E5DDD0] px-5 pt-4 pb-7 shadow-xl">
      <div class="flex items-center justify-between mb-3">
        <p class="text-[10px] tracking-[0.24em] uppercase text-[#B89758]">Wedding Journal Index</p>
        <button id="mobile-close-book-btn" type="button" class="text-[10px] tracking-[0.18em] uppercase text-[#2C1E16] underline">
          Close Book
        </button>
      </div>
      <nav class="flex flex-col space-y-3 text-xs tracking-[0.16em] uppercase">
        <a href="#table-of-contents" class="mobile-chapter-link py-2 border-b border-[#E5DDD0]/60">Contents</a>
        <button type="button" data-select-chapter="reviews" data-scroll-target="chapter-1" class="mobile-chapter-link text-left py-2 border-b border-[#E5DDD0]/60 uppercase tracking-[0.16em]">I. Always &amp; Forever &mdash; Wedding Stories</button>
        <button type="button" data-select-chapter="views" data-scroll-target="chapter-2" class="mobile-chapter-link text-left py-2 border-b border-[#E5DDD0]/60 uppercase tracking-[0.16em]">II. Wedding Moment &mdash; Venues</button>
        <a href="#final-chapter" class="mobile-chapter-link py-2 text-[#2C5E6E] font-medium">Our Brands &mdash; ONYX Portfolio</a>
      </nav>
    </div>
  </header>


  <!-- ======================================================================= -->
  <!-- 1A. FULL-SCREEN CINEMATIC OPENING HERO                                  -->
  <!-- ======================================================================= -->
  <section id="opening-cover" data-page-label="Cover" class="relative w-full h-screen min-h-[100dvh] m-0 p-0 overflow-hidden flex flex-col justify-between bg-[#1E130D] text-[#FFFDF9]">
    <div class="absolute inset-0 w-full h-full m-0 p-0 z-0 overflow-hidden">
      <img
        id="hero-bg-image"
        src="https://i.postimg.cc/B6m354gH/Wedding-Experience-01.jpg"
        alt="Amari Phuket aerial beachfront pool and coastal ocean view"
        class="block absolute inset-0 w-full h-full max-w-none m-0 p-0 object-cover object-center animate-cinematic-bg"
      />
      <div class="absolute inset-0 bg-gradient-to-b from-[#1E130D]/65 via-[#2C1E16]/35 to-[#1E130D]/85"></div>
    </div>

    <div class="h-16 sm:h-20"></div>

    <div class="relative z-10 max-w-4xl mx-auto px-5 sm:px-6 text-center my-auto py-12 sm:py-16">
      <p class="text-[10px] sm:text-xs tracking-[0.28em] sm:tracking-[0.36em] uppercase text-[#D6BA82] mb-4 sm:mb-5">
        Patong Bay &bull; Phuket, Thailand
      </p>
      <h1 class="font-serif-editorial text-4xl sm:text-7xl md:text-8xl tracking-[0.12em] sm:tracking-[0.14em] uppercase font-light text-[#FFFDF9] leading-none mb-4 sm:mb-5">
        AMARI PHUKET
      </h1>
      <p class="font-serif-editorial italic text-xl sm:text-3xl md:text-4xl text-[#FBF8F3]/90 font-light tracking-wide">
        Guest Experience Journal
      </p>
    </div>

    <div class="relative z-10 pb-8 flex flex-col items-center justify-center">
      <a href="#book-cover-section" class="group flex flex-col items-center gap-3 text-[#FBF8F3]/80 hover:text-[#D6BA82] transition-colors">
        <span class="text-[10px] tracking-[0.28em] sm:tracking-[0.32em] uppercase">Scroll to Explore</span>
        <div class="w-[1px] h-10 sm:h-11 bg-white/25 overflow-hidden relative">
          <div class="w-full h-full bg-[#D6BA82] animate-scroll-thread"></div>
        </div>
      </a>
    </div>
  </section>


  <!-- ======================================================================= -->
  <!-- 1B. SMOOTH TRANSITION: 3D INTERACTIVE HARDCOVER JOURNAL COVER           -->
  <!-- ======================================================================= -->
  <section id="book-cover-section" data-page-label="Journal Cover" class="soft-blend-wash blend-cover-to-book min-h-screen flex flex-col justify-center py-20 sm:py-28 lg:py-32 px-4 sm:px-6 bg-[#F3EDE4] relative overflow-visible">
    <div class="max-w-5xl mx-auto text-center mb-8 sm:mb-12 journal-reveal px-2">
      <p class="text-[10px] sm:text-[11px] tracking-[0.26em] sm:tracking-[0.3em] uppercase text-[#2C5E6E] font-medium mb-2.5 sm:mb-3">
        NICE TO SEE YOU TODAY
      </p>
      <h2 class="font-serif-editorial text-3xl sm:text-5xl font-light text-[#2C1E16] leading-tight">
        Brighten Your World with Amari Phuket
      </h2>
      <p id="cover-instruction-text" class="text-xs sm:text-sm text-[#8C7A6E] font-light mt-2.5 sm:mt-3 max-w-md mx-auto leading-relaxed">
        The pages inside are sealed. Click <span class="text-[#2C1E16] font-medium">Open the Journal</span> to unlock and enter the chapters.
      </p>
    </div>

    <!-- 3D Perspective Book Stage -->
    <div id="book-3d-stage" class="book-3d-stage max-w-xl mx-auto w-full journal-reveal">
      <div id="book-3d-assembly" class="book-3d-assembly">

        <!-- UNDERNEATH BASE PAGE -->
        <div class="book-base-page absolute inset-0 rounded-r-2xl sm:rounded-r-3xl rounded-l-md p-6 sm:p-14 border border-[#B89758]/40 flex flex-col justify-between text-center select-none" aria-hidden="true">
          <div class="text-center text-[10px] tracking-[0.26em] uppercase text-[#8C7A6E]">
            <span>AMARI PHUKET</span>
          </div>

          <div class="my-auto py-6">
            <p class="font-serif-editorial italic text-xl sm:text-3xl text-[#5E4B40]">
              “You’re my favorite chapter”
            </p>
          </div>

          <div class="h-3" aria-hidden="true"></div>
        </div>

        <!-- MULTI-PAGE CASCADE OF 7 PARCHMENT SHEETS -->
        <div class="book-paper-sheet sheet-7" aria-hidden="true"></div>
        <div class="book-paper-sheet sheet-6" aria-hidden="true"></div>
        <div class="book-paper-sheet sheet-5" aria-hidden="true"></div>
        <div class="book-paper-sheet sheet-4" aria-hidden="true"></div>
        <div class="book-paper-sheet sheet-3" aria-hidden="true"></div>
        <div class="book-paper-sheet sheet-2" aria-hidden="true"></div>
        <div class="book-paper-sheet sheet-1" aria-hidden="true"></div>

        <!-- SWINGING 3D LEATHER HARDCOVER -->
        <div
          id="interactive-book-cover"
          role="button"
          tabindex="0"
          aria-label="Open the Amari Phuket Guest Experience Journal"
          class="journal-hardcover-3d rounded-r-2xl sm:rounded-r-3xl rounded-l-md"
        >
          <!-- FRONT FACE -->
          <div class="hardcover-front-face relative rounded-r-2xl sm:rounded-r-3xl rounded-l-md p-5 sm:p-14 text-[#FBF8F3] border border-[#B89758]/40">
            <div class="book-spine-crease absolute top-0 bottom-0 left-0 w-5 sm:w-9 rounded-l-md"></div>

            <div class="pl-4 pr-2 py-6 sm:p-12 text-center relative">
              <svg class="h-20 sm:h-28 w-auto mx-auto mb-2" viewBox="0 0 218 92" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Amari Logo">
                <g transform="translate(182, 22)">
                  <path d="M0,-19.2 Q5.4,-18.8 9.8,-16.8 Q15.2,-14.8 17.2,-9.6 Q19.6,-5.2 19.2,0 Q19.6,5.4 17.2,9.8 Q15.2,15.2 9.8,17.2 Q5.4,19.6 0,19.2 Q-5.4,19.6 -9.8,17.2 Q-15.2,15.2 -17.2,9.8 Q-19.6,5.2 -19.2,0 Q-19.6,-5.4 -17.2,-9.8 Q-15.2,-15.2 -9.8,-17.2 Q-5.4,-19.6 0,-19.2 Z" fill="#F38820" />
                  <path d="M0,-16.5 C8.5,-16.5 15.8,-10.5 16.5,-2 C17.2,6.8 11.2,14.8 2.5,16.2 C-6.8,17.5 -14.8,11.5 -15.8,2.8 C-16.8,-5.2 -11.5,-11.8 -4.2,-12.5 C1.8,-13 5.8,-9.2 5.5,-4.2 C5.2,0.5 1.2,3.2 -2.8,2.8 C-5.5,2.5 -6.8,0.2 -6.2,-2.2 L-2.8,-1.5 C-3.2,-0.2 -2.2,0.8 -0.8,0.8 C1.2,0.8 2.4,-0.8 2.2,-2.8 C2,-5.5 -0.8,-7.5 -4.2,-7.2 C-8.2,-6.8 -11.8,-2.5 -11.2,2.2 C-10.5,8.2 -4.8,12.2 1.8,11.5 C7.8,10.8 12,5.2 11.5,-1.2 C11,-7.2 6,-11.8 0,-12.2 Z" fill="#E95723" opacity="0.88" />
                  <g stroke="#5C1612" stroke-width="1.35" stroke-linecap="round">
                    <line x1="0" y1="-22.4" x2="0" y2="22.4" />
                    <line x1="-22.4" y1="0" x2="22.4" y2="0" />
                    <line x1="-11.2" y1="-19.4" x2="11.2" y2="19.4" />
                    <line x1="-19.4" y1="-11.2" x2="19.4" y2="11.2" />
                    <line x1="11.2" y1="-19.4" x2="-11.2" y2="19.4" />
                    <line x1="19.4" y1="-11.2" x2="-19.4" y2="11.2" />
                  </g>
                  <circle cx="0" cy="0" r="3.4" fill="#F38820" stroke="#5C1612" stroke-width="1.45" />
                </g>
                <g fill="#F28522">
                  <path d="M22.5 39L32 42.5L47.5 84H37.8L34.4 74.2H18.4L15 84H5.5L22.5 39ZM21.2 66.2H31.6L26.4 51L21.2 66.2Z" />
                  <path d="M52.5 49.5L60.2 51.5V54.6C62.8 51.6 66.4 49.8 70.6 49.8C75.2 49.8 78.6 51.8 80.5 55.2C83.5 51.7 87.5 49.8 92.2 49.8C99.8 49.8 104.5 54.8 104.5 63.2V84H95.3V64.5C95.3 59.8 93 57.4 89.1 57.4C85.2 57.4 82.6 60.1 82.6 64.8V84H73.5V64.5C73.5 59.8 71.2 57.4 67.3 57.4C63.4 57.4 60.8 60.1 60.8 64.8V84H51.6V51.2L52.5 49.5Z" />
                  <path d="M126.2 49.8C136.4 49.8 142.8 54.9 142.8 63.8V85.5L134.2 83.2V81.4C131.6 83.5 128 84.8 123.5 84.8C115.6 84.8 110.2 80.2 110.2 73.6C110.2 66.8 115.8 63 125.2 63H133.6V62.2C133.6 58.6 130.8 56.6 126.1 56.6C122.1 56.6 118.8 57.8 115.6 59.6L112.4 53.2C116.4 51 121 49.8 126.2 49.8ZM125.6 78.2C130.4 78.2 133.6 75.8 133.6 72.2V69.2H125.8C121.2 69.2 119 70.8 119 73.7C119 76.6 121.5 78.2 125.6 78.2Z" />
                  <path d="M150.5 49.5L158.6 51.6V56.4C160.8 52.1 164.6 49.8 169.4 49.8C171.8 49.8 173.8 50.3 175.4 51.2L172.2 59.2C170.7 58.4 169.1 58 167.2 58C162.4 58 159.4 61.2 159.4 67.2V84H150.2V51.2L150.5 49.5Z" />
                  <path d="M180.5 52.8L189.7 49.2V84H180.5V52.8Z" />
                </g>
              </svg>

              <p class="text-[11px] sm:text-sm tracking-[0.34em] sm:tracking-[0.38em] uppercase text-[#B89758] font-normal mb-6 sm:mb-8">
                PHUKET
              </p>

              <p class="font-serif-editorial italic text-xl sm:text-3xl text-[#FBF8F3]/95 mb-1.5 sm:mb-2">
                Guest Experience Journal
              </p>
              <p class="text-xs sm:text-sm text-[#FBF8F3]/65 font-light tracking-wide mb-8 sm:mb-10">
                “Base on true memories”
              </p>

              <button
                id="open-journal-btn"
                type="button"
                class="inline-flex items-center gap-2.5 sm:gap-3 px-6 sm:px-7 py-3 sm:py-3.5 rounded-full bg-[#B89758] hover:bg-[#D6BA82] text-[#1E130D] font-medium text-[11px] sm:text-xs tracking-[0.2em] sm:tracking-[0.22em] uppercase transition-all duration-300 shadow-lg cursor-pointer"
              >
                <span>Open the Journal</span>
                <span aria-hidden="true">&rarr;</span>
              </button>
            </div>
          </div>

          <!-- BACK FACE -->
          <div class="hardcover-inner-face rounded-l-2xl sm:rounded-l-3xl rounded-r-md p-6 sm:p-12 flex flex-col items-center justify-center text-center text-[#2C1E16]" aria-hidden="true">
            <div class="border border-[#B89758]/50 rounded-xl px-5 py-6 sm:px-6 sm:py-8 max-w-xs bg-[#FFFDF9]/80">
              <p class="text-[9px] tracking-[0.3em] uppercase text-[#B89758] mb-2">Ex Libris</p>
              <p class="font-serif-editorial italic text-xl sm:text-2xl text-[#2C1E16] mb-2">Amari Phuket</p>
              <div class="w-10 h-[1px] bg-[#B89758]/60 mx-auto my-3"></div>
              <p class="text-[11px] text-[#5E4B40] font-light leading-relaxed">
                Recorded along the southern headland of Patong Bay, Thailand.
              </p>
            </div>
          </div>
        </div>

      </div>
    </div>

    <!-- INTERACTIVE SHORT-BOB CHIBI BRIDE & GROOM FIGURINES + BOUQUET TOSS -->
    <div id="wedding-figurines-playground" class="pointer-events-none absolute inset-0 z-30 overflow-visible" aria-hidden="false" aria-label="Interactive Bride and Groom Figurines">

      <div
        id="couple-heart-indicator"
        style="display: none; transform: translate(-50%, 0);"
        class="pointer-events-none absolute z-50 px-4 py-1.5 rounded-full bg-[#FFFDF9]/95 border border-[#B89758]/70 shadow-lg items-center gap-1.5 whitespace-nowrap"
      >
        <svg class="w-3.5 h-3.5 text-[#E87A72] shrink-0" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
          <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z" />
        </svg>
        <span id="couple-heart-text" class="font-margin-note text-xl text-[#2C1E16] leading-none">I love you</span>
      </div>

      <div id="bouquet-fx-layer" class="pointer-events-none absolute inset-0 z-40 overflow-visible" aria-hidden="true"></div>

      <!-- CUTE SHORT-BOB CHIBI BRIDE FIGURINE -->
      <div
        id="bride-figurine"
        role="button"
        tabindex="0"
        aria-label="Draggable Cute Short-Hair Bride Figurine"
        title="Drag or tap the Bride!"
        class="wedding-figurine-charm bride-charm pointer-events-auto absolute right-[13.5%] lg:right-[15.5%] bottom-[22%] w-24 lg:w-28 flex flex-col items-center"
      >
        <div class="figurine-bob-inner w-full flex flex-col items-center">
          <svg class="w-full h-auto" viewBox="0 0 110 144" fill="none" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <radialGradient id="brideBlush" cx="50%" cy="50%" r="50%">
                <stop offset="0%" stop-color="#FF9E99" stop-opacity="0.75" />
                <stop offset="100%" stop-color="#FF9E99" stop-opacity="0" />
              </radialGradient>
              <linearGradient id="brideGownGrad" x1="55" y1="68" x2="55" y2="130" gradientUnits="userSpaceOnUse">
                <stop offset="0%" stop-color="#FFFFFF" />
                <stop offset="100%" stop-color="#F7EFE4" />
              </linearGradient>
            </defs>

            <ellipse cx="55" cy="134" rx="25" ry="5.5" fill="#E5DDD0" stroke="#B89758" stroke-width="1" />
            <g class="bride-veil-breeze">
              <path d="M31 38C20 56 18 88 25 114C36 118 74 118 85 114C92 88 90 56 79 38" fill="#FFFDF9" fill-opacity="0.82" stroke="#D6BA82" stroke-width="1.1" stroke-dasharray="2.5 2.5" />
            </g>
            <path d="M42 70C33 88 26 112 27 127C39 132 71 132 83 127C84 112 77 88 68 70H42Z" fill="url(#brideGownGrad)" stroke="#B89758" stroke-width="1.25" />
            <path d="M46 72L38 128M55 72V130M64 72L72 128" stroke="#E5DDD0" stroke-width="1" />
            <path d="M29 123C34 126 39 123 44 126C49 123 55 126 60 123C65 126 70 123 75 126C78 124 80 124 81 123" stroke="#D6BA82" stroke-width="1.1" stroke-linecap="round" />

            <path d="M41 56C35 61 36 70 43 74" stroke="#FCE3D2" stroke-width="4.5" stroke-linecap="round" />
            <path d="M69 56C75 61 74 70 67 74" stroke="#FCE3D2" stroke-width="4.5" stroke-linecap="round" />

            <path d="M41 54C41 49.5 47 48.5 55 51C63 48.5 69 49.5 69 54L68 70H42L41 54Z" fill="#FFFDF9" stroke="#B89758" stroke-width="1.2" />
            <rect x="41.5" y="67.5" width="27" height="3.2" rx="1.6" fill="#D6BA82" />
            <path d="M51 69L55 67.5L51 66V69ZM59 69L55 67.5L59 66V69Z" fill="#B89758" />

            <g class="bride-head-group">
              <path d="M36.5 36C36.5 24 44.5 18.5 55 18.5C65.5 18.5 73.5 24 73.5 36C75 43.5 74.2 50.5 69.5 53C67.2 54.2 64.5 53.5 63.5 51.5H46.5C45.5 53.5 42.8 54.2 40.5 53C35.8 50.5 35 43.5 36.5 36Z" fill="#4E3426" />
              <path d="M37.5 38C36.2 45 38.2 51 43.5 52.2" stroke="#3B261B" stroke-width="1.4" stroke-linecap="round" />
              <path d="M72.5 38C73.8 45 71.8 51 66.5 52.2" stroke="#3B261B" stroke-width="1.4" stroke-linecap="round" />

              <path d="M41 25.5C46 20.5 64 20.5 69 25.5" stroke="#D6BA82" stroke-width="2" stroke-linecap="round" />
              <circle cx="55" cy="21.2" r="2.1" fill="#FFFDF9" stroke="#B89758" stroke-width="0.8" />
              <circle cx="48.5" cy="22.8" r="1.3" fill="#FFFDF9" />
              <circle cx="61.5" cy="22.8" r="1.3" fill="#FFFDF9" />

              <circle cx="55" cy="38.5" r="14.5" fill="#FDE6D8" />

              <path d="M40.5 34.5C42 25.5 51 23.5 59 25.5C64.5 26.8 68 30.2 69.5 34.5C64.5 29.5 57.5 28.5 51 30.5C45.5 32.2 42.5 33.5 40.5 34.5Z" fill="#4E3426" />
              <path d="M40.8 34.5C39.2 41 40.5 47.5 44.5 50.5C42.5 46.5 42.2 41.5 43.2 37.5Z" fill="#4E3426" />
              <path d="M69.2 34.5C70.8 41 69.5 47.5 65.5 50.5C67.5 46.5 67.8 41.5 66.8 37.5Z" fill="#4E3426" />
              <rect x="64.2" y="31.5" width="4.2" height="1.4" rx="0.7" transform="rotate(18 64.2 31.5)" fill="#D6BA82" />

              <circle cx="48.8" cy="39.2" r="2.2" fill="#2C1E16" />
              <circle cx="48.1" cy="38.4" r="0.85" fill="#FFFFFF" />
              <circle cx="61.2" cy="39.2" r="2.2" fill="#2C1E16" />
              <circle cx="60.5" cy="38.4" r="0.85" fill="#FFFFFF" />
              <path d="M46.5 37.8L45.3 37" stroke="#2C1E16" stroke-width="1" stroke-linecap="round" />
              <path d="M63.5 37.8L64.7 37" stroke="#2C1E16" stroke-width="1" stroke-linecap="round" />

              <ellipse cx="45.8" cy="42.5" rx="3.4" ry="2" fill="url(#brideBlush)" />
              <ellipse cx="64.2" cy="42.5" rx="3.4" ry="2" fill="url(#brideBlush)" />
              <path d="M52.5 43.2C53.8 44.8 56.2 44.8 57.5 43.2" stroke="#9E5B50" stroke-width="1.4" stroke-linecap="round" />
            </g>

            <g id="bride-held-bouquet">
              <circle cx="55" cy="76" r="11" fill="#DCE8DE" stroke="#8CA391" stroke-width="1" />
              <circle cx="50.5" cy="73.5" r="3.4" fill="#F69E97" />
              <circle cx="59.5" cy="74" r="3.3" fill="#FFFDF9" stroke="#D6BA82" stroke-width="0.8" />
              <circle cx="55" cy="78.8" r="3.3" fill="#F2C06B" />
              <circle cx="55" cy="72" r="2.6" fill="#FAD2CE" />
              <path d="M52 85L55 88L58 85" stroke="#D6BA82" stroke-width="1.3" stroke-linecap="round" />
            </g>
          </svg>
        </div>
      </div>

      <!-- CUTE CHIBI GROOM FIGURINE -->
      <div
        id="groom-figurine"
        role="button"
        tabindex="0"
        aria-label="Draggable Cute Groom Figurine"
        title="Drag or tap the Groom!"
        class="wedding-figurine-charm groom-charm pointer-events-auto absolute right-[4%] lg:right-[5.5%] bottom-[22%] w-24 lg:w-28 flex flex-col items-center"
      >
        <div class="figurine-bob-inner w-full flex flex-col items-center">
          <svg class="w-full h-auto" viewBox="0 0 110 144" fill="none" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <radialGradient id="groomBlush" cx="50%" cy="50%" r="50%">
                <stop offset="0%" stop-color="#FF9E99" stop-opacity="0.65" />
                <stop offset="100%" stop-color="#FF9E99" stop-opacity="0" />
              </radialGradient>
            </defs>

            <ellipse cx="55" cy="134" rx="25" ry="5.5" fill="#E5DDD0" stroke="#B89758" stroke-width="1" />
            <ellipse cx="47.5" cy="129.5" rx="5.5" ry="2.8" fill="#1E130D" />
            <ellipse cx="62.5" cy="129.5" rx="5.5" ry="2.8" fill="#1E130D" />
            <path d="M42.5 91H53V129H44L42.5 91Z" fill="#2C1E16" />
            <path d="M57 91H67.5L66 129H57V91Z" fill="#2C1E16" />

            <path d="M39 58C33 65 34 76 39 82" stroke="#2C1E16" stroke-width="6.5" stroke-linecap="round" />
            <circle cx="39" cy="82.5" r="2.6" fill="#FBE2CE" />
            <path d="M71 58C77 65 76 76 71 82" stroke="#2C1E16" stroke-width="6.5" stroke-linecap="round" />
            <circle cx="71" cy="82.5" r="2.6" fill="#FBE2CE" />

            <path d="M38 56C38 51.5 42 49.5 47 49.5H63C68 49.5 72 51.5 72 56L69.5 93H40.5L38 56Z" fill="#2C1E16" stroke="#B89758" stroke-width="1.15" />
            <path d="M48 49.5L55 71L62 49.5H48Z" fill="#FFFDF9" />
            <path d="M48 49.5L55 71L45 61L48 49.5Z" fill="#422E22" />
            <path d="M62 49.5L55 71L65 61L62 49.5Z" fill="#422E22" />
            <circle cx="55" cy="76.5" r="1.2" fill="#D6BA82" />
            <circle cx="55" cy="82.5" r="1.2" fill="#D6BA82" />

            <path d="M50.5 52.8L55 54.8L50.5 56.8V52.8ZM59.5 52.8L55 54.8L59.5 56.8V52.8Z" fill="#D6BA82" />
            <circle cx="55" cy="54.8" r="1.5" fill="#B89758" />
            <circle cx="64.5" cy="61.5" r="2.7" fill="#F69E97" />
            <path d="M64.5 64V67.5" stroke="#8CA391" stroke-width="1.3" stroke-linecap="round" />

            <g class="groom-head-group">
              <path d="M39 36C39 23.5 46.5 18.5 55.5 18.5C64.5 18.5 71 24.5 71 36C68.5 30 63.5 27.5 56 27.5C47.5 27.5 42.5 30 39 36Z" fill="#2C1E16" />
              <path d="M53 19C54 15.5 57.5 15 59 17.5C57.5 17.5 56 18.5 55.5 19.5" stroke="#2C1E16" stroke-width="2.4" stroke-linecap="round" />

              <circle cx="55" cy="37.5" r="14.5" fill="#FBE2CE" />
              <path d="M40.5 33.5C42.5 25 51 22.5 59.5 24.5C65 25.8 68.5 29.2 69.5 33.5C64.5 28.8 58 27.5 51 29.2C45.5 30.5 42.5 32 40.5 33.5Z" fill="#2C1E16" />

              <circle cx="48.8" cy="38.2" r="2.2" fill="#2C1E16" />
              <circle cx="48.1" cy="37.4" r="0.85" fill="#FFFFFF" />
              <circle cx="61.2" cy="38.2" r="2.2" fill="#2C1E16" />
              <circle cx="60.5" cy="37.4" r="0.85" fill="#FFFFFF" />

              <ellipse cx="45.8" cy="41.5" rx="3.2" ry="1.8" fill="url(#groomBlush)" />
              <ellipse cx="64.2" cy="41.5" rx="3.2" ry="1.8" fill="url(#groomBlush)" />
              <path d="M52.2 42.2C53.8 44 56.2 44 57.8 42.2" stroke="#9E5B50" stroke-width="1.4" stroke-linecap="round" />
            </g>
          </svg>
        </div>
      </div>

      <div id="figurines-control-bar" class="pointer-events-auto absolute right-[4.5%] lg:right-[6%] bottom-[13.5%] flex flex-col items-center gap-1.5">
        <button
          id="toss-bouquet-btn"
          type="button"
          class="inline-flex items-center gap-1.5 px-3.5 py-1.5 rounded-full bg-[#2C1E16] hover:bg-[#B89758] text-[#FFFDF9] hover:text-[#1E130D] border border-[#B89758]/70 shadow-md text-[10px] tracking-[0.18em] uppercase font-medium transition-all duration-300 cursor-pointer"
        >
          <span aria-hidden="true">&#128144;</span>
          <span>Toss Bouquet</span>
        </button>
        <span id="figurines-hint-tag" class="inline-block px-2.5 py-0.5 rounded-full bg-[#FFFDF9]/85 border border-[#E5DDD0] text-[9px] tracking-[0.18em] uppercase text-[#8C7A6E]">
          Drag Bride &amp; Groom
        </span>
      </div>
    </div>
  </section>


  <!-- ======================================================================= -->
  <!-- LOCKED JOURNAL INTERIOR WRAPPER                                         -->
  <!-- ======================================================================= -->
  <main id="journal-interior" class="is-locked">

    <!-- ===================================================================== -->
    <!-- 2. TABLE OF CONTENTS                                                  -->
    <!-- ===================================================================== -->
    <section id="table-of-contents" data-page-label="Contents" class="soft-blend-wash blend-book-to-toc py-12 sm:py-24 px-4 sm:px-8 lg:px-12 bg-[#FBF8F3] paper-texture relative">
      <div class="max-w-6xl mx-auto journal-reveal relative">

        <div class="open-book-spread relative z-10 rounded-2xl sm:rounded-3xl overflow-hidden border border-[#E5DDD0] bg-[#FBF8F3]">
          <div class="book-center-gutter hidden md:block pointer-events-none absolute inset-y-0 left-1/2 -translate-x-1/2 w-16 z-10"></div>

          <div class="grid grid-cols-1 md:grid-cols-2">

            <!-- LEFT PAGE: FOLIO I -->
            <div class="p-6 sm:p-11 lg:p-16 flex flex-col justify-between border-b md:border-b-0 md:border-r border-[#E5DDD0]/90 bg-[#FFFDF9]">
              <div>
                <div class="flex items-center justify-end text-[10px] tracking-[0.26em] uppercase text-[#8C7A6E] mb-8 sm:mb-16">
                  <span>FOLIO I</span>
                </div>

                <p class="text-[10px] sm:text-[11px] tracking-[0.24em] sm:tracking-[0.28em] uppercase text-[#8C7A6E] font-medium mb-2.5 sm:mb-3">
                  SELECT A CHAPTER
                </p>
                <h2 class="font-serif-editorial text-3xl sm:text-5xl font-normal text-[#2C1E16] leading-[1.1] mb-5 sm:mb-6">
                  Table of <em class="italic">Contents</em>
                </h2>

                <div class="space-y-3.5 sm:space-y-4 text-sm sm:text-[15px] text-[#5E4B40] font-light leading-[1.8] sm:leading-[1.85] max-w-md">
                  <p>
                    Some places are remembered for their views, others for how they make you feel. Here, both become part of every story.
                  </p>
                  <p>
                    Select a chapter to discover the stories and moments behind our special day.
                  </p>
                </div>
              </div>

              <div class="mt-8 sm:mt-16 pt-5 sm:pt-6 border-t border-[#E5DDD0]">
                <p class="font-margin-note italic text-xl sm:text-[26px] text-[#2C5E6E] leading-snug max-w-xs">
                  Brighten Your World with Amari Phuket
                </p>
              </div>
            </div>

            <!-- RIGHT PAGE: CHAPTERS & FOLIOS / FOLIO II -->
            <div class="p-6 sm:p-11 lg:p-16 bg-[#FBF8F3]/85 flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between text-[10px] tracking-[0.22em] sm:tracking-[0.26em] uppercase text-[#8C7A6E] mb-7 sm:mb-12">
                  <span>CHAPTERS &amp; FOLIOS</span>
                  <span>FOLIO II</span>
                </div>

                <div class="space-y-4 sm:space-y-5" role="tablist" aria-label="Journal Chapter Selector">

                  <button
                    id="toc-tab-reviews"
                    type="button"
                    role="tab"
                    aria-selected="true"
                    aria-controls="chapter-1"
                    data-select-chapter="reviews"
                    data-scroll-target="chapter-1"
                    class="toc-chapter-item is-selected-chapter relative w-full text-left group block p-4 sm:p-6 rounded-2xl bg-[#FFFDF9] border border-[#E5DDD0] hover:border-[#B89758] cursor-pointer"
                  >
                    <span id="toc-badge-reviews" class="absolute top-3.5 right-3.5 sm:top-5 sm:right-5 inline-flex items-center justify-center px-2.5 sm:px-3.5 py-1 rounded-full bg-[#2C1E16] text-[#FBF8F3] text-[8px] sm:text-[9px] tracking-[0.16em] sm:tracking-[0.2em] uppercase font-medium">
                      VIEWING
                    </span>

                    <div class="flex items-center gap-3.5 sm:gap-5 pr-14 sm:pr-20">
                      <img
                        src="https://i.postimg.cc/RFNtthCN/Western-wedding-Rim-Talay-Terrace-setup-91.jpg"
                        alt="Always and Forever beachfront loungers overlooking Patong Bay"
                        class="w-14 h-14 sm:w-20 sm:h-20 lg:w-24 lg:h-24 rounded-xl sm:rounded-2xl object-cover border border-[#E5DDD0] shrink-0"
                      />
                      <div class="min-w-0">
                        <span class="block text-[9px] sm:text-[10px] tracking-[0.2em] sm:tracking-[0.24em] uppercase text-[#B89758] font-medium mb-1">
                          CHAPTER I
                        </span>
                        <h3 class="font-serif-editorial text-lg sm:text-[1.35rem] lg:text-[1.5rem] text-[#2B1D14] leading-snug break-words">
                          Always and Forever
                        </h3>
                      </div>
                    </div>
                  </button>

                  <button
                    id="toc-tab-views"
                    type="button"
                    role="tab"
                    aria-selected="false"
                    aria-controls="chapter-2"
                    data-select-chapter="views"
                    data-scroll-target="chapter-2"
                    class="toc-chapter-item relative w-full text-left group block p-4 sm:p-6 rounded-2xl bg-[#FFFDF9]/85 border border-[#E5DDD0] hover:border-[#B89758] cursor-pointer"
                  >
                    <span id="toc-badge-views" class="absolute top-3.5 right-3.5 sm:top-5 sm:right-5 inline-flex flex-col items-center justify-center px-2.5 sm:px-3.5 py-1 rounded-full bg-[#F3EDE4] text-[#8C7A6E] text-[8px] sm:text-[9px] tracking-[0.16em] sm:tracking-[0.2em] uppercase leading-tight">
                      <span>OPEN</span>
                      <span class="text-[10px] leading-none mt-0.5">+</span>
                    </span>

                    <div class="flex items-center gap-3.5 sm:gap-5 pr-14 sm:pr-20">
                      <img
                        src="https://i.postimg.cc/pTbvf1RW/Western-wedding-Rim-Talay-Terrace-setup-70.jpg"
                        alt="Wedding Moment Rim Talay Terrace wedding setup at Amari Phuket"
                        class="w-14 h-14 sm:w-20 sm:h-20 lg:w-24 lg:h-24 rounded-xl sm:rounded-2xl object-cover border border-[#E5DDD0] shrink-0"
                      />
                      <div class="min-w-0">
                        <span class="block text-[9px] sm:text-[10px] tracking-[0.2em] sm:tracking-[0.24em] uppercase text-[#B89758] font-medium mb-1">
                          CHAPTER II
                        </span>
                        <h3 class="font-serif-editorial text-lg sm:text-[1.35rem] lg:text-[1.5rem] text-[#2B1D14] leading-snug break-words">
                          Wedding Moment
                        </h3>
                      </div>
                    </div>
                  </button>

                </div>
              </div>

              <div class="mt-8 sm:mt-12 pt-4 sm:pt-5 border-t border-[#E5DDD0] flex items-center justify-start text-xs text-[#8C7A6E]">
                <span>Currently open: <strong id="toc-active-label" class="font-medium text-[#2C1E16]">Always and Forever</strong></span>
              </div>
            </div>

          </div>
        </div>
      </div>
    </section>


    <!-- ===================================================================== -->
    <!-- 3A. CHAPTER I — ALWAYS AND FOREVER (ALL 4 REVIEWS + KEEPSAKE NOTE)  -->
    <!-- ===================================================================== -->
    <section id="chapter-1" role="tabpanel" aria-labelledby="toc-tab-reviews" data-page-label="I. Always & Forever" class="chapter-view-panel soft-blend-wash blend-toc-to-chapter1 py-16 sm:py-28 lg:py-32 px-4 sm:px-10 lg:px-16 bg-[#FBF8F3] paper-texture">
      <div class="max-w-7xl mx-auto">

        <!-- Chapter Heading -->
        <div class="text-center max-w-2xl mx-auto mb-16 sm:mb-20 journal-reveal">
          <p class="text-[10px] sm:text-[11px] tracking-[0.28em] sm:tracking-[0.3em] uppercase text-[#B89758] font-medium mb-3">
            Chapter I &bull; Love Letters &amp; Celebration Postcards
          </p>
          <h2 class="font-serif-editorial text-4xl sm:text-6xl font-normal text-[#2C1E16] leading-[1.08] mb-4">
            Always and Forever
          </h2>
          <p class="font-serif-editorial italic text-2xl sm:text-3xl text-[#5E4B40] font-light">
            Written by the Sea
          </p>
        </div>

        <!-- TWO-COLUMN EDITORIAL WEDDING REVIEW GRID (ALL 4 REVIEWS) -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 sm:gap-10 items-stretch journal-reveal">

          <!-- Review Card 01: Semone Jardim (Google Review) -->
          <article
            data-review-id="0"
            class="review-editorial-entry bg-[#FFFDF9] border border-[#B89758]/55 rounded-2xl p-5 sm:p-10 shadow-sm hover:border-[#B89758] transition-colors flex flex-col justify-between"
          >
            <div>
              <div class="flex items-start justify-between gap-3 pb-4 sm:pb-5 mb-5 sm:mb-6 border-b border-[#E5DDD0]">
                <div class="min-w-0">
                  <span class="text-[9px] sm:text-[10px] tracking-[0.18em] sm:tracking-[0.24em] uppercase text-[#2C5E6E] font-medium block">
                    Wedding Note No. 01 &bull; Google Review
                  </span>
                  <span class="text-xs text-[#8C7A6E] font-light">Amari Phuket &bull; Verified Guest</span>
                </div>
                <div class="postcard-stamp-mark px-2.5 sm:px-3 py-1 sm:py-1.5 rounded-lg text-center shrink-0">
                  <span class="block text-[9px] tracking-[0.08em] text-[#B89758]">&#9733;&#9733;&#9733;&#9733;&#9733;</span>
                  <span class="font-serif-editorial italic text-xs text-[#5E4B40]">5/5</span>
                </div>
              </div>

              <blockquote class="font-serif-editorial italic text-xl sm:text-2xl text-[#2C1E16] leading-snug mb-3.5 sm:mb-4 line-clamp-2 sm:min-h-[3.6rem]">
                “We had our wedding here and cannot praise the team enough.”
              </blockquote>

              <div class="review-body-clamped space-y-3.5 text-sm sm:text-[15px] text-[#5E4B40] font-light leading-[1.8] sm:leading-[1.85] mb-6 sm:mb-7">
                <p>To Whom it may Concern,</p>
                <p>I am typing this email in order to extend my deepest gratitude to an incredible lady that I had the absolute pleasure of working with.</p>
                <p>In January 2022, I sent an email requesting information about possibly having my wedding at Amari Phuket in March 2022. Residing in South Africa and considering getting married in Thailand seemed like a very big challenge. I realized that this could be very complicated planning my wedding from a completely different continent. I considered all the possible complications such as language barrier, difference in time zones and then obviously my expectations of what I dreamt this special day would entail.</p>
                <p>I was responded to by Usanee. And wow,,,,, from the moment we started emailing I knew I was in the best hands. Usanee was patient, enthusiastic, detail oriented, her responses were of a timeous nature and her support was endless.</p>
                <p>I knew this was all going to be possible with the help of Usanee.</p>
                <p>We had all the plans in place, however when we boarded that plane to fly to Phuket, with all our guests I began to wonder whether this day would meet all my expectations and whether everything we had discussed would materialize.</p>
                <p>I met with Usanee on Wednesday, 16 March (two days before the wedding) and it felt like I had known her my whole life. She was even more excited for my wedding than I was. She was enthusiastically showing us around the property, suggesting possible venue alternatives should the weather not comply. She was so reassuring and passionate and all my nerves were put to ease. I knew my wedding day would be perfect because Usanee was at the forefront of it all.</p>
                <p>Friday arrived.... My wedding day!!!!!!!!!!!! Where do I begin........</p>
                <p>Usanee was there every single step of the way. There was so much to be done yet she was so calm and on top of it all. She took the best care of me and all my guests and I don't know how to possibly thank her enough.</p>
                <p>My wedding was perfect, it was better than I ever could have dreamt. The venue was exquisite, the reception and the decor were just beautiful. The food was amazing and we are still talking about it. Usanee went over and above to make my day the best day of my life.</p>
                <p>I want to inform you that Usanee is truly exceptional at what she does. She is a true asset to your hotel and I truly hope she receives all the recognition that she deserves because she exceeded all my expectations.</p>
                <p>Usanee, thank you so much for making my wedding day the best day of my life! I will cherish the memories forever.</p>
              </div>
            </div>

            <div class="pt-4 border-t border-[#E5DDD0] flex flex-wrap items-center justify-between gap-3">
              <div>
                <p class="font-serif-editorial text-lg sm:text-xl text-[#2C1E16]">Semone Jardim</p>
                <p class="text-[9px] sm:text-[10px] tracking-[0.16em] uppercase text-[#8C7A6E]">Google Review &bull; Amari Wedding</p>
              </div>
              <button
                type="button"
                data-open-review="0"
                class="review-read-more-btn inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-4 sm:py-2 rounded-full bg-[#FBF8F3] hover:bg-[#2C1E16] border border-[#E5DDD0] hover:border-[#2C1E16] text-[9px] sm:text-[10px] tracking-[0.18em] uppercase text-[#B89758] hover:text-[#FFFDF9] font-medium transition-colors cursor-pointer"
              >
                Read More
              </button>
            </div>
          </article>

          <!-- Review Card 02: Brad McDonald (Google Review) -->
          <article
            data-review-id="1"
            class="review-editorial-entry bg-[#FFFDF9] border border-[#E5DDD0] rounded-2xl p-5 sm:p-10 shadow-sm hover:border-[#B89758] transition-colors flex flex-col justify-between"
          >
            <div>
              <div class="flex items-start justify-between gap-3 pb-4 sm:pb-5 mb-5 sm:mb-6 border-b border-[#E5DDD0]">
                <div class="min-w-0">
                  <span class="text-[9px] sm:text-[10px] tracking-[0.18em] sm:tracking-[0.24em] uppercase text-[#2C5E6E] font-medium block">
                    Wedding Note No. 02 &bull; Google Review
                  </span>
                  <span class="text-xs text-[#8C7A6E] font-light">Amari Phuket &bull; Verified Guest</span>
                </div>
                <div class="postcard-stamp-mark px-2.5 sm:px-3 py-1 sm:py-1.5 rounded-lg text-center shrink-0">
                  <span class="block text-[9px] tracking-[0.08em] text-[#B89758]">&#9733;&#9733;&#9733;&#9733;&#9733;</span>
                  <span class="font-serif-editorial italic text-xs text-[#5E4B40]">5/5</span>
                </div>
              </div>

              <blockquote class="font-serif-editorial italic text-xl sm:text-2xl text-[#2C1E16] leading-snug mb-3.5 sm:mb-4 line-clamp-2 sm:min-h-[3.6rem]">
                “Amari Phuket :)”
              </blockquote>

              <div class="review-body-clamped space-y-3.5 text-sm sm:text-[15px] text-[#5E4B40] font-light leading-[1.8] sm:leading-[1.85] mb-6 sm:mb-7">
                <p>
                  Just had our wedding here. Went above and beyond. We highly recommend this place!
                </p>
              </div>
            </div>

            <div class="pt-4 border-t border-[#E5DDD0] flex flex-wrap items-center justify-between gap-3">
              <div>
                <p class="font-serif-editorial text-lg sm:text-xl text-[#2C1E16]">Brad McDonald</p>
                <p class="text-[9px] sm:text-[10px] tracking-[0.16em] uppercase text-[#8C7A6E]">Google Review &bull; Amari Wedding</p>
              </div>
              <button
                type="button"
                data-open-review="1"
                class="review-read-more-btn inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-4 sm:py-2 rounded-full bg-[#FBF8F3] hover:bg-[#2C1E16] border border-[#E5DDD0] hover:border-[#2C1E16] text-[9px] sm:text-[10px] tracking-[0.18em] uppercase text-[#B89758] hover:text-[#FFFDF9] font-medium transition-colors cursor-pointer"
              >
                Read More
              </button>
            </div>
          </article>

          <!-- Review Card 03: Thoa B (TripAdvisor) -->
          <article
            data-review-id="2"
            class="review-editorial-entry bg-[#FFFDF9] border border-[#E5DDD0] rounded-2xl p-5 sm:p-10 shadow-sm hover:border-[#B89758] transition-colors flex flex-col justify-between"
          >
            <div>
              <div class="flex items-start justify-between gap-3 pb-4 sm:pb-5 mb-5 sm:mb-6 border-b border-[#E5DDD0]">
                <div class="min-w-0">
                  <span class="text-[9px] sm:text-[10px] tracking-[0.18em] sm:tracking-[0.24em] uppercase text-[#2C5E6E] font-medium block">
                    Wedding Note No. 03 &bull; TripAdvisor
                  </span>
                  <span class="text-xs text-[#8C7A6E] font-light">Amari Phuket &bull; Verified Guest</span>
                </div>
                <div class="postcard-stamp-mark px-2.5 sm:px-3 py-1 sm:py-1.5 rounded-lg text-center shrink-0">
                  <span class="block text-[9px] tracking-[0.08em] text-[#B89758]">&#9733;&#9733;&#9733;&#9733;&#9733;</span>
                  <span class="font-serif-editorial italic text-xs text-[#5E4B40]">5/5</span>
                </div>
              </div>

              <blockquote class="font-serif-editorial italic text-xl sm:text-2xl text-[#2C1E16] leading-snug mb-3.5 sm:mb-4 line-clamp-2 sm:min-h-[3.6rem]">
                “What a memorable time in Thailand thanks to the team at Amari”
              </blockquote>

              <div class="review-body-clamped space-y-3.5 text-sm sm:text-[15px] text-[#5E4B40] font-light leading-[1.8] sm:leading-[1.85] mb-6 sm:mb-7">
                <p>From the moment we arrived (2am), we were greeted with nothing short of superior hospitality. The receptionist desk staff already knew we were there to get married and greeted us with beautiful florals, wash clothes and tea.</p>
                <p>Our room was upgraded from our regular booking and there were complimentary macaroons, champagne, fresh fruits and snacks upon our arrival. A wonderful and appreciative touch!</p>
                <p>The breakfast buffet at Rim Talay was great, La Gritta had amazing views and fancier foods and the bar by the pool didn't disappoint either. All the staff was extremely sweet and helpful.</p>
                <p>The day before our wedding at Amari we decided to get a two bedroom suite so the wedding party can get ready close by and they upgraded us to a beautiful ocean view with balcony and allowed us to stay there the rest of our stay. Wow such a gift for us! Absolutely gorgeous views and everything was so clean and well kept.</p>
                <p>Our wedding went perfectly and despite having worries about the weather everything that my wedding planner and Ms. Dao helped with turned out amazing.</p>
                <p>The guys in the carts were always so fast and room service was on top of everything and even gave us a take away breakfast since we had a super early check out time.</p>
                <p>The resort was nothing short of 5-star. We had ocean view perks as well since we had the upgraded room. Everyone that came for our wedding was very impressed with the service and the facility itself. Amari is also not far away from the busy touristy area but enough to get a good nights rest without the noise.</p>
                <p>I wanted to add that the night of our wedding Amari surprised us with a decorated bed with flower petals and two huge towel swans. Very impressive! And upon checking out they gifted us with more goodies and champagne as well as a gift pouch and travel accessories.</p>
                <p>The president of Amari gifted us with traditional Thai florals right after we walked down the aisle of our wedding ceremony as well! We felt so spoiled and so cared for! I will definitely recommend staying here and having your wedding here!!!! What a memorable time in Thailand thanks to the team at Amari. Thank you so much!!!!!!</p>
              </div>
            </div>

            <div class="pt-4 border-t border-[#E5DDD0] flex flex-wrap items-center justify-between gap-3">
              <div>
                <p class="font-serif-editorial text-lg sm:text-xl text-[#2C1E16]">Thoa B</p>
                <p class="text-[9px] sm:text-[10px] tracking-[0.16em] uppercase text-[#8C7A6E]">TripAdvisor &bull; Amari Wedding</p>
              </div>
              <button
                type="button"
                data-open-review="2"
                class="review-read-more-btn inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-4 sm:py-2 rounded-full bg-[#FBF8F3] hover:bg-[#2C1E16] border border-[#E5DDD0] hover:border-[#2C1E16] text-[9px] sm:text-[10px] tracking-[0.18em] uppercase text-[#B89758] hover:text-[#FFFDF9] font-medium transition-colors cursor-pointer"
              >
                Read More
              </button>
            </div>
          </article>

          <!-- Review Card 04: Daniel K (TripAdvisor — Amari Wedding) -->
          <article
            data-review-id="3"
            class="review-editorial-entry bg-[#FFFDF9] border border-[#E5DDD0] rounded-2xl p-5 sm:p-10 shadow-sm hover:border-[#B89758] transition-colors flex flex-col justify-between"
          >
            <div>
              <div class="flex items-start justify-between gap-3 pb-4 sm:pb-5 mb-5 sm:mb-6 border-b border-[#E5DDD0]">
                <div class="min-w-0">
                  <span class="text-[9px] sm:text-[10px] tracking-[0.18em] sm:tracking-[0.24em] uppercase text-[#2C5E6E] font-medium block">
                    Wedding Note No. 04 &bull; TripAdvisor
                  </span>
                  <span class="text-xs text-[#8C7A6E] font-light">Amari Wedding &bull; Verified Guest</span>
                </div>
                <div class="postcard-stamp-mark px-2.5 sm:px-3 py-1 sm:py-1.5 rounded-lg text-center shrink-0">
                  <span class="block text-[9px] tracking-[0.08em] text-[#B89758]">&#9733;&#9733;&#9733;&#9733;&#9733;</span>
                  <span class="font-serif-editorial italic text-xs text-[#5E4B40]">5/5</span>
                </div>
              </div>

              <blockquote class="font-serif-editorial italic text-xl sm:text-2xl text-[#2C1E16] leading-snug mb-3.5 sm:mb-4 line-clamp-2 sm:min-h-[3.6rem]">
                “Amari Wedding”
              </blockquote>

              <div class="review-body-clamped space-y-3.5 text-sm sm:text-[15px] text-[#5E4B40] font-light leading-[1.8] sm:leading-[1.85] mb-6 sm:mb-7">
                <p>
                  We had an amazing time at Amari which included our wedding day at the hotel! Besides the hotel being perfect, the wedding day couldn't have been any smoother which was all down to our amazing wedding planner Nutty! She couldn't have done any more for us and we were really happy, I would definitely recommend.
                </p>
              </div>
            </div>

            <div class="pt-4 border-t border-[#E5DDD0] flex flex-wrap items-center justify-between gap-3">
              <div>
                <p class="font-serif-editorial text-lg sm:text-xl text-[#2C1E16]">Daniel K</p>
                <p class="text-[9px] sm:text-[10px] tracking-[0.16em] uppercase text-[#8C7A6E]">TripAdvisor &bull; Amari Wedding</p>
              </div>
              <button
                type="button"
                data-open-review="3"
                class="review-read-more-btn inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-4 sm:py-2 rounded-full bg-[#FBF8F3] hover:bg-[#2C1E16] border border-[#E5DDD0] hover:border-[#2C1E16] text-[9px] sm:text-[10px] tracking-[0.18em] uppercase text-[#B89758] hover:text-[#FFFDF9] font-medium transition-colors cursor-pointer"
              >
                Read More
              </button>
            </div>
          </article>

        </div>

        <!-- ================================================================= -->
        <!-- HANDWRITTEN GUESTBOOK KEEPSAKE BLOCK (#afrah-ricky-keepsake)      -->
        <!-- ================================================================= -->
        <div id="afrah-ricky-keepsake" class="mt-10 sm:mt-14 journal-reveal relative">
          <div class="relative bg-[#FFFDF9] border border-[#E5DDD0] rounded-2xl sm:rounded-3xl p-5 sm:p-9 lg:p-10 shadow-sm">
            <!-- Corner Tape Strips -->
            <span class="keepsake-tape-left hidden sm:block" aria-hidden="true"></span>
            <span class="keepsake-tape-right hidden sm:block" aria-hidden="true"></span>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 sm:gap-8 lg:gap-10 items-center">

              <!-- LEFT PANEL: Scanned Handwritten Note with Red Pushpin & Controls -->
              <div class="lg:col-span-5 flex flex-col">
                <div
                  id="keepsake-scan-frame"
                  role="button"
                  tabindex="0"
                  aria-label="Click to zoom Afrah and Ricky handwritten scan"
                  class="keepsake-lined-paper relative rounded-2xl border border-[#E5DDD0] p-4 sm:p-5 overflow-hidden cursor-pointer group min-h-[300px] sm:min-h-[340px] flex items-center justify-center"
                >
                  <!-- Red Pushpin at Top-Center -->
                  <span
                    class="absolute top-2.5 left-1/2 -translate-x-1/2 z-20 w-4 h-4 rounded-full bg-[#D94A38] border border-[#9E2B1E] shadow-md pointer-events-none"
                    aria-hidden="true"
                  >
                    <span class="block w-1.5 h-1.5 rounded-full bg-white/60 ml-0.5 mt-0.5"></span>
                  </span>

                  <!-- Scanned Handwritten Image from Google Drive -->
                  <img
                    id="keepsake-scan-img"
                    src="https://drive.google.com/thumbnail?id=19oMYCWSKF5-ziRIBsxRqX0YshjHWT-x2&sz=w1200"
                    alt="Handwritten wedding note from Afrah and Ricky to Nutty"
                    class="keepsake-scan-crop max-h-[260px] sm:max-h-[290px] w-auto object-contain rounded-lg shadow-sm transition-transform duration-300 group-hover:scale-[1.02]"
                    onerror="this.style.display='none'; document.getElementById('keepsake-fallback-note').classList.remove('hidden');"
                  />

                  <!-- Automatic Fountain-Pen Fallback if Google Drive blocks direct embed -->
                  <div id="keepsake-fallback-note" class="hidden w-full text-left px-3 py-4 font-margin-note text-[#263B5E] text-xl sm:text-2xl leading-relaxed">
                    <p class="mb-2">Nutty,</p>
                    <p class="mb-2">Thank you so so so much for everything that you helped with to coordinate my wedding while you were still here. Everything was PERFECT! I am so happy I chose AMARI. See you NEXT TIME :)</p>
                    <p class="text-right mt-3">&mdash; Afrah &amp; Ricky</p>
                  </div>

                  <!-- CLICK TO ZOOM Pill (Bottom-Right) -->
                  <span class="pointer-events-none absolute bottom-3 right-3 z-20 inline-flex items-center px-2.5 py-1 rounded-full bg-[#2C1E16]/85 text-[#FFFDF9] text-[9px] tracking-[0.18em] uppercase font-medium">
                    CLICK TO ZOOM
                  </span>
                </div>
              </div>

              <!-- RIGHT PANEL: Handwritten Guestbook Note Header, Quote & Action -->
              <div class="lg:col-span-7 flex flex-col justify-between">
                <div>
                  <!-- Top Metadata Row -->
                  <div class="flex flex-wrap items-center justify-between gap-2 pb-3.5 mb-5 border-b border-[#E5DDD0]">
                    <div class="flex flex-wrap items-center gap-2 text-[10px] tracking-[0.2em] uppercase text-[#2C5E6E] font-medium">
                      <span>HANDWRITTEN GUESTBOOK NOTE</span>
                    </div>

                    <span class="inline-flex items-center px-3 py-1 rounded-full border border-dashed border-[#E5DDD0] text-[9px] tracking-[0.2em] uppercase text-[#8C7A6E]">
                      KEEPSAKE NOTE
                    </span>
                  </div>

                  <!-- Heading -->
                  <h3 class="font-serif-editorial text-2xl sm:text-4xl text-[#2C1E16] leading-snug mb-4">
                    A Note from Afrah &amp; Ricky
                  </h3>

                  <!-- Warm Quote Block -->
                  <div class="bg-[#FBF8F3] border-l-2 border-[#B89758] rounded-r-xl p-4 sm:p-6 mb-6">
                    <p id="keepsake-transcript-quote" class="font-serif-editorial italic text-lg sm:text-2xl text-[#2C1E16] leading-relaxed">
                      “Nutty, Thank you so so so much for everything that you helped with to coordinate my wedding while you were still here. Everything was PERFECT! I am so happy I chose AMARI. See you NEXT TIME :)”
                    </p>
                  </div>
                </div>

                <!-- Bottom Row: Signature + Sub-caption + INSPECT NOTE -> Button -->
                <div class="pt-3 flex flex-wrap items-end justify-between gap-4">
                  <div>
                    <p class="font-margin-note text-2xl sm:text-3xl text-[#2C5E6E] leading-none mb-1.5">
                      &mdash; Afrah &amp; Ricky
                    </p>
                    <p class="text-[10px] tracking-[0.2em] uppercase text-[#8C7A6E]">
                      SEE YOU NEXT TIME &bull; AMARI PHUKET
                    </p>
                  </div>

                  <button
                    id="inspect-keepsake-note-btn"
                    type="button"
                    class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-[#FBF8F3] hover:bg-[#2C1E16] border border-[#E5DDD0] hover:border-[#2C1E16] text-[10px] tracking-[0.18em] uppercase text-[#5E4B40] hover:text-[#FFFDF9] font-medium transition-colors cursor-pointer"
                  >
                    <span>INSPECT NOTE</span>
                    <span aria-hidden="true">&rarr;</span>
                  </button>
                </div>
              </div>

            </div>
          </div>
        </div>

        <!-- Chapter Page-Turn Footer Navigation -->
        <div class="mt-12 sm:mt-16 pt-6 sm:pt-8 border-t border-[#E5DDD0] flex flex-wrap items-center justify-between gap-4 text-[10px] sm:text-xs tracking-[0.16em] sm:tracking-[0.2em] uppercase">
          <a href="#table-of-contents" class="text-[#8C7A6E] hover:text-[#2C1E16] transition-colors">
            &larr; Contents
          </a>
          <button type="button" data-select-chapter="views" data-scroll-target="chapter-2" class="text-[#2C5E6E] hover:text-[#B89758] font-medium uppercase tracking-[0.16em] sm:tracking-[0.2em] transition-colors cursor-pointer">
            II. Wedding Moment &rarr;
          </button>
        </div>
      </div>
    </section>


    <!-- ===================================================================== -->
    <!-- 3B. CHAPTER II — WEDDING MOMENTS (COLLAPSED/HIDDEN BY DEFAULT)       -->
    <!-- ===================================================================== -->
    <section id="chapter-2" role="tabpanel" aria-labelledby="toc-tab-views" data-page-label="II. Wedding Moment" class="chapter-view-panel soft-blend-wash blend-toc-to-chapter2 hidden py-16 sm:py-28 lg:py-32 px-4 sm:px-10 lg:px-16 bg-[#FBF8F3] paper-texture">
      <div class="max-w-5xl mx-auto">

        <div class="text-center max-w-2xl mx-auto mb-14 sm:mb-24 journal-reveal">
          <p class="text-[10px] sm:text-[11px] tracking-[0.26em] sm:tracking-[0.3em] uppercase text-[#B89758] font-medium mb-2.5 sm:mb-3">
            Chapter II &bull; Curated Venues
          </p>
          <h2 class="font-serif-editorial text-3xl sm:text-6xl font-normal text-[#2C1E16] leading-[1.1] mb-3 sm:mb-4">
            Wedding Moments
          </h2>
          <p class="font-serif-editorial italic text-xl sm:text-3xl text-[#5E4B40] font-light">
            Where Every Detail Becomes a Memory
          </p>
        </div>

        <div class="space-y-16 sm:space-y-28 lg:space-y-32">

          <article data-venue-category="rim-talay-terrace" role="button" tabindex="0" class="venue-gallery-trigger group block cursor-pointer journal-reveal">
            <div class="flex items-baseline justify-between gap-2 sm:gap-4 mb-3.5 sm:mb-5">
              <span class="text-[10px] tracking-[0.24em] uppercase text-[#B89758] font-medium shrink-0">01</span>
              <h3 class="font-serif-editorial text-2xl sm:text-4xl font-normal text-[#2C1E16] group-hover:text-[#2C5E6E] transition-colors text-center">
                Rim Talay Terrace
              </h3>
              <span class="text-[9px] sm:text-[10px] tracking-[0.2em] uppercase text-[#8C7A6E] shrink-0">Venue I</span>
            </div>
            <div class="w-full aspect-[16/9] rounded-xl sm:rounded-2xl overflow-hidden bg-[#FFFDF9] border border-[#E5DDD0] group-hover:border-[#B89758] transition-colors duration-300 shadow-sm relative">
              <img
                src="https://i.postimg.cc/NMrtfLcY/RMT-W2.jpg"
                alt="Rim Talay Terrace"
                class="w-full h-full object-cover object-center transition-transform duration-500"
              />
            </div>
            <div class="mt-3 sm:mt-4 flex items-center justify-between">
              <span class="inline-flex items-center gap-2 text-[11px] sm:text-xs tracking-[0.2em] uppercase text-[#2C1E16] group-hover:text-[#B89758] font-medium transition-colors">
                View Gallery &rarr;
              </span>
              <span class="text-[9px] sm:text-[10px] tracking-[0.22em] uppercase text-[#8C7A6E]">18 Photos</span>
            </div>
          </article>

          <article data-venue-category="voyager-lounge" role="button" tabindex="0" class="venue-gallery-trigger group block cursor-pointer journal-reveal">
            <div class="flex items-baseline justify-between gap-2 sm:gap-4 mb-3.5 sm:mb-5">
              <span class="text-[10px] tracking-[0.24em] uppercase text-[#B89758] font-medium shrink-0">02</span>
              <h3 class="font-serif-editorial text-2xl sm:text-4xl font-normal text-[#2C1E16] group-hover:text-[#2C5E6E] transition-colors text-center">
                Voyager Lounge
              </h3>
              <span class="text-[9px] sm:text-[10px] tracking-[0.2em] uppercase text-[#8C7A6E] shrink-0">Venue II</span>
            </div>
            <div class="w-full aspect-[16/9] rounded-xl sm:rounded-2xl overflow-hidden bg-[#FFFDF9] border border-[#E5DDD0] group-hover:border-[#B89758] transition-colors duration-300 shadow-sm relative">
              <img
                src="https://i.postimg.cc/4ytv8VHW/V-1.jpg"
                alt="Voyager Lounge"
                class="w-full h-full object-cover object-center transition-transform duration-500"
              />
            </div>
            <div class="mt-3 sm:mt-4 flex items-center justify-between">
              <span class="inline-flex items-center gap-2 text-[11px] sm:text-xs tracking-[0.2em] uppercase text-[#2C1E16] group-hover:text-[#B89758] font-medium transition-colors">
                View Gallery &rarr;
              </span>
              <span class="text-[9px] sm:text-[10px] tracking-[0.22em] uppercase text-[#8C7A6E]">7 Photos</span>
            </div>
          </article>

          <article data-venue-category="the-jetty" role="button" tabindex="0" class="venue-gallery-trigger group block cursor-pointer journal-reveal">
            <div class="flex items-baseline justify-between gap-2 sm:gap-4 mb-3.5 sm:mb-5">
              <span class="text-[10px] tracking-[0.24em] uppercase text-[#B89758] font-medium shrink-0">03</span>
              <h3 class="font-serif-editorial text-2xl sm:text-4xl font-normal text-[#2C1E16] group-hover:text-[#2C5E6E] transition-colors text-center">
                The Jetty
              </h3>
              <span class="text-[9px] sm:text-[10px] tracking-[0.2em] uppercase text-[#8C7A6E] shrink-0">Venue III</span>
            </div>
            <div class="w-full aspect-[16/9] rounded-xl sm:rounded-2xl overflow-hidden bg-[#FFFDF9] border border-[#E5DDD0] group-hover:border-[#B89758] transition-colors duration-300 shadow-sm relative">
              <img
                src="https://i.postimg.cc/FFVHSGRY/JT-1.jpg"
                alt="The Jetty"
                class="w-full h-full object-cover object-center transition-transform duration-500"
              />
            </div>
            <div class="mt-3 sm:mt-4 flex items-center justify-between">
              <span class="inline-flex items-center gap-2 text-[11px] sm:text-xs tracking-[0.2em] uppercase text-[#2C1E16] group-hover:text-[#B89758] font-medium transition-colors">
                View Gallery &rarr;
              </span>
              <span class="text-[9px] sm:text-[10px] tracking-[0.22em] uppercase text-[#8C7A6E]">15 Photos</span>
            </div>
          </article>

          <article data-venue-category="la-gritta" role="button" tabindex="0" class="venue-gallery-trigger group block cursor-pointer journal-reveal">
            <div class="flex items-baseline justify-between gap-2 sm:gap-4 mb-3.5 sm:mb-5">
              <span class="text-[10px] tracking-[0.24em] uppercase text-[#B89758] font-medium shrink-0">04</span>
              <h3 class="font-serif-editorial text-2xl sm:text-4xl font-normal text-[#2C1E16] group-hover:text-[#2C5E6E] transition-colors text-center">
                La Gritta
              </h3>
              <span class="text-[9px] sm:text-[10px] tracking-[0.2em] uppercase text-[#8C7A6E] shrink-0">Venue IV</span>
            </div>
            <div class="w-full aspect-[16/9] rounded-xl sm:rounded-2xl overflow-hidden bg-[#FFFDF9] border border-[#E5DDD0] group-hover:border-[#B89758] transition-colors duration-300 shadow-sm relative">
              <img
                src="https://i.postimg.cc/CxgmPy8p/LG-W1.jpg"
                alt="La Gritta"
                class="w-full h-full object-cover object-center transition-transform duration-500"
              />
            </div>
            <div class="mt-3 sm:mt-4 flex items-center justify-between">
              <span class="inline-flex items-center gap-2 text-[11px] sm:text-xs tracking-[0.2em] uppercase text-[#2C1E16] group-hover:text-[#B89758] font-medium transition-colors">
                View Gallery &rarr;
              </span>
              <span class="text-[9px] sm:text-[10px] tracking-[0.22em] uppercase text-[#8C7A6E]">10 Photos</span>
            </div>
          </article>

          <article data-venue-category="rim-talay-dinner" role="button" tabindex="0" class="venue-gallery-trigger group block cursor-pointer journal-reveal">
            <div class="flex items-baseline justify-between gap-2 sm:gap-4 mb-3.5 sm:mb-5">
              <span class="text-[10px] tracking-[0.24em] uppercase text-[#B89758] font-medium shrink-0">05</span>
              <h3 class="font-serif-editorial text-2xl sm:text-4xl font-normal text-[#2C1E16] group-hover:text-[#2C5E6E] transition-colors text-center">
                Rim Talay Terrace (Dinner)
              </h3>
              <span class="text-[9px] sm:text-[10px] tracking-[0.2em] uppercase text-[#8C7A6E] shrink-0">Venue V</span>
            </div>
            <div class="w-full aspect-[16/9] rounded-xl sm:rounded-2xl overflow-hidden bg-[#FFFDF9] border border-[#E5DDD0] group-hover:border-[#B89758] transition-colors duration-300 shadow-sm relative">
              <img
                src="https://drive.google.com/thumbnail?id=1tdW8yuL2kR0P8IwilyCKsEAVKY98hn3d&sz=w1600"
                data-drive-id="1tdW8yuL2kR0P8IwilyCKsEAVKY98hn3d"
                alt="Rim Talay Terrace (Dinner)"
                class="w-full h-full object-cover object-center transition-transform duration-500"
                onerror="handleDriveImageFallback(this)"
              />
            </div>
            <div class="mt-3 sm:mt-4 flex items-center justify-between">
              <span class="inline-flex items-center gap-2 text-[11px] sm:text-xs tracking-[0.2em] uppercase text-[#2C1E16] group-hover:text-[#B89758] font-medium transition-colors">
                View Gallery &rarr;
              </span>
              <span class="text-[9px] sm:text-[10px] tracking-[0.22em] uppercase text-[#8C7A6E]">7 Photos</span>
            </div>
          </article>

          <article data-venue-category="rim-talay-restaurant" role="button" tabindex="0" class="venue-gallery-trigger group block cursor-pointer journal-reveal">
            <div class="flex items-baseline justify-between gap-2 sm:gap-4 mb-3.5 sm:mb-5">
              <span class="text-[10px] tracking-[0.24em] uppercase text-[#B89758] font-medium shrink-0">06</span>
              <h3 class="font-serif-editorial text-2xl sm:text-4xl font-normal text-[#2C1E16] group-hover:text-[#2C5E6E] transition-colors text-center">
                Rim Talay Restaurant
              </h3>
              <span class="text-[9px] sm:text-[10px] tracking-[0.2em] uppercase text-[#8C7A6E] shrink-0">Venue VI</span>
            </div>
            <div class="w-full aspect-[16/9] rounded-xl sm:rounded-2xl overflow-hidden bg-[#FFFDF9] border border-[#E5DDD0] group-hover:border-[#B89758] transition-colors duration-300 shadow-sm relative">
              <img
                src="https://lh3.googleusercontent.com/d/1tmdzG58e3BR_w5Mx3Mu2tibs6nanXyht=w1600"
                alt="Rim Talay Restaurant"
                onerror="if(!this.dataset.f1){this.dataset.f1='1';this.src='https://drive.google.com/thumbnail?id=1tmdzG58e3BR_w5Mx3Mu2tibs6nanXyht&sz=w1600';}else if(!this.dataset.f2){this.dataset.f2='1';this.src='https://drive.google.com/uc?export=view&id=1tmdzG58e3BR_w5Mx3Mu2tibs6nanXyht';}"
                class="w-full h-full object-cover object-center transition-transform duration-500"
              />
            </div>
            <div class="mt-3 sm:mt-4 flex items-center justify-between">
              <span class="inline-flex items-center gap-2 text-[11px] sm:text-xs tracking-[0.2em] uppercase text-[#2C1E16] group-hover:text-[#B89758] font-medium transition-colors">
                View Gallery &rarr;
              </span>
              <span class="text-[9px] sm:text-[10px] tracking-[0.22em] uppercase text-[#8C7A6E]">6 Photos</span>
            </div>
          </article>

          <article data-venue-category="the-jetty-dinner" role="button" tabindex="0" class="venue-gallery-trigger group block cursor-pointer journal-reveal">
            <div class="flex items-baseline justify-between gap-2 sm:gap-4 mb-3.5 sm:mb-5">
              <span class="text-[10px] tracking-[0.24em] uppercase text-[#B89758] font-medium shrink-0">07</span>
              <h3 class="font-serif-editorial text-2xl sm:text-4xl font-normal text-[#2C1E16] group-hover:text-[#2C5E6E] transition-colors text-center">
                The Jetty Dinner
              </h3>
              <span class="text-[9px] sm:text-[10px] tracking-[0.2em] uppercase text-[#8C7A6E] shrink-0">Venue VII</span>
            </div>
            <div class="w-full aspect-[16/9] rounded-xl sm:rounded-2xl overflow-hidden bg-[#FFFDF9] border border-[#E5DDD0] group-hover:border-[#B89758] transition-colors duration-300 shadow-sm relative">
              <img
                src="https://drive.google.com/thumbnail?id=1axoHGlYlswvA_vQ1YYM3x_KHtR4sXyfn&sz=w1600"
                data-drive-id="1axoHGlYlswvA_vQ1YYM3x_KHtR4sXyfn"
                data-fallback-step="0"
                onerror="handleDriveImageFallback(this)"
                alt="The Jetty Dinner"
                class="w-full h-full object-cover object-center transition-transform duration-500"
              />
            </div>
            <div class="mt-3 sm:mt-4 flex items-center justify-between">
              <span class="inline-flex items-center gap-2 text-[11px] sm:text-xs tracking-[0.2em] uppercase text-[#2C1E16] group-hover:text-[#B89758] font-medium transition-colors">
                View Gallery &rarr;
              </span>
              <span class="text-[9px] sm:text-[10px] tracking-[0.22em] uppercase text-[#8C7A6E]">7 Photos</span>
            </div>
          </article>

        </div>

        <div class="mt-12 sm:mt-16 pt-6 sm:pt-8 border-t border-[#E5DDD0] flex flex-wrap items-center justify-between gap-4 text-[10px] sm:text-xs tracking-[0.16em] sm:tracking-[0.2em] uppercase">
          <a href="#table-of-contents" class="text-[#8C7A6E] hover:text-[#2C1E16] transition-colors">
            &larr; Contents
          </a>
          <button type="button" data-select-chapter="reviews" data-scroll-target="chapter-1" class="text-[#2C5E6E] hover:text-[#B89758] font-medium uppercase tracking-[0.16em] sm:tracking-[0.2em] transition-colors cursor-pointer">
            &larr; I. Always &amp; Forever
          </button>
        </div>
      </div>
    </section>


    <!-- ===================================================================== -->
    <!-- 5. FINAL CHAPTER — OUR BRANDS                                         -->
    <!-- ===================================================================== -->
    <footer id="final-chapter" data-page-label="Our Brands" class="blend-chapter-to-footer text-[#FBF8F3] pt-12 sm:pt-14 pb-14">
      <div class="max-w-7xl mx-auto px-5 sm:px-10 lg:px-16">
        <div class="flex flex-col md:flex-row items-start md:items-center justify-between gap-5 text-xs text-[#FBF8F3]/65">
          <div>
            <p class="font-serif-editorial text-lg tracking-[0.2em] uppercase text-[#FFFDF9] mb-1">Amari Phuket</p>
            <p class="font-light leading-relaxed">2 Meun-ngern Road, Patong Beach, Kathu, Phuket 83150, Thailand &bull; +66 (0) 7634 0106</p>
          </div>
          <div class="flex flex-wrap gap-4 sm:gap-5 text-[10px] tracking-[0.18em] sm:tracking-[0.2em] uppercase">
            <a href="#opening-cover" class="text-[#D6BA82] hover:text-[#FFFDF9] transition-colors">Cover &uarr;</a>
            <a href="#table-of-contents" class="hover:text-[#D6BA82] transition-colors">Contents</a>
            <button type="button" data-select-chapter="reviews" data-scroll-target="chapter-1" class="uppercase tracking-[0.18em] sm:tracking-[0.2em] hover:text-[#D6BA82] transition-colors cursor-pointer">I. Always &amp; Forever</button>
            <button type="button" data-select-chapter="views" data-scroll-target="chapter-2" class="uppercase tracking-[0.18em] sm:tracking-[0.2em] hover:text-[#D6BA82] transition-colors cursor-pointer">II. Wedding Moment</button>
          </div>
        </div>

        <div class="mt-6 pt-5 border-t border-white/10 flex flex-col sm:flex-row items-center justify-between gap-3 text-[11px] text-[#FBF8F3]/45 tracking-wider text-center sm:text-left">
          <p>&copy; 2026 Amari Phuket &bull; ONYX Hospitality Group. Guest Experience Journal.</p>
          <p>The Art of Every Stay &mdash; A Story Worth Remembering</p>
        </div>
      </div>
    </footer>

  </main>


  <!-- ======================================================================= -->
  <!-- FLOATING BACK-TO-TOP BUTTON                                             -->
  <!-- ======================================================================= -->
  <button
    id="back-to-top-btn"
    type="button"
    aria-label="Back to Top of Journal"
    class="hidden fixed bottom-5 right-5 sm:bottom-6 sm:right-6 z-40 w-11 h-11 sm:w-12 sm:h-12 rounded-full bg-[#2C1E16] text-[#D6BA82] border border-[#B89758]/50 shadow-xl items-center justify-center opacity-0 pointer-events-none translate-y-3 hover:bg-[#B89758] hover:text-[#1E130D] transition-all duration-300"
  >
    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" d="M4.5 15.75l7.5-7.5 7.5 7.5" />
    </svg>
  </button>


  <!-- ======================================================================= -->
  <!-- REVIEW DETAIL POP-UP MODAL                                              -->
  <!-- ======================================================================= -->
  <div
    id="review-modal"
    role="dialog"
    aria-modal="true"
    aria-labelledby="review-modal-title"
    class="journal-modal-backdrop fixed inset-0 z-50 bg-[#1E130D]/75 flex items-center justify-center p-4 sm:p-6"
  >
    <div class="journal-modal-sheet relative w-full max-w-2xl max-h-[90vh] overflow-y-auto bg-[#FFFDF9] text-[#2C1E16] border border-[#B89758]/50 rounded-2xl sm:rounded-3xl p-6 sm:p-12 shadow-2xl paper-texture">

      <div class="flex items-center justify-between gap-2 pb-4 sm:pb-5 mb-5 sm:mb-7 border-b border-[#E5DDD0]">
        <div class="flex flex-wrap items-center gap-2 sm:gap-3 text-[10px] sm:text-[11px] tracking-[0.18em] sm:tracking-[0.22em] uppercase">
          <span id="modal-entry-number" class="text-[#B89758] font-medium">Entry 01 / 04</span>
          <span class="text-[#E5DDD0]">&bull;</span>
          <span id="modal-review-source" class="text-[#2C5E6E]">Google Review</span>
        </div>

        <button
          id="close-review-modal"
          type="button"
          aria-label="Close Guest Review Modal"
          class="w-9 h-9 rounded-full bg-[#F3EDE4] hover:bg-[#2C1E16] text-[#2C1E16] hover:text-[#FFFDF9] flex items-center justify-center text-lg transition-colors shrink-0 cursor-pointer"
        >
          &times;
        </button>
      </div>

      <div>
        <p id="modal-review-date" class="text-xs tracking-[0.2em] uppercase text-[#8C7A6E] mb-2.5 sm:mb-3">
          Amari Phuket
        </p>

        <h3 id="review-modal-title" class="font-serif-editorial italic text-2xl sm:text-4xl text-[#2C1E16] leading-snug mb-5 sm:mb-6">
          “Review Quote”
        </h3>

        <div id="modal-review-body" class="space-y-4 text-sm sm:text-[15px] text-[#5E4B40] font-light leading-[1.85] sm:leading-[1.9]"></div>
      </div>

      <div class="mt-7 sm:mt-9 pt-5 sm:pt-6 border-t border-[#E5DDD0] flex flex-wrap items-center justify-between gap-4">
        <div>
          <p id="modal-guest-name" class="font-serif-editorial text-lg sm:text-xl text-[#2C1E16]">Verified Guest</p>
          <p id="modal-guest-context" class="text-[10px] sm:text-[11px] tracking-[0.16em] uppercase text-[#8C7A6E]">Amari Wedding</p>
        </div>

        <div class="flex items-center gap-2">
          <button
            id="prev-review-btn"
            type="button"
            class="px-3.5 sm:px-4 py-2 rounded-full border border-[#E5DDD0] hover:border-[#2C1E16] text-[10px] sm:text-[11px] tracking-[0.16em] uppercase text-[#2C1E16] transition-colors cursor-pointer"
          >
            &larr; Prev
          </button>
          <button
            id="next-review-btn"
            type="button"
            class="px-3.5 sm:px-4 py-2 rounded-full border border-[#E5DDD0] hover:border-[#2C1E16] text-[10px] sm:text-[11px] tracking-[0.16em] uppercase text-[#2C1E16] transition-colors cursor-pointer"
          >
            Next &rarr;
          </button>
        </div>
      </div>
    </div>
  </div>


  <!-- ======================================================================= -->
  <!-- ZOOMABLE HANDWRITTEN NOTE MODAL                                         -->
  <!-- ======================================================================= -->
  <div
    id="keepsake-zoom-modal"
    role="dialog"
    aria-modal="true"
    aria-labelledby="keepsake-zoom-title"
    class="journal-modal-backdrop fixed inset-0 z-50 bg-[#1E130D]/80 flex items-center justify-center p-4 sm:p-6"
  >
    <div class="journal-modal-sheet relative w-full max-w-3xl max-h-[90vh] overflow-y-auto bg-[#FFFDF9] text-[#2C1E16] border border-[#E5DDD0] rounded-2xl sm:rounded-3xl p-6 sm:p-10 shadow-2xl">
      <div class="flex items-center justify-between gap-3 pb-4 mb-5 border-b border-[#E5DDD0]">
        <div>
          <span class="block text-[10px] tracking-[0.22em] uppercase text-[#2C5E6E] font-medium">
            HANDWRITTEN GUESTBOOK NOTE
          </span>
          <h3 id="keepsake-zoom-title" class="font-serif-editorial text-2xl sm:text-3xl text-[#2C1E16]">
            A Note from Afrah &amp; Ricky
          </h3>
        </div>
        <button
          id="close-keepsake-zoom-btn"
          type="button"
          aria-label="Close Zoomed Keepsake Note"
          class="w-9 h-9 rounded-full bg-[#F3EDE4] hover:bg-[#2C1E16] text-[#2C1E16] hover:text-[#FFFDF9] flex items-center justify-center text-lg transition-colors shrink-0 cursor-pointer"
        >
          &times;
        </button>
      </div>

      <div class="space-y-5">
        <div class="keepsake-lined-paper rounded-2xl border border-[#E5DDD0] p-4 sm:p-6 flex items-center justify-center bg-[#FBF8F3]">
          <img
            id="keepsake-zoom-img"
            src="https://drive.google.com/thumbnail?id=19oMYCWSKF5-ziRIBsxRqX0YshjHWT-x2&sz=w1600"
            alt="Zoomed handwritten note from Afrah and Ricky"
            class="max-h-[48vh] w-auto object-contain rounded-lg shadow"
          />
        </div>

        <div class="bg-[#FBF8F3] border-l-2 border-[#B89758] rounded-r-xl p-4 sm:p-5">
          <p class="font-serif-editorial italic text-lg sm:text-xl text-[#2C1E16] leading-relaxed">
            “Nutty, Thank you so so so much for everything that you helped with to coordinate my wedding while you were still here. Everything was PERFECT! I am so happy I chose AMARI. See you NEXT TIME :)”
          </p>
          <p class="font-margin-note text-2xl text-[#2C5E6E] mt-3">&mdash; Afrah &amp; Ricky <span class="text-sm font-sans-editorial uppercase tracking-widest text-[#8C7A6E]">(SEE YOU NEXT TIME &bull; AMARI PHUKET)</span></p>
        </div>
      </div>
    </div>
  </div>


  <!-- ======================================================================= -->
  <!-- WEDDING MOMENTS CATEGORY GALLERY LIGHTBOX                               -->
  <!-- ======================================================================= -->
  <div
    id="image-lightbox"
    role="dialog"
    aria-modal="true"
    aria-labelledby="lightbox-title"
    class="journal-modal-backdrop fixed inset-0 z-50 bg-[#1E130D]/92 flex flex-col justify-between p-4 sm:p-10 text-[#FFFDF9]"
  >
    <div class="max-w-5xl w-full mx-auto flex items-center justify-between gap-4">
      <div class="min-w-0">
        <span class="block text-[9px] sm:text-[10px] tracking-[0.24em] sm:tracking-[0.28em] uppercase text-[#D6BA82] mb-1">
          Wedding Moments Gallery
        </span>
        <h3 id="lightbox-title" class="font-serif-editorial text-xl sm:text-3xl text-[#FFFDF9] font-normal truncate">
          Venue Gallery
        </h3>
      </div>
      <button
        id="close-lightbox-btn"
        type="button"
        aria-label="Close Gallery Lightbox"
        class="w-9 h-9 sm:w-10 sm:h-10 rounded-full border border-white/25 hover:border-[#D6BA82] hover:text-[#D6BA82] flex items-center justify-center text-xl transition-colors cursor-pointer shrink-0"
      >
        &times;
      </button>
    </div>

    <div class="journal-modal-sheet max-w-5xl w-full mx-auto my-auto flex items-center justify-between gap-2 sm:gap-6">
      <button
        id="lightbox-prev-btn"
        type="button"
        aria-label="Previous Gallery Slide"
        class="w-9 h-9 sm:w-12 sm:h-12 rounded-full border border-white/25 hover:border-[#D6BA82] hover:text-[#D6BA82] flex items-center justify-center text-sm sm:text-base shrink-0 transition-colors cursor-pointer"
      >
        &larr;
      </button>

      <div id="lightbox-stage" class="w-full max-w-3xl aspect-[16/10] flex flex-col items-center justify-center text-center overflow-hidden"></div>

      <button
        id="lightbox-next-btn"
        type="button"
        aria-label="Next Gallery Slide"
        class="w-9 h-9 sm:w-12 sm:h-12 rounded-full border border-white/25 hover:border-[#D6BA82] hover:text-[#D6BA82] flex items-center justify-center text-sm sm:text-base shrink-0 transition-colors cursor-pointer"
      >
        &rarr;
      </button>
    </div>

    <div class="max-w-2xl w-full mx-auto text-center">
      <p id="lightbox-caption" class="font-serif-editorial italic text-lg sm:text-2xl text-[#FBF8F3]/90 mb-1.5 sm:mb-2">
        Gallery Placeholder
      </p>
      <p id="lightbox-slide-counter" class="text-[10px] tracking-[0.26em] uppercase text-[#D6BA82]">
        Slide 1
      </p>
    </div>
  </div>


  <!-- ======================================================================= -->
  <!-- VANILLA JAVASCRIPT: INTERACTIVE JOURNAL ENGINE                          -->
  <!-- ======================================================================= -->
  <script>
    function handleDriveImageFallback(imgEl) {
      if (!imgEl) return;
      const driveId = imgEl.getAttribute('data-drive-id');
      if (!driveId) return;
      const step = parseInt(imgEl.getAttribute('data-fallback-step') || '0', 10);
      if (step === 0) {
        imgEl.setAttribute('data-fallback-step', '1');
        imgEl.src = `https://lh3.googleusercontent.com/d/${driveId}=w1600`;
      } else if (step === 1) {
        imgEl.setAttribute('data-fallback-step', '2');
        imgEl.src = `https://drive.google.com/uc?export=view&id=${driveId}`;
      }
    }

    document.addEventListener('DOMContentLoaded', () => {
      document.documentElement.classList.add('js-ready');

      const journalReviews = [
        {
          number: 'Wedding Note 01 / 04',
          source: 'Google Review • 5/5',
          date: 'Amari Phuket • Verified Wedding Guest',
          guestName: 'Semone Jardim',
          context: 'Google Review • Amari Wedding',
          quote: '“We had our wedding here and cannot praise the team enough.”',
          paragraphs: [
            'To Whom it may Concern,',
            'I am typing this email in order to extend my deepest gratitude to an incredible lady that I had the absolute pleasure of working with.',
            'In January 2022, I sent an email requesting information about possibly having my wedding at Amari Phuket in March 2022. Residing in South Africa and considering getting married in Thailand seemed like a very big challenge. I realized that this could be very complicated planning my wedding from a completely different continent. I considered all the possible complications such as language barrier, difference in time zones and then obviously my expectations of what I dreamt this special day would entail.',
            'I was responded to by Usanee. And wow,,,,, from the moment we started emailing I knew I was in the best hands. Usanee was patient, enthusiastic, detail oriented, her responses were of a timeous nature and her support was endless.',
            'I knew this was all going to be possible with the help of Usanee.',
            'We had all the plans in place, however when we boarded that plane to fly to Phuket, with all our guests I began to wonder whether this day would meet all my expectations and whether everything we had discussed would materialize.',
            'I met with Usanee on Wednesday, 16 March (two days before the wedding) and it felt like I had known her my whole life. She was even more excited for my wedding than I was. She was enthusiastically showing us around the property, suggesting possible venue alternatives should the weather not comply. She was so reassuring and passionate and all my nerves were put to ease. I knew my wedding day would be perfect because Usanee was at the forefront of it all.',
            'Friday arrived.... My wedding day!!!!!!!!!!!! Where do I begin........',
            'Usanee was there every single step of the way. There was so much to be done yet she was so calm and on top of it all. She took the best care of me and all my guests and I don\'t know how to possibly thank her enough.',
            'My wedding was perfect, it was better than I ever could have dreamt. The venue was exquisite, the reception and the decor were just beautiful. The food was amazing and we are still talking about it. Usanee went over and above to make my day the best day of my life.',
            'I want to inform you that Usanee is truly exceptional at what she does. She is a true asset to your hotel and I truly hope she receives all the recognition that she deserves because she exceeded all my expectations.',
            'Usanee, thank you so much for making my wedding day the best day of my life! I will cherish the memories forever.'
          ]
        },
        {
          number: 'Wedding Note 02 / 04',
          source: 'Google Review • 5/5',
          date: 'Amari Phuket • Verified Wedding Guest',
          guestName: 'Brad McDonald',
          context: 'Google Review • Amari Wedding',
          quote: '“Amari Phuket :)”',
          paragraphs: [
            'Just had our wedding here. Went above and beyond. We highly recommend this place!'
          ]
        },
        {
          number: 'Wedding Note 03 / 04',
          source: 'TripAdvisor • 5/5',
          date: 'Amari Phuket • Verified Wedding Guest',
          guestName: 'Thoa B',
          context: 'TripAdvisor • Amari Wedding',
          quote: '“What a memorable time in Thailand thanks to the team at Amari”',
          paragraphs: [
            'From the moment we arrived (2am), we were greeted with nothing short of superior hospitality. The receptionist desk staff already knew we were there to get married and greeted us with beautiful florals, wash clothes and tea.',
            'Our room was upgraded from our regular booking and there were complimentary macaroons, champagne, fresh fruits and snacks upon our arrival. A wonderful and appreciative touch!',
            'The breakfast buffet at Rim Talay was great, La Gritta had amazing views and fancier foods and the bar by the pool didn\'t disappoint either. All the staff was extremely sweet and helpful.',
            'The day before our wedding at Amari we decided to get a two bedroom suite so the wedding party can get ready close by and they upgraded us to a beautiful ocean view with balcony and allowed us to stay there the rest of our stay. Wow such a gift for us! Absolutely gorgeous views and everything was so clean and well kept.',
            'Our wedding went perfectly and despite having worries about the weather everything that my wedding planner and Ms. Dao helped with turned out amazing.',
            'The guys in the carts were always so fast and room service was on top of everything and even gave us a take away breakfast since we had a super early check out time.',
            'The resort was nothing short of 5-star. We had ocean view perks as well since we had the upgraded room. Everyone that came for our wedding was very impressed with the service and the facility itself. Amari is also not far away from the busy touristy area but enough to get a good nights rest without the noise.',
            'I wanted to add that the night of our wedding Amari surprised us with a decorated bed with flower petals and two huge towel swans. Very impressive! And upon checking out they gifted us with more goodies and champagne as well as a gift pouch and travel accessories.',
            'The president of Amari gifted us with traditional Thai florals right after we walked down the aisle of our wedding ceremony as well! We felt so spoiled and so cared for! I will definitely recommend staying here and having your wedding here!!!! What a memorable time in Thailand thanks to the team at Amari. Thank you so much!!!!!!'
          ]
        },
        {
          number: 'Wedding Note 04 / 04',
          source: 'TripAdvisor • 5/5',
          date: 'Amari Wedding • Verified Guest',
          guestName: 'Daniel K',
          context: 'TripAdvisor • Amari Wedding',
          quote: '“Amari Wedding”',
          paragraphs: [
            'We had an amazing time at Amari which included our wedding day at the hotel! Besides the hotel being perfect, the wedding day couldn\'t have been any smoother which was all down to our amazing wedding planner Nutty! She couldn\'t have done any more for us and we were really happy, I would definitely recommend.'
          ]
        }
      ];

      // =========================================================================
      // VENUE GALLERY DATA (CHAPTER II — ALL 70 PHOTOS ACROSS 7 VENUES)
      // =========================================================================
      const venueGalleries = {
        'rim-talay-terrace': {
          title: 'Rim Talay Terrace',
          slides: [
            { driveId: '1Cf5V7Mpawxnb4zWygWrNLq7pIXZzU267', src: 'https://lh3.googleusercontent.com/d/1Cf5V7Mpawxnb4zWygWrNLq7pIXZzU267=w1600', caption: 'Rim Talay Terrace — Photo 01' },
            { driveId: '1F4P1OBHsttpb6vPeXXDeblwSfHfHQjVs', src: 'https://lh3.googleusercontent.com/d/1F4P1OBHsttpb6vPeXXDeblwSfHfHQjVs=w1600', caption: 'Rim Talay Terrace — Photo 02' },
            { driveId: '1NWdzyVPGtKsIqHvVdiah43Uqxq05ZHS2', src: 'https://lh3.googleusercontent.com/d/1NWdzyVPGtKsIqHvVdiah43Uqxq05ZHS2=w1600', caption: 'Rim Talay Terrace — Photo 03' },
            { driveId: '1m23ks5Jy6NBbIH5_7MfoRiJufq9hEbJu', src: 'https://lh3.googleusercontent.com/d/1m23ks5Jy6NBbIH5_7MfoRiJufq9hEbJu=w1600', caption: 'Rim Talay Terrace — Photo 04' },
            { driveId: '1C3Y94VTzNvRBxqY9mFEu32VgZ38i4t75', src: 'https://lh3.googleusercontent.com/d/1C3Y94VTzNvRBxqY9mFEu32VgZ38i4t75=w1600', caption: 'Rim Talay Terrace — Photo 05' },
            { driveId: '13DX5uibJyWx9apeHCSRGFMdXMjs97PYJ', src: 'https://lh3.googleusercontent.com/d/13DX5uibJyWx9apeHCSRGFMdXMjs97PYJ=w1600', caption: 'Rim Talay Terrace — Photo 06' },
            { driveId: '142MXrp1mMGHVkTv5MDeb7wIYDFQ9F6ZH', src: 'https://lh3.googleusercontent.com/d/142MXrp1mMGHVkTv5MDeb7wIYDFQ9F6ZH=w1600', caption: 'Rim Talay Terrace — Photo 07' },
            { driveId: '1oyv5T8ByRJ9PikL9SjTDtRwiT_2q3P4k', src: 'https://lh3.googleusercontent.com/d/1oyv5T8ByRJ9PikL9SjTDtRwiT_2q3P4k=w1600', caption: 'Rim Talay Terrace — Photo 08' },
            { driveId: '1ydeM3RJE_wMVfalRLEUABHdKedAPqsfU', src: 'https://lh3.googleusercontent.com/d/1ydeM3RJE_wMVfalRLEUABHdKedAPqsfU=w1600', caption: 'Rim Talay Terrace — Photo 09' },
            { driveId: '1EWF3oZyIhRZPoNV2XsLpDCKm3HZxLbgp', src: 'https://lh3.googleusercontent.com/d/1EWF3oZyIhRZPoNV2XsLpDCKm3HZxLbgp=w1600', caption: 'Rim Talay Terrace — Photo 10' },
            { driveId: '1oEs0SBR7YhVri5ecchgaNSNx76IOHK5R', src: 'https://lh3.googleusercontent.com/d/1oEs0SBR7YhVri5ecchgaNSNx76IOHK5R=w1600', caption: 'Rim Talay Terrace — Photo 11' },
            { driveId: '1Yx2oAU8vmTgEN5X_It-LExDLZf-9U4sH', src: 'https://lh3.googleusercontent.com/d/1Yx2oAU8vmTgEN5X_It-LExDLZf-9U4sH=w1600', caption: 'Rim Talay Terrace — Photo 12' },
            { driveId: '1faxpIbWUBdfXKtJDteBTShSJUH3a79mq', src: 'https://lh3.googleusercontent.com/d/1faxpIbWUBdfXKtJDteBTShSJUH3a79mq=w1600', caption: 'Rim Talay Terrace — Photo 13' },
            { driveId: '1muXEYDr8uHlet6tS7I0JoGjl-o0lrN-l', src: 'https://lh3.googleusercontent.com/d/1muXEYDr8uHlet6tS7I0JoGjl-o0lrN-l=w1600', caption: 'Rim Talay Terrace — Photo 14' },
            { driveId: '1wOGDYN2CLjDVgxth8rfngi2yQp9AMi-g', src: 'https://lh3.googleusercontent.com/d/1wOGDYN2CLjDVgxth8rfngi2yQp9AMi-g=w1600', caption: 'Rim Talay Terrace — Photo 15' },
            { driveId: '1blhV3QZCLcuTYl4IyRgREC5ibi6O08ah', src: 'https://lh3.googleusercontent.com/d/1blhV3QZCLcuTYl4IyRgREC5ibi6O08ah=w1600', caption: 'Rim Talay Terrace — Photo 16' },
            { driveId: '1kaKC9owj5mTh-4eEEuH-OQneETDk8OB4', src: 'https://lh3.googleusercontent.com/d/1kaKC9owj5mTh-4eEEuH-OQneETDk8OB4=w1600', caption: 'Rim Talay Terrace — Photo 17' },
            { driveId: '1fUtJlbQWFeN96ibJaXLhgEZ0VU6ouHQm', src: 'https://lh3.googleusercontent.com/d/1fUtJlbQWFeN96ibJaXLhgEZ0VU6ouHQm=w1600', caption: 'Rim Talay Terrace — Photo 18' }
          ]
        },
        'voyager-lounge': {
          title: 'Voyager Lounge',
          slides: [
            { driveId: '1Acm7vnpmb83sqh_WpcHGdZrxWEjgr-Xg', src: 'https://lh3.googleusercontent.com/d/1Acm7vnpmb83sqh_WpcHGdZrxWEjgr-Xg=w1600', caption: 'Voyager Lounge — Photo 01' },
            { driveId: '14HytHfZAkRzxyfz06GjmZVPUPFtF2c_Z', src: 'https://lh3.googleusercontent.com/d/14HytHfZAkRzxyfz06GjmZVPUPFtF2c_Z=w1600', caption: 'Voyager Lounge — Photo 02' },
            { driveId: '1b3f3H_Le0hOY5mPXFcBqKl89GfDMZCES', src: 'https://lh3.googleusercontent.com/d/1b3f3H_Le0hOY5mPXFcBqKl89GfDMZCES=w1600', caption: 'Voyager Lounge — Photo 03' },
            { driveId: '1fX_9YfNkxSoM8LJnFSLrE2hnNESNub1j', src: 'https://lh3.googleusercontent.com/d/1fX_9YfNkxSoM8LJnFSLrE2hnNESNub1j=w1600', caption: 'Voyager Lounge — Photo 04' },
            { driveId: '1MSc4spa9StKS4cex6ThusYyUZPCx-Oah', src: 'https://lh3.googleusercontent.com/d/1MSc4spa9StKS4cex6ThusYyUZPCx-Oah=w1600', caption: 'Voyager Lounge — Photo 05' },
            { driveId: '1rRk2UdD5j8DoX1FGwYmmiy9YnT1LQnBj', src: 'https://lh3.googleusercontent.com/d/1rRk2UdD5j8DoX1FGwYmmiy9YnT1LQnBj=w1600', caption: 'Voyager Lounge — Photo 06' },
            { driveId: '1dG7TyO7YclmbGGal6LXNu_pWhwksJO9m', src: 'https://lh3.googleusercontent.com/d/1dG7TyO7YclmbGGal6LXNu_pWhwksJO9m=w1600', caption: 'Voyager Lounge — Photo 07' }
          ]
        },
        'the-jetty': {
          title: 'The Jetty',
          slides: [
            { driveId: '1LRJsBcz8CjvSj2ocLo2I7RiqJVMs5fgF', src: 'https://lh3.googleusercontent.com/d/1LRJsBcz8CjvSj2ocLo2I7RiqJVMs5fgF=w1600', caption: 'The Jetty — Photo 01' },
            { driveId: '13l8bcTxIbwoe_UvUJ2YHRPXVVI6ewBfh', src: 'https://lh3.googleusercontent.com/d/13l8bcTxIbwoe_UvUJ2YHRPXVVI6ewBfh=w1600', caption: 'The Jetty — Photo 02' },
            { driveId: '1ULLPKVojZU40ZhMty7scy_UhyApGwVbW', src: 'https://lh3.googleusercontent.com/d/1ULLPKVojZU40ZhMty7scy_UhyApGwVbW=w1600', caption: 'The Jetty — Photo 03' },
            { driveId: '1XTW-mkcYlKdORmonLGSwWDKdgoN2QWb9', src: 'https://lh3.googleusercontent.com/d/1XTW-mkcYlKdORmonLGSwWDKdgoN2QWb9=w1600', caption: 'The Jetty — Photo 04' },
            { driveId: '1kTDbK1bNvtPuel85Zy1YicIy78X_hQOJ', src: 'https://lh3.googleusercontent.com/d/1kTDbK1bNvtPuel85Zy1YicIy78X_hQOJ=w1600', caption: 'The Jetty — Photo 05' },
            { driveId: '1oUKTd_F6aicVuIs69Tf2SS4EvXqX6V7K', src: 'https://lh3.googleusercontent.com/d/1oUKTd_F6aicVuIs69Tf2SS4EvXqX6V7K=w1600', caption: 'The Jetty — Photo 06' },
            { driveId: '13mBDddAfBmPU-bxIZVnqGgZKLHbnRlQy', src: 'https://lh3.googleusercontent.com/d/13mBDddAfBmPU-bxIZVnqGgZKLHbnRlQy=w1600', caption: 'The Jetty — Photo 07' },
            { driveId: '13Ln-msjHOmriqNSbx2RC40lNL7oWPHIh', src: 'https://lh3.googleusercontent.com/d/13Ln-msjHOmriqNSbx2RC40lNL7oWPHIh=w1600', caption: 'The Jetty — Photo 08' },
            { driveId: '1-Wy5hZLbUIdGhgHxPwiOVjtL8CR4joSC', src: 'https://lh3.googleusercontent.com/d/1-Wy5hZLbUIdGhgHxPwiOVjtL8CR4joSC=w1600', caption: 'The Jetty — Photo 09' },
            { driveId: '1QgBPhebbiOyt7d9hEWxJS3uQ-hePIl5P', src: 'https://lh3.googleusercontent.com/d/1QgBPhebbiOyt7d9hEWxJS3uQ-hePIl5P=w1600', caption: 'The Jetty — Photo 10' },
            { driveId: '1UgCRCYpU47DcW2cWGCPMNEXzwG92G8G5', src: 'https://lh3.googleusercontent.com/d/1UgCRCYpU47DcW2cWGCPMNEXzwG92G8G5=w1600', caption: 'The Jetty — Photo 11' },
            { driveId: '1qTTLEpu2STNc9-rodpW0Jv8vUa1tedDG', src: 'https://lh3.googleusercontent.com/d/1qTTLEpu2STNc9-rodpW0Jv8vUa1tedDG=w1600', caption: 'The Jetty — Photo 12' },
            { driveId: '1o82_Ri758DrrRbUGEuKOFvsfa3PoD3XZ', src: 'https://lh3.googleusercontent.com/d/1o82_Ri758DrrRbUGEuKOFvsfa3PoD3XZ=w1600', caption: 'The Jetty — Photo 13' },
            { driveId: '1W1vu_bsJqLnkNNLU_EKcG0V-gsKfmbDV', src: 'https://lh3.googleusercontent.com/d/1W1vu_bsJqLnkNNLU_EKcG0V-gsKfmbDV=w1600', caption: 'The Jetty — Photo 14' },
            { driveId: '1kG5AGAuAD9lMAp9ubd7hsi5vrZBwSaCy', src: 'https://lh3.googleusercontent.com/d/1kG5AGAuAD9lMAp9ubd7hsi5vrZBwSaCy=w1600', caption: 'The Jetty — Photo 15' }
          ]
        },
        'la-gritta': {
          title: 'La Gritta',
          slides: [
            { driveId: '1XCZ6eDMlglFErXlTPOsdV8qB7iAxgGvv', src: 'https://lh3.googleusercontent.com/d/1XCZ6eDMlglFErXlTPOsdV8qB7iAxgGvv=w1600', caption: 'La Gritta — Photo 01' },
            { driveId: '14mPkQ60QPeFUbO0M7VJj2k08smE9lhIP', src: 'https://lh3.googleusercontent.com/d/14mPkQ60QPeFUbO0M7VJj2k08smE9lhIP=w1600', caption: 'La Gritta — Photo 02' },
            { driveId: '16StP7iJDgSDhd2h8cOQcjBErmDCmFtF0', src: 'https://lh3.googleusercontent.com/d/16StP7iJDgSDhd2h8cOQcjBErmDCmFtF0=w1600', caption: 'La Gritta — Photo 03' },
            { driveId: '1jHQ9iJWvy2WBfwhdrq4VcVyI1bVmVIEa', src: 'https://lh3.googleusercontent.com/d/1jHQ9iJWvy2WBfwhdrq4VcVyI1bVmVIEa=w1600', caption: 'La Gritta — Photo 04' },
            { driveId: '1nfAlbbeODkk1ua4AC0z_riEKwtp0Ki5s', src: 'https://lh3.googleusercontent.com/d/1nfAlbbeODkk1ua4AC0z_riEKwtp0Ki5s=w1600', caption: 'La Gritta — Photo 05' },
            { driveId: '1KcTyPh0FsCHXa2srXZe6zTAlQ2u-_T1k', src: 'https://lh3.googleusercontent.com/d/1KcTyPh0FsCHXa2srXZe6zTAlQ2u-_T1k=w1600', caption: 'La Gritta — Photo 06' },
            { driveId: '1_UVUxrgLS0EHzUqEWRafVqr7BoXDyssK', src: 'https://lh3.googleusercontent.com/d/1_UVUxrgLS0EHzUqEWRafVqr7BoXDyssK=w1600', caption: 'La Gritta — Photo 07' },
            { driveId: '1pRoOj14bTDYW7D2cHUiw-7Cnt9GUIxm7', src: 'https://lh3.googleusercontent.com/d/1pRoOj14bTDYW7D2cHUiw-7Cnt9GUIxm7=w1600', caption: 'La Gritta — Photo 08' },
            { driveId: '1ntV4nXCAWpBN4c48dbiH0IkhQCdKlX3P', src: 'https://lh3.googleusercontent.com/d/1ntV4nXCAWpBN4c48dbiH0IkhQCdKlX3P=w1600', caption: 'La Gritta — Photo 09' },
            { driveId: '10RxMeLYqdqj41PPNBXXZnyc2zUB4roj9', src: 'https://lh3.googleusercontent.com/d/10RxMeLYqdqj41PPNBXXZnyc2zUB4roj9=w1600', caption: 'La Gritta — Photo 10' }
          ]
        },
        'rim-talay-dinner': {
          title: 'Rim Talay Terrace (Dinner)',
          slides: [
            { driveId: '1tdW8yuL2kR0P8IwilyCKsEAVKY98hn3d', src: 'https://lh3.googleusercontent.com/d/1tdW8yuL2kR0P8IwilyCKsEAVKY98hn3d=w1600', caption: 'Rim Talay Terrace (Dinner) — Photo 01' },
            { driveId: '156D3MK12Q4ndavv3b_btmgWWiQYcInKy', src: 'https://lh3.googleusercontent.com/d/156D3MK12Q4ndavv3b_btmgWWiQYcInKy=w1600', caption: 'Rim Talay Terrace (Dinner) — Photo 02' },
            { driveId: '1LhHZiFBDBuXmgIMnwgTTL8tgI5jf3-A2', src: 'https://lh3.googleusercontent.com/d/1LhHZiFBDBuXmgIMnwgTTL8tgI5jf3-A2=w1600', caption: 'Rim Talay Terrace (Dinner) — Photo 03' },
            { driveId: '1VhFrfPg_nn9NLwlMMc7__vSMLKaRGl-8', src: 'https://lh3.googleusercontent.com/d/1VhFrfPg_nn9NLwlMMc7__vSMLKaRGl-8=w1600', caption: 'Rim Talay Terrace (Dinner) — Photo 04' },
            { driveId: '1bD4fpahNAaSD2mF3XYq0cUHL0uL7GrOi', src: 'https://lh3.googleusercontent.com/d/1bD4fpahNAaSD2mF3XYq0cUHL0uL7GrOi=w1600', caption: 'Rim Talay Terrace (Dinner) — Photo 05' },
            { driveId: '1eQi57AfhTqb4hphk4j8ZY874BTqaTO31', src: 'https://lh3.googleusercontent.com/d/1eQi57AfhTqb4hphk4j8ZY874BTqaTO31=w1600', caption: 'Rim Talay Terrace (Dinner) — Photo 06' },
            { driveId: '14UWtjmcMtIlXweBUzCfi3rN7L0j5eTOS', src: 'https://lh3.googleusercontent.com/d/14UWtjmcMtIlXweBUzCfi3rN7L0j5eTOS=w1600', caption: 'Rim Talay Terrace (Dinner) — Photo 07' }
          ]
        },
        'rim-talay-restaurant': {
          title: 'Rim Talay Restaurant',
          slides: [
            { driveId: '1tmdzG58e3BR_w5Mx3Mu2tibs6nanXyht', src: 'https://lh3.googleusercontent.com/d/1tmdzG58e3BR_w5Mx3Mu2tibs6nanXyht=w1600', caption: 'Rim Talay Restaurant — Photo 01' },
            { driveId: '17htuNAG9lAGDYTApGHZ6s9ZFYwiIMKvU', src: 'https://lh3.googleusercontent.com/d/17htuNAG9lAGDYTApGHZ6s9ZFYwiIMKvU=w1600', caption: 'Rim Talay Restaurant — Photo 02' },
            { driveId: '1hz7FRkVtudEHV13GPLH_fzXTg_ZvsBZY', src: 'https://lh3.googleusercontent.com/d/1hz7FRkVtudEHV13GPLH_fzXTg_ZvsBZY=w1600', caption: 'Rim Talay Restaurant — Photo 03' },
            { driveId: '1iEabNO4ASirqWqsooBwwLMhDeYRZVrUG', src: 'https://lh3.googleusercontent.com/d/1iEabNO4ASirqWqsooBwwLMhDeYRZVrUG=w1600', caption: 'Rim Talay Restaurant — Photo 04' },
            { driveId: '1owbM3kQYQerLxdCoK72BV96EOVeZh2J6', src: 'https://lh3.googleusercontent.com/d/1owbM3kQYQerLxdCoK72BV96EOVeZh2J6=w1600', caption: 'Rim Talay Restaurant — Photo 05' },
            { driveId: '1x7KFszFNrwu4ZWX2LmlCS_vb5SPlBbW8', src: 'https://lh3.googleusercontent.com/d/1x7KFszFNrwu4ZWX2LmlCS_vb5SPlBbW8=w1600', caption: 'Rim Talay Restaurant — Photo 06' }
          ]
        },
        'the-jetty-dinner': {
          title: 'The Jetty Dinner',
          slides: [
            { driveId: '1axoHGlYlswvA_vQ1YYM3x_KHtR4sXyfn', src: 'https://lh3.googleusercontent.com/d/1axoHGlYlswvA_vQ1YYM3x_KHtR4sXyfn=w1600', caption: 'The Jetty Dinner — Photo 01' },
            { driveId: '1Lu3jPhP_ouGNtncGyIYIuBYD8m5RTUU5', src: 'https://lh3.googleusercontent.com/d/1Lu3jPhP_ouGNtncGyIYIuBYD8m5RTUU5=w1600', caption: 'The Jetty Dinner — Photo 02' },
            { driveId: '10U9mhzuaiN08qp3vHaCJG2wlYZR3oEp3', src: 'https://lh3.googleusercontent.com/d/10U9mhzuaiN08qp3vHaCJG2wlYZR3oEp3=w1600', caption: 'The Jetty Dinner — Photo 03' },
            { driveId: '1Af7BmRmrK48iJ7nwBdm5netQMjFKfF_K', src: 'https://lh3.googleusercontent.com/d/1Af7BmRmrK48iJ7nwBdm5netQMjFKfF_K=w1600', caption: 'The Jetty Dinner — Photo 04' },
            { driveId: '15onejEbKv7N1KT6bA6_ynL7ZLsrtFoY_', src: 'https://lh3.googleusercontent.com/d/15onejEbKv7N1KT6bA6_ynL7ZLsrtFoY_=w1600', caption: 'The Jetty Dinner — Photo 05' },
            { driveId: '1UQVTWH41i43pDXKHphOiKJ_EzDPlTlH3', src: 'https://lh3.googleusercontent.com/d/1UQVTWH41i43pDXKHphOiKJ_EzDPlTlH3=w1600', caption: 'The Jetty Dinner — Photo 06' },
            { driveId: '1Nd7Ya9C83ZkzzzwbIcFz0GCyDSDMfc8f', src: 'https://lh3.googleusercontent.com/d/1Nd7Ya9C83ZkzzzwbIcFz0GCyDSDMfc8f=w1600', caption: 'The Jetty Dinner — Photo 07' }
          ]
        }
      };

      // =========================================================================
      // 3D BOOK COVER OPEN / CLOSE ENGINE
      // =========================================================================
      const bookStage = document.getElementById('book-3d-stage');
      const bookAssembly = document.getElementById('book-3d-assembly');
      const interactiveCover = document.getElementById('interactive-book-cover');
      const openJournalBtn = document.getElementById('open-journal-btn');
      const closeBookBtn = document.getElementById('close-book-btn');
      const mobileCloseBookBtn = document.getElementById('mobile-close-book-btn');
      const journalInterior = document.getElementById('journal-interior');
      const warpVeil = document.getElementById('warp-veil');
      const lockedStatusPill = document.getElementById('locked-status-pill');
      const activePageBadge = document.getElementById('active-page-badge');
      const mobileDrawerBtn = document.getElementById('mobile-drawer-btn');
      const mobileDrawer = document.getElementById('mobile-drawer');
      const burgerOpen = document.getElementById('burger-open');
      const burgerClose = document.getElementById('burger-close');
      const ribbonNav = document.getElementById('journal-ribbon-nav');
      const backToTopBtn = document.getElementById('back-to-top-btn');
      const coverInstructionText = document.getElementById('cover-instruction-text');

      let isBookOpen = false;
      let isAnimatingBook = false;

      function updateNavAppearance() {
        if (!ribbonNav) return;
        const scrolledPastHero = window.scrollY > window.innerHeight * 0.45 || isBookOpen;
        if (scrolledPastHero) {
          ribbonNav.classList.add('bg-[#FBF8F3]/95', 'text-[#2C1E16]', 'border-[#E5DDD0]', 'backdrop-blur-md', 'shadow-sm');
          ribbonNav.classList.remove('text-[#FFFDF9]', 'border-white/10');
          if (lockedStatusPill) {
            lockedStatusPill.classList.remove('border-white/25', 'text-white/85');
            lockedStatusPill.classList.add('border-[#E5DDD0]', 'text-[#5E4B40]', 'bg-[#FFFDF9]');
          }
        } else {
          ribbonNav.classList.remove('bg-[#FBF8F3]/95', 'text-[#2C1E16]', 'border-[#E5DDD0]', 'backdrop-blur-md', 'shadow-sm');
          ribbonNav.classList.add('text-[#FFFDF9]', 'border-white/10');
          if (lockedStatusPill) {
            lockedStatusPill.classList.add('border-white/25', 'text-white/85');
            lockedStatusPill.classList.remove('border-[#E5DDD0]', 'text-[#5E4B40]', 'bg-[#FFFDF9]');
          }
        }

        if (backToTopBtn) {
          if (isBookOpen && window.scrollY > 400) {
            backToTopBtn.classList.remove('hidden', 'opacity-0', 'pointer-events-none', 'translate-y-3');
            backToTopBtn.classList.add('flex', 'opacity-100', 'translate-y-0');
          } else {
            backToTopBtn.classList.add('opacity-0', 'pointer-events-none', 'translate-y-3');
            backToTopBtn.classList.remove('opacity-100', 'translate-y-0');
          }
        }
      }

      function openJournalBook() {
        if (isBookOpen || isAnimatingBook) return;
        isAnimatingBook = true;
        isBookOpen = true;

        if (bookAssembly) bookAssembly.classList.add('is-book-open');
        if (bookStage) bookStage.classList.add('is-warping');
        if (coverInstructionText) {
          coverInstructionText.innerHTML = 'Opening journal pages&hellip;';
        }

        setTimeout(() => {
          if (warpVeil) warpVeil.classList.add('is-active');
        }, 720);

        setTimeout(() => {
          if (journalInterior) {
            journalInterior.classList.remove('is-locked');
            journalInterior.classList.add('is-unlocking');
          }
          if (lockedStatusPill) lockedStatusPill.classList.add('hidden');
          if (activePageBadge) activePageBadge.classList.remove('hidden');
          if (closeBookBtn) {
            closeBookBtn.classList.remove('hidden');
            closeBookBtn.classList.add('inline-flex');
          }
          if (mobileDrawerBtn) {
            mobileDrawerBtn.classList.remove('hidden');
            mobileDrawerBtn.classList.add('lg:hidden');
          }
          if (coverInstructionText) {
            coverInstructionText.innerHTML = 'Journal unlocked. Explore the <span class="text-[#2C1E16] font-medium">Table of Contents</span> below.';
          }

          updateNavAppearance();

          const tocSection = document.getElementById('table-of-contents');
          if (tocSection) {
            tocSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
          }

          setTimeout(() => {
            if (warpVeil) warpVeil.classList.remove('is-active');
            if (bookStage) bookStage.classList.remove('is-warping');
            isAnimatingBook = false;
          }, 420);
        }, 1050);
      }

      function closeJournalBook() {
        if (!isBookOpen || isAnimatingBook) return;
        isAnimatingBook = true;

        if (mobileDrawer) mobileDrawer.classList.add('hidden');
        if (burgerOpen) burgerOpen.classList.remove('hidden');
        if (burgerClose) burgerClose.classList.add('hidden');

        const coverSection = document.getElementById('book-cover-section');
        if (coverSection) {
          coverSection.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }

        setTimeout(() => {
          if (bookAssembly) bookAssembly.classList.remove('is-book-open');
          if (journalInterior) {
            journalInterior.classList.add('is-locked');
            journalInterior.classList.remove('is-unlocking');
          }
          if (lockedStatusPill) lockedStatusPill.classList.remove('hidden');
          if (activePageBadge) activePageBadge.classList.add('hidden');
          if (closeBookBtn) {
            closeBookBtn.classList.add('hidden');
            closeBookBtn.classList.remove('inline-flex');
          }
          if (mobileDrawerBtn) {
            mobileDrawerBtn.classList.add('hidden');
          }
          if (coverInstructionText) {
            coverInstructionText.innerHTML = 'The pages inside are sealed. Click <span class="text-[#2C1E16] font-medium">Open the Journal</span> to unlock and enter the chapters.';
          }

          isBookOpen = false;
          isAnimatingBook = false;
          updateNavAppearance();
        }, 550);
      }

      if (openJournalBtn) {
        openJournalBtn.addEventListener('click', (e) => {
          e.stopPropagation();
          openJournalBook();
        });
      }

      if (interactiveCover) {
        interactiveCover.addEventListener('click', () => {
          openJournalBook();
        });
        interactiveCover.addEventListener('keydown', (e) => {
          if (e.key === 'Enter' || e.key === ' ') {
            e.preventDefault();
            openJournalBook();
          }
        });
      }

      if (closeBookBtn) closeBookBtn.addEventListener('click', closeJournalBook);
      if (mobileCloseBookBtn) mobileCloseBookBtn.addEventListener('click', closeJournalBook);

      if (mobileDrawerBtn && mobileDrawer) {
        mobileDrawerBtn.addEventListener('click', () => {
          const isHidden = mobileDrawer.classList.toggle('hidden');
          if (burgerOpen) burgerOpen.classList.toggle('hidden', !isHidden);
          if (burgerClose) burgerClose.classList.toggle('hidden', isHidden);
        });
      }

      document.querySelectorAll('.mobile-chapter-link').forEach((link) => {
        link.addEventListener('click', () => {
          if (mobileDrawer) mobileDrawer.classList.add('hidden');
          if (burgerOpen) burgerOpen.classList.remove('hidden');
          if (burgerClose) burgerClose.classList.add('hidden');
        });
      });

      if (backToTopBtn) {
        backToTopBtn.addEventListener('click', () => {
          window.scrollTo({ top: 0, behavior: 'smooth' });
        });
      }

      window.addEventListener('scroll', updateNavAppearance, { passive: true });
      updateNavAppearance();

      // =========================================================================
      // CHAPTER SWITCHING (ALWAYS & FOREVER vs WEDDING MOMENT)
      // =========================================================================
      const chapter1Panel = document.getElementById('chapter-1');
      const chapter2Panel = document.getElementById('chapter-2');
      const tocTabReviews = document.getElementById('toc-tab-reviews');
      const tocTabViews = document.getElementById('toc-tab-views');
      const tocBadgeReviews = document.getElementById('toc-badge-reviews');
      const tocBadgeViews = document.getElementById('toc-badge-views');
      const tocActiveLabel = document.getElementById('toc-active-label');

      function switchJournalChapter(chapterKey, scrollTargetId) {
        if (!isBookOpen) {
          openJournalBook();
        }

        const showReviews = chapterKey === 'reviews';
        if (chapter1Panel) chapter1Panel.classList.toggle('hidden', !showReviews);
        if (chapter2Panel) chapter2Panel.classList.toggle('hidden', showReviews);

        if (tocTabReviews) {
          tocTabReviews.classList.toggle('is-selected-chapter', showReviews);
          tocTabReviews.setAttribute('aria-selected', String(showReviews));
        }
        if (tocTabViews) {
          tocTabViews.classList.toggle('is-selected-chapter', !showReviews);
          tocTabViews.setAttribute('aria-selected', String(!showReviews));
        }

        if (tocBadgeReviews) {
          tocBadgeReviews.className = showReviews
            ? 'absolute top-3.5 right-3.5 sm:top-5 sm:right-5 inline-flex items-center justify-center px-2.5 sm:px-3.5 py-1 rounded-full bg-[#2C1E16] text-[#FBF8F3] text-[8px] sm:text-[9px] tracking-[0.16em] sm:tracking-[0.2em] uppercase font-medium'
            : 'absolute top-3.5 right-3.5 sm:top-5 sm:right-5 inline-flex flex-col items-center justify-center px-2.5 sm:px-3.5 py-1 rounded-full bg-[#F3EDE4] text-[#8C7A6E] text-[8px] sm:text-[9px] tracking-[0.16em] sm:tracking-[0.2em] uppercase leading-tight';
          tocBadgeReviews.innerHTML = showReviews ? 'VIEWING' : '<span>OPEN</span><span class="text-[10px] leading-none mt-0.5">+</span>';
        }

        if (tocBadgeViews) {
          tocBadgeViews.className = !showReviews
            ? 'absolute top-3.5 right-3.5 sm:top-5 sm:right-5 inline-flex items-center justify-center px-2.5 sm:px-3.5 py-1 rounded-full bg-[#2C1E16] text-[#FBF8F3] text-[8px] sm:text-[9px] tracking-[0.16em] sm:tracking-[0.2em] uppercase font-medium'
            : 'absolute top-3.5 right-3.5 sm:top-5 sm:right-5 inline-flex flex-col items-center justify-center px-2.5 sm:px-3.5 py-1 rounded-full bg-[#F3EDE4] text-[#8C7A6E] text-[8px] sm:text-[9px] tracking-[0.16em] sm:tracking-[0.2em] uppercase leading-tight';
          tocBadgeViews.innerHTML = !showReviews ? 'VIEWING' : '<span>OPEN</span><span class="text-[10px] leading-none mt-0.5">+</span>';
        }

        if (tocActiveLabel) {
          tocActiveLabel.textContent = showReviews ? 'Always and Forever' : 'Wedding Moment';
        }
        if (activePageBadge) {
          activePageBadge.textContent = showReviews ? 'I. Always & Forever' : 'II. Wedding Moment';
        }

        if (scrollTargetId) {
          const targetEl = document.getElementById(scrollTargetId);
          if (targetEl) {
            setTimeout(() => {
              targetEl.scrollIntoView({ behavior: 'smooth', block: 'start' });
            }, 60);
          }
        }
      }

      document.querySelectorAll('[data-select-chapter]').forEach((btn) => {
        btn.addEventListener('click', () => {
          const chapter = btn.getAttribute('data-select-chapter');
          const target = btn.getAttribute('data-scroll-target');
          switchJournalChapter(chapter, target);
        });
      });

      // =========================================================================
      // CUSTOMER REVIEW MODAL INTERACTION (SINGLE MODAL SYSTEM)
      // =========================================================================
      const reviewModal = document.getElementById('review-modal');
      const closeReviewModalBtn = document.getElementById('close-review-modal');
      const modalEntryNumber = document.getElementById('modal-entry-number');
      const modalReviewSource = document.getElementById('modal-review-source');
      const modalReviewDate = document.getElementById('modal-review-date');
      const modalReviewTitle = document.getElementById('review-modal-title');
      const modalReviewBody = document.getElementById('modal-review-body');
      const modalGuestName = document.getElementById('modal-guest-name');
      const modalGuestContext = document.getElementById('modal-guest-context');
      const prevReviewBtn = document.getElementById('prev-review-btn');
      const nextReviewBtn = document.getElementById('next-review-btn');
      let currentReviewIndex = 0;

      function openReviewModal(index) {
        const idx = (index + journalReviews.length) % journalReviews.length;
        currentReviewIndex = idx;
        const item = journalReviews[idx];
        if (!item || !reviewModal) return;

        if (modalEntryNumber) modalEntryNumber.textContent = item.number;
        if (modalReviewSource) modalReviewSource.textContent = item.source;
        if (modalReviewDate) modalReviewDate.textContent = item.date;
        if (modalReviewTitle) modalReviewTitle.textContent = item.quote;
        if (modalGuestName) modalGuestName.textContent = item.guestName;
        if (modalGuestContext) modalGuestContext.textContent = item.context;

        if (modalReviewBody) {
          modalReviewBody.innerHTML = '';
          item.paragraphs.forEach((pText) => {
            const p = document.createElement('p');
            p.textContent = pText;
            modalReviewBody.appendChild(p);
          });
        }

        reviewModal.classList.add('is-open');
        document.body.style.overflow = 'hidden';
      }

      function closeReviewModal() {
        if (!reviewModal) return;
        reviewModal.classList.remove('is-open');
        document.body.style.overflow = '';
      }

      document.querySelectorAll('[data-open-review]').forEach((btn) => {
        btn.addEventListener('click', () => {
          const idx = parseInt(btn.getAttribute('data-open-review') || '0', 10);
          openReviewModal(idx);
        });
      });

      if (closeReviewModalBtn) closeReviewModalBtn.addEventListener('click', closeReviewModal);
      if (prevReviewBtn) prevReviewBtn.addEventListener('click', () => openReviewModal(currentReviewIndex - 1));
      if (nextReviewBtn) nextReviewBtn.addEventListener('click', () => openReviewModal(currentReviewIndex + 1));
      if (reviewModal) {
        reviewModal.addEventListener('click', (e) => {
          if (e.target === reviewModal) closeReviewModal();
        });
      }

      // =========================================================================
      // HANDWRITTEN KEEPSAKE ZOOM MODAL
      // =========================================================================
      const keepsakeZoomModal = document.getElementById('keepsake-zoom-modal');
      const keepsakeScanFrame = document.getElementById('keepsake-scan-frame');
      const inspectKeepsakeNoteBtn = document.getElementById('inspect-keepsake-note-btn');
      const closeKeepsakeZoomBtn = document.getElementById('close-keepsake-zoom-btn');

      function openKeepsakeModal() {
        if (!keepsakeZoomModal) return;
        keepsakeZoomModal.classList.add('is-open');
        document.body.style.overflow = 'hidden';
      }

      function closeKeepsakeModal() {
        if (!keepsakeZoomModal) return;
        keepsakeZoomModal.classList.remove('is-open');
        document.body.style.overflow = '';
      }

      if (keepsakeScanFrame) keepsakeScanFrame.addEventListener('click', openKeepsakeModal);
      if (inspectKeepsakeNoteBtn) inspectKeepsakeNoteBtn.addEventListener('click', openKeepsakeModal);
      if (closeKeepsakeZoomBtn) closeKeepsakeZoomBtn.addEventListener('click', closeKeepsakeModal);
      if (keepsakeZoomModal) {
        keepsakeZoomModal.addEventListener('click', (e) => {
          if (e.target === keepsakeZoomModal) closeKeepsakeModal();
        });
      }

      // =========================================================================
      // VENUE GALLERY LIGHTBOX (FRAMELESS IMAGE STAGE)
      // =========================================================================
      const imageLightbox = document.getElementById('image-lightbox');
      const lightboxTitle = document.getElementById('lightbox-title');
      const lightboxStage = document.getElementById('lightbox-stage');
      const lightboxCaption = document.getElementById('lightbox-caption');
      const lightboxCounter = document.getElementById('lightbox-slide-counter');
      const closeLightboxBtn = document.getElementById('close-lightbox-btn');
      const lightboxPrevBtn = document.getElementById('lightbox-prev-btn');
      const lightboxNextBtn = document.getElementById('lightbox-next-btn');

      let activeGallerySlides = [];
      let activeSlideIndex = 0;

      function renderLightboxSlide() {
        if (!activeGallerySlides.length || !lightboxStage) return;
        const slide = activeGallerySlides[activeSlideIndex];
        lightboxStage.innerHTML = '';

        const img = document.createElement('img');
        img.src = slide.src;
        img.alt = slide.caption || 'Wedding Venue Photo';
        img.className = 'w-full h-full object-contain';
        if (slide.driveId) {
          img.setAttribute('data-drive-id', slide.driveId);
          img.setAttribute('data-fallback-step', '0');
          img.onerror = function () { handleDriveImageFallback(this); };
        }
        lightboxStage.appendChild(img);

        if (lightboxCaption) lightboxCaption.textContent = slide.caption || '';
        if (lightboxCounter) lightboxCounter.textContent = `Slide ${activeSlideIndex + 1} / ${activeGallerySlides.length}`;
      }

      function openVenueGallery(categoryKey) {
        const gallery = venueGalleries[categoryKey];
        if (!gallery || !imageLightbox) return;
        activeGallerySlides = gallery.slides;
        activeSlideIndex = 0;
        if (lightboxTitle) lightboxTitle.textContent = gallery.title;
        renderLightboxSlide();
        imageLightbox.classList.add('is-open');
        document.body.style.overflow = 'hidden';
      }

      function closeVenueGallery() {
        if (!imageLightbox) return;
        imageLightbox.classList.remove('is-open');
        document.body.style.overflow = '';
      }

      document.querySelectorAll('.venue-gallery-trigger').forEach((card) => {
        card.addEventListener('click', () => {
          const cat = card.getAttribute('data-venue-category');
          openVenueGallery(cat);
        });
      });

      if (closeLightboxBtn) closeLightboxBtn.addEventListener('click', closeVenueGallery);
      if (lightboxPrevBtn) {
        lightboxPrevBtn.addEventListener('click', () => {
          if (!activeGallerySlides.length) return;
          activeSlideIndex = (activeSlideIndex - 1 + activeGallerySlides.length) % activeGallerySlides.length;
          renderLightboxSlide();
        });
      }
      if (lightboxNextBtn) {
        lightboxNextBtn.addEventListener('click', () => {
          if (!activeGallerySlides.length) return;
          activeSlideIndex = (activeSlideIndex + 1) % activeGallerySlides.length;
          renderLightboxSlide();
        });
      }

      // =========================================================================
      // INTERACTIVE CHIBI BRIDE & GROOM + BOUQUET TOSS + DRAG & TAP MOTION
      // =========================================================================
      const tossBouquetBtn = document.getElementById('toss-bouquet-btn');
      const brideFigurine = document.getElementById('bride-figurine');
      const groomFigurine = document.getElementById('groom-figurine');
      const coupleHeartIndicator = document.getElementById('couple-heart-indicator');
      const bouquetFxLayer = document.getElementById('bouquet-fx-layer');
      const coverSectionEl = document.getElementById('book-cover-section');

      function showCoupleHeart(targetEl) {
        if (!coupleHeartIndicator || !targetEl) return;
        const parent = targetEl.offsetParent || coverSectionEl;
        if (!parent) return;
        const rect = targetEl.getBoundingClientRect();
        const parentRect = parent.getBoundingClientRect();
        coupleHeartIndicator.style.left = `${rect.left - parentRect.left + rect.width / 2}px`;
        coupleHeartIndicator.style.top = `${Math.max(12, rect.top - parentRect.top - 26)}px`;
        coupleHeartIndicator.style.display = 'inline-flex';
        coupleHeartIndicator.classList.remove('figurine-heart-burst');
        void coupleHeartIndicator.offsetWidth;
        coupleHeartIndicator.classList.add('figurine-heart-burst');
      }

      function triggerFigurineTapReaction(figEl) {
        if (!figEl) return;
        figEl.classList.remove('is-tapped');
        void figEl.offsetWidth;
        figEl.classList.add('is-tapped');
        showCoupleHeart(figEl);
        setTimeout(() => {
          figEl.classList.remove('is-tapped');
        }, 700);
      }

      function setupDraggableFigurine(figEl) {
        if (!figEl || !coverSectionEl) return;

        let isDragging = false;
        let pointerId = null;
        let startX = 0;
        let startY = 0;
        let originLeft = 0;
        let originTop = 0;
        let movedDistance = 0;

        figEl.addEventListener('pointerdown', (e) => {
          if (e.button !== undefined && e.button !== 0 && e.pointerType === 'mouse') return;
          e.stopPropagation();

          const sectionRect = coverSectionEl.getBoundingClientRect();
          const figRect = figEl.getBoundingClientRect();

          // Convert bottom/right anchoring to top/left coordinates so dragging works smoothly anywhere
          figEl.style.right = 'auto';
          figEl.style.bottom = 'auto';
          figEl.style.left = `${figRect.left - sectionRect.left}px`;
          figEl.style.top = `${figRect.top - sectionRect.top}px`;

          isDragging = true;
          pointerId = e.pointerId;
          startX = e.clientX;
          startY = e.clientY;
          originLeft = figRect.left - sectionRect.left;
          originTop = figRect.top - sectionRect.top;
          movedDistance = 0;

          figEl.classList.add('is-dragging');
          if (figEl.setPointerCapture) {
            try { figEl.setPointerCapture(pointerId); } catch (_) {}
          }
        });

        figEl.addEventListener('pointermove', (e) => {
          if (!isDragging || e.pointerId !== pointerId) return;
          const dx = e.clientX - startX;
          const dy = e.clientY - startY;
          movedDistance = Math.hypot(dx, dy);

          const sectionRect = coverSectionEl.getBoundingClientRect();
          const figRect = figEl.getBoundingClientRect();
          const maxLeft = Math.max(8, sectionRect.width - figRect.width - 8);
          const maxTop = Math.max(8, sectionRect.height - figRect.height - 8);

          const nextLeft = Math.min(maxLeft, Math.max(8, originLeft + dx));
          const nextTop = Math.min(maxTop, Math.max(8, originTop + dy));

          figEl.style.left = `${nextLeft}px`;
          figEl.style.top = `${nextTop}px`;
        });

        function finishDrag(e) {
          if (!isDragging) return;
          if (e && pointerId !== null && e.pointerId !== pointerId) return;
          isDragging = false;
          figEl.classList.remove('is-dragging');
          if (figEl.releasePointerCapture && pointerId !== null) {
            try { figEl.releasePointerCapture(pointerId); } catch (_) {}
          }
          pointerId = null;

          if (movedDistance < 7) {
            triggerFigurineTapReaction(figEl);
          }
        }

        figEl.addEventListener('pointerup', finishDrag);
        figEl.addEventListener('pointercancel', finishDrag);

        figEl.addEventListener('keydown', (e) => {
          if (e.key === 'Enter' || e.key === ' ') {
            e.preventDefault();
            triggerFigurineTapReaction(figEl);
          }
        });
      }

      setupDraggableFigurine(brideFigurine);
      setupDraggableFigurine(groomFigurine);

      if (tossBouquetBtn && brideFigurine) {
        tossBouquetBtn.addEventListener('click', (e) => {
          e.stopPropagation();
          brideFigurine.classList.remove('is-tossing');
          void brideFigurine.offsetWidth;
          brideFigurine.classList.add('is-tossing');
          showCoupleHeart(brideFigurine);

          if (bouquetFxLayer && coverSectionEl) {
            const parentRect = coverSectionEl.getBoundingClientRect();
            const brideRect = brideFigurine.getBoundingClientRect();
            const startX = brideRect.left - parentRect.left + brideRect.width * 0.45;
            const startY = brideRect.top - parentRect.top + brideRect.height * 0.48;

            const flying = document.createElement('div');
            flying.textContent = '💐';
            flying.className = 'tossed-bouquet-flying absolute text-2xl pointer-events-none';
            flying.style.left = `${startX}px`;
            flying.style.top = `${startY}px`;
            bouquetFxLayer.appendChild(flying);
            setTimeout(() => flying.remove(), 1450);

            const petalSymbols = ['🌸', '✨', '🤍'];
            for (let i = 0; i < 6; i++) {
              const petal = document.createElement('span');
              petal.textContent = petalSymbols[i % petalSymbols.length];
              petal.className = 'tossed-petal-particle absolute text-sm pointer-events-none';
              petal.style.left = `${startX}px`;
              petal.style.top = `${startY}px`;
              petal.style.setProperty('--px', `${-20 - i * 14}px`);
              petal.style.setProperty('--py', `${-35 - (i % 3) * 18}px`);
              bouquetFxLayer.appendChild(petal);
              setTimeout(() => petal.remove(), 1450);
            }
          }
        });
      }

      document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape') {
          closeReviewModal();
          closeKeepsakeModal();
          closeVenueGallery();
        } else if (imageLightbox && imageLightbox.classList.contains('is-open')) {
          if (e.key === 'ArrowLeft' && lightboxPrevBtn) lightboxPrevBtn.click();
          if (e.key === 'ArrowRight' && lightboxNextBtn) lightboxNextBtn.click();
        }
      });
    });
  </script>
</body>
</html>
