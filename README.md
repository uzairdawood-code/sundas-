<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#0b101d">
  <meta name="description" content="Four little notes for Sundas, sealed with care.">
  <title>For Sundas — Open When...</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet">

  <style>
    :root {
      color-scheme: dark;
      --navy: #0b101d;
      --gold: #d9bd82;
      --gold-soft: #b99a64;
      --paper: #f7f2e7;
      --paper-shadow: rgba(0, 0, 0, .3);
      --serif: "Cormorant Garamond", Georgia, serif;
      --sans: "Plus Jakarta Sans", Arial, sans-serif;
      --paper-grain: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 160 160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.8' numOctaves='3' stitchTiles='stitch'/%3E%3CfeColorMatrix type='saturate' values='0'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.55'/%3E%3C/svg%3E");
    }

    *,
    *::before,
    *::after {
      box-sizing: border-box;
    }

    html {
      min-width: 320px;
      background: var(--navy);
    }

    body {
      position: relative;
      isolation: isolate;
      min-height: 100vh;
      min-height: 100svh;
      margin: 0;
      overflow-x: hidden;
      background:
        radial-gradient(ellipse at 50% -15%, rgba(54, 66, 98, .34), transparent 48%),
        radial-gradient(ellipse at 8% 88%, rgba(91, 53, 46, .12), transparent 34%),
        var(--navy);
      color: #eee9df;
      font-family: var(--sans);
      -webkit-font-smoothing: antialiased;
      text-rendering: optimizeLegibility;
    }

    body.modal-open {
      overflow: hidden;
    }

    button {
      font: inherit;
    }

    #ambient-dust {
      position: fixed;
      z-index: 0;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      opacity: .76;
    }

    .page-shell {
      position: relative;
      z-index: 1;
      width: min(980px, calc(100% - 40px));
      margin: 0 auto;
      padding: 78px 0 42px;
    }

    .site-header {
      margin-bottom: 42px;
      text-align: center;
    }

    .eyebrow {
      margin: 0 0 12px;
      color: #bba77f;
      font-size: 9px;
      font-weight: 500;
      letter-spacing: .28em;
      text-transform: uppercase;
    }

    h1 {
      margin: 0;
      color: #ead5a4;
      font-family: var(--serif);
      font-size: clamp(48px, 7vw, 72px);
      font-weight: 400;
      letter-spacing: .015em;
      line-height: .96;
    }

    h1 span {
      color: #f0dfb8;
      font-style: italic;
      font-weight: 500;
    }

    .heading-flourish {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 11px;
      margin: 17px auto 13px;
      color: #c9aa70;
    }

    .heading-flourish span {
      width: 35px;
      height: 1px;
      background: linear-gradient(90deg, transparent, rgba(204, 172, 112, .75));
    }

    .heading-flourish span:last-child {
      transform: scaleX(-1);
    }

    .heading-flourish i {
      font-size: 11px;
      font-style: normal;
      line-height: 1;
    }

    .subtitle {
      margin: 0;
      color: #aeb3c0;
      font-size: 12px;
      font-weight: 400;
      letter-spacing: .035em;
      line-height: 1.7;
    }

    .envelope-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 26px;
    }

    .envelope {
      position: relative;
      display: block;
      width: 100%;
      height: 272px;
      padding: 0;
      overflow: visible;
      isolation: isolate;
      border: 1px solid rgba(222, 196, 146, .58);
      border-radius: 5px;
      outline: none;
      background:
        linear-gradient(145deg, #fcf9f1 0%, #f7f2e7 58%, #eee5d5 100%);
      box-shadow:
        0 17px 38px var(--paper-shadow),
        0 2px 5px rgba(0, 0, 0, .13),
        inset 0 0 0 1px rgba(255, 255, 255, .55);
      color: #3d332c;
      cursor: pointer;
      perspective: 1100px;
      transform: translateY(0);
      transform-style: preserve-3d;
      transition:
        transform .42s cubic-bezier(.2, .75, .2, 1),
        box-shadow .42s ease,
        border-color .42s ease;
      -webkit-tap-highlight-color: transparent;
    }

    .envelope:hover:not(.is-opening) {
      z-index: 3;
      border-color: rgba(226, 194, 132, .88);
      box-shadow:
        0 23px 45px rgba(0, 0, 0, .34),
        0 0 28px rgba(219, 173, 93, .15),
        inset 0 0 0 1px rgba(255, 255, 255, .7);
      transform: translateY(-6px);
    }

    .envelope:focus-visible {
      outline: 2px solid #e4c889;
      outline-offset: 5px;
    }

    .envelope.is-opening {
      z-index: 4;
      cursor: default;
      transform: translateY(-2px);
    }

    .envelope__frame,
    .envelope__pocket,
    .envelope__grain,
    .envelope__flap,
    .envelope__label,
    .envelope__rule,
    .envelope__hint,
    .envelope__seal {
      position: absolute;
      pointer-events: none;
    }

    .envelope__frame {
      z-index: 1;
      inset: 11px;
      border: 1px solid rgba(155, 124, 77, .19);
    }

    .envelope__pocket {
      z-index: 2;
      inset: 0;
      clip-path: polygon(0 40%, 50% 78%, 100% 40%, 100% 100%, 0 100%);
      background:
        linear-gradient(145deg, rgba(225, 212, 189, .56), rgba(255, 251, 243, .72) 48%, rgba(224, 210, 187, .58));
    }

    .envelope__grain {
      z-index: 3;
      inset: 0;
      background-image: var(--paper-grain);
      background-size: 160px 160px;
      mix-blend-mode: multiply;
      opacity: .12;
    }

    .envelope__flap {
      z-index: 4;
      inset: 0 0 auto;
      height: 66%;
      clip-path: polygon(0 0, 100% 0, 50% 100%);
      transform: rotateX(0deg);
      transform-origin: 50% 0%;
      transform-style: preserve-3d;
      transition: transform .78s cubic-bezier(.2, .7, .18, 1);
      will-change: transform;
    }

    .envelope__flap::before,
    .envelope__flap::after {
      position: absolute;
      inset: 0;
      content: "";
      backface-visibility: hidden;
    }

    .envelope__flap::before {
      background:
        linear-gradient(150deg, #fffaf0 0%, #f4ecdc 50%, #eaddc7 100%);
      box-shadow: inset 0 -1px 0 rgba(141, 109, 65, .2);
      transform: translateZ(1px);
    }

    .envelope__flap::after {
      background: linear-gradient(145deg, #e9dfce, #f6efe2 55%, #dfd0b9);
      transform: rotateX(180deg) translateZ(1px);
    }

    .envelope.is-opening .envelope__flap {
      transform: rotateX(-178deg);
    }

    .envelope__label {
      z-index: 6;
      top: 66.5%;
      left: 6%;
      width: 88%;
      color: #3e342e;
      font-family: var(--serif);
      font-size: clamp(20px, 2.2vw, 25px);
      font-weight: 500;
      line-height: 1.08;
      text-align: center;
      text-wrap: balance;
    }

    .envelope[data-note-index="3"] .envelope__label {
      font-size: clamp(19px, 2.05vw, 23px);
    }

    .envelope__rule {
      z-index: 6;
      top: 88.5%;
      left: 50%;
      width: 35px;
      height: 1px;
      background: linear-gradient(90deg, transparent, #b69a69, transparent);
      transform: translateX(-50%);
    }

    .envelope__hint {
      z-index: 6;
      right: 8px;
      bottom: 4.2%;
      left: 8px;
      color: #8c7a61;
      font-size: 8px;
      font-weight: 500;
      letter-spacing: .2em;
      line-height: 1;
      text-align: center;
    }

    .envelope__seal {
      z-index: 7;
      top: 46.5%;
      left: 50%;
      display: grid;
      width: 58px;
      height: 58px;
      place-items: center;
      filter: drop-shadow(0 4px 4px rgba(60, 17, 20, .28));
      transform: translate(-50%, -50%);
    }

    .wax-seal svg {
      display: block;
      width: 100%;
      height: 100%;
      overflow: visible;
    }

    .wax-seal::before {
      position: absolute;
      z-index: 1;
      top: 17%;
      left: 49%;
      width: 1px;
      height: 67%;
      background: linear-gradient(180deg, transparent, rgba(242, 207, 143, .95) 25%, rgba(75, 12, 20, .8) 56%, transparent);
      content: "";
      opacity: 0;
      transform: rotate(24deg);
    }

    .wax-seal::after {
      position: absolute;
      z-index: 2;
      top: 18%;
      right: 4%;
      width: 31%;
      height: 34%;
      background: linear-gradient(145deg, #c54c46, #751522 75%);
      clip-path: polygon(16% 0, 100% 10%, 78% 100%, 0 67%);
      content: "";
      opacity: 0;
      transform: translate(0, 0) rotate(0);
    }

    .envelope.is-opening .envelope__seal {
      animation: seal-break .48s cubic-bezier(.2, .65, .25, 1) forwards;
    }

    .envelope.is-opening .wax-seal::before {
      animation: crack-show .2s ease forwards;
    }

    .envelope.is-opening .wax-seal::after {
      animation: seal-shard .48s .03s ease-out forwards;
    }

    @keyframes seal-break {
      0% {
        opacity: 1;
        transform: translate(-50%, -50%) rotate(0) scale(1);
      }
      22% {
        opacity: 1;
        transform: translate(-50%, -50%) rotate(-4deg) scale(1.04);
      }
      100% {
        opacity: 0;
        filter: blur(1.4px);
        transform: translate(calc(-50% + 10px), calc(-50% + 7px)) rotate(19deg) scale(.5);
      }
    }

    @keyframes crack-show {
      to { opacity: .88; }
    }

    @keyframes seal-shard {
      0%, 20% {
        opacity: 0;
        transform: translate(0, 0) rotate(0) scale(.4);
      }
      38% { opacity: .95; }
      100% {
        opacity: 0;
        transform: translate(11px, -10px) rotate(24deg) scale(.68);
      }
    }

    .closing-note {
      margin: 28px 0 0;
      color: rgba(178, 181, 192, .7);
      font-family: var(--serif);
      font-size: 17px;
      font-style: italic;
      text-align: center;
    }

    .sound-toggle {
      position: fixed;
      z-index: 60;
      top: 19px;
      right: 22px;
      display: grid;
      width: 43px;
      height: 43px;
      padding: 0;
      place-items: center;
      border: 1px solid rgba(207, 178, 123, .35);
      border-radius: 50%;
      background: rgba(20, 27, 42, .72);
      box-shadow: 0 5px 18px rgba(0, 0, 0, .18);
      color: #dec58e;
      cursor: pointer;
      backdrop-filter: blur(10px);
      transition:
        border-color .2s ease,
        background .2s ease,
        transform .2s ease;
      -webkit-tap-highlight-color: transparent;
    }

    .sound-toggle:hover {
      border-color: rgba(231, 204, 148, .8);
      background: rgba(31, 39, 57, .92);
      transform: translateY(-1px);
    }

    .sound-toggle:focus-visible,
    .fold-back:focus-visible {
      outline: 2px solid #e4c889;
      outline-offset: 4px;
    }

    .sound-toggle svg {
      width: 19px;
      height: 19px;
      overflow: visible;
      fill: none;
      stroke: currentColor;
      stroke-linecap: round;
      stroke-linejoin: round;
      stroke-width: 1.6;
    }

    .sound-wave,
    .sound-slash {
      transition: opacity .18s ease;
    }

    .sound-toggle[data-state="muted"] .sound-wave {
      opacity: 0;
    }

    .sound-toggle[data-state="muted"] .sound-slash {
      opacity: 1;
    }

    .sound-toggle[data-state="on"] .sound-wave {
      opacity: 1;
    }

    .sound-toggle[data-state="on"] .sound-slash {
      opacity: 0;
    }

    .sr-only {
      position: absolute;
      width: 1px;
      height: 1px;
      padding: 0;
      overflow: hidden;
      clip: rect(0, 0, 0, 0);
      white-space: nowrap;
      border: 0;
    }

    .letter-modal {
      position: fixed;
      z-index: 50;
      inset: 0;
      display: grid;
      padding: 20px;
      place-items: center;
      opacity: 0;
      pointer-events: none;
      visibility: hidden;
      transition:
        opacity .34s ease,
        visibility .34s ease;
    }

    .letter-modal.is-visible {
      opacity: 1;
      pointer-events: auto;
      visibility: visible;
    }

    .modal-scrim {
      position: absolute;
      inset: 0;
      background: rgba(5, 8, 15, .79);
      backdrop-filter: blur(9px);
    }

    .letter-card {
      position: relative;
      z-index: 1;
      width: min(720px, 100%);
      max-height: min(88vh, 760px);
      max-height: min(88svh, 760px);
      padding: clamp(28px, 6vw, 62px);
      overflow: auto;
      border: 1px solid rgba(190, 158, 100, .58);
      border-radius: 5px;
      background: linear-gradient(145deg, #fcf8ee 0%, #f7f2e7 54%, #eee3d1 100%);
      box-shadow:
        0 30px 90px rgba(0, 0, 0, .48),
        inset 0 0 0 1px rgba(255, 255, 255, .55);
      color: #39332d;
      opacity: 0;
      overscroll-behavior: contain;
      text-align: center;
      transform: translateY(22px) scale(.97);
      transition:
        transform .48s cubic-bezier(.2, .7, .2, 1),
        opacity .38s ease;
    }

    .letter-card::before {
      position: absolute;
      z-index: 0;
      inset: 0;
      background-image: var(--paper-grain);
      background-size: 160px 160px;
      content: "";
      mix-blend-mode: multiply;
      opacity: .12;
      pointer-events: none;
    }

    .letter-card > * {
      position: relative;
      z-index: 1;
    }

    .letter-modal.is-visible .letter-card {
      opacity: 1;
      transform: translateY(0) scale(1);
    }

    .letter-kicker {
      margin: 0 0 16px;
      color: #9a7e4e;
      font-size: 9px;
      font-weight: 600;
      letter-spacing: .24em;
      text-transform: uppercase;
    }

    .letter-title {
      margin: 0 auto;
      color: #332c27;
      font-family: var(--serif);
      font-size: clamp(33px, 5vw, 48px);
      font-weight: 500;
      line-height: 1.03;
      text-wrap: balance;
    }

    .letter-body {
      max-width: 555px;
      margin: 24px auto 0;
      color: #4b443e;
      font-size: 15px;
      font-weight: 400;
      line-height: 1.9;
    }

    .letter-divider {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      margin: 26px auto 16px;
      color: #a98b59;
    }

    .letter-divider span {
      width: 45px;
      height: 1px;
      background: linear-gradient(90deg, transparent, rgba(169, 139, 89, .82));
    }

    .letter-divider span:last-child {
      transform: scaleX(-1);
    }

    .letter-divider i {
      font-size: 12px;
      font-style: normal;
      line-height: 1;
    }

    .couplet {
      max-width: 575px;
      margin: 0 auto;
      color: #684c48;
      font-family: var(--serif);
      font-size: clamp(21px, 3vw, 25px);
      font-style: italic;
      font-weight: 500;
      line-height: 1.38;
      text-wrap: pretty;
    }

    .fold-back {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 9px;
      min-height: 42px;
      margin-top: 30px;
      padding: 0 22px;
      border: 1px solid rgba(148, 116, 65, .5);
      border-radius: 2px;
      background: rgba(255, 255, 255, .28);
      color: #685439;
      cursor: pointer;
      font-size: 10px;
      font-weight: 600;
      letter-spacing: .16em;
      text-transform: uppercase;
      transition:
        background .2s ease,
        border-color .2s ease,
        transform .2s ease;
    }

    .fold-back:hover {
      border-color: #a98b59;
      background: rgba(255, 255, 255, .62);
      transform: translateY(-1px);
    }

    .fold-back span {
      font-size: 15px;
      line-height: 1;
    }

    @media (max-width: 680px) {
      .page-shell {
        width: min(460px, calc(100% - 36px));
        padding-top: 91px;
        padding-bottom: 34px;
      }

      .site-header {
        margin-bottom: 32px;
      }

      .envelope-grid {
        grid-template-columns: minmax(0, 1fr);
        gap: 18px;
      }

      .envelope {
        height: clamp(236px, 64vw, 270px);
      }

      .envelope__label {
        font-size: 21px;
      }

      .envelope[data-note-index="3"] .envelope__label {
        font-size: 19px;
      }

      .closing-note {
        margin-top: 24px;
      }

      .sound-toggle {
        top: 15px;
        right: 16px;
      }
    }

    @media (max-width: 380px) {
      .page-shell {
        width: calc(100% - 30px);
      }

      .letter-modal {
        padding: 12px;
      }

      .letter-card {
        padding: 27px 22px;
      }

      .letter-body {
        font-size: 14px;
        line-height: 1.78;
      }

      .fold-back {
        margin-top: 23px;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      *,
      *::before,
      *::after {
        scroll-behavior: auto !important;
      }

      .envelope,
      .envelope__flap,
      .letter-modal,
      .letter-card,
      .sound-toggle,
      .fold-back {
        transition-duration: .16s !important;
      }

      .envelope.is-opening .envelope__seal,
      .envelope.is-opening .wax-seal::before,
      .envelope.is-opening .wax-seal::after {
        animation-duration: .16s !important;
        animation-delay: 0s !important;
      }
    }
  </style>
</head>

<body>
  <canvas id="ambient-dust" aria-hidden="true"></canvas>

  <button
    class="sound-toggle"
    id="soundToggle"
    type="button"
    data-state="muted"
    aria-label="Turn sound on"
    aria-pressed="false"
    title="Turn on gentle paper sounds"
  >
    <svg viewBox="0 0 24 24" aria-hidden="true">
      <path d="M4 9v6h4l5 4V5L8 9H4Z"></path>
      <path class="sound-wave" d="M16 9a4 4 0 0 1 0 6"></path>
      <path class="sound-wave" d="M18.5 6.5a8 8 0 0 1 0 11"></path>
      <path class="sound-slash" d="m17 9 4 6m0-6-4 6"></path>
    </svg>
    <span class="sr-only">Toggle gentle paper sounds</span>
  </button>

  <main class="page-shell">
    <header class="site-header">
      <p class="eyebrow">Four notes, sealed with care</p>
      <h1>For <span>Sundas</span></h1>
      <div class="heading-flourish" aria-hidden="true">
        <span></span><i>✦</i><span></span>
      </div>
      <p class="subtitle">Choose an envelope whenever the moment calls for it.</p>
    </header>

    <section class="envelope-grid" aria-label="Open when you need it">
      <button
        class="envelope"
        type="button"
        data-note-index="0"
        aria-label="Open after a long, exhausting shift"
        aria-haspopup="dialog"
        aria-controls="letterModal"
        aria-expanded="false"
      >
        <span class="envelope__frame" aria-hidden="true"></span>
        <span class="envelope__pocket" aria-hidden="true"></span>
        <span class="envelope__grain" aria-hidden="true"></span>
        <span class="envelope__flap" aria-hidden="true"></span>
        <span class="envelope__label">Open after a long, exhausting shift</span>
        <span class="envelope__rule" aria-hidden="true"></span>
        <span class="envelope__hint" aria-hidden="true">UNFOLD WHEN READY</span>
        <span class="envelope__seal wax-seal" aria-hidden="true">
          <svg viewBox="0 0 72 72">
            <defs>
              <radialGradient id="wax-1" cx="34%" cy="24%" r="78%">
                <stop offset="0" stop-color="#c65d50"/>
                <stop offset=".38" stop-color="#9d2931"/>
                <stop offset=".76" stop-color="#711421"/>
                <stop offset="1" stop-color="#3d0912"/>
              </radialGradient>
              <linearGradient id="gold-1" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0" stop-color="#f2d99f"/>
                <stop offset=".52" stop-color="#bd9656"/>
                <stop offset="1" stop-color="#f5dba0"/>
              </linearGradient>
            </defs>
            <path d="M36 4c4.5-.2 7.2 3.4 11 4.2 4.5.1 7.4 3.2 8.4 7.5 4.1 2.6 5.1 6.5 3.5 10.7 2.8 4.1 2.5 8.4-.8 11.8 1.1 4.8-.8 8.5-5 10.5-1 4.9-4.6 7.4-9.3 7-3.7 3.5-8 3.6-11.9.8-4.5 1.9-8.6.5-10.9-3.7-4.9-.6-7.7-3.8-7.8-8.6-3.8-3.3-4.3-7.5-1.5-11.4-2.1-4.5-.8-8.6 3.1-11.3.4-4.8 3.6-7.7 8.4-7.8C26.1 5 30.6 3.3 36 4Z" fill="url(#wax-1)" stroke="#d9816b" stroke-opacity=".52" stroke-width="1"/>
            <circle cx="36" cy="36" r="22.5" fill="none" stroke="url(#gold-1)" stroke-opacity=".75" stroke-width="1"/>
            <circle cx="36" cy="36" r="19.5" fill="none" stroke="#e5bd77" stroke-opacity=".38" stroke-width=".7"/>
            <text x="36" y="45" text-anchor="middle" font-family="Georgia,serif" font-size="27" fill="url(#gold-1)">S</text>
            <circle cx="36" cy="15.5" r="1" fill="#f2d99f" opacity=".8"/>
            <circle cx="36" cy="56.5" r="1" fill="#f2d99f" opacity=".8"/>
          </svg>
        </span>
      </button>

      <button
        class="envelope"
        type="button"
        data-note-index="1"
        aria-label="Open when you're stressed or overwhelmed"
        aria-haspopup="dialog"
        aria-controls="letterModal"
        aria-expanded="false"
      >
        <span class="envelope__frame" aria-hidden="true"></span>
        <span class="envelope__pocket" aria-hidden="true"></span>
        <span class="envelope__grain" aria-hidden="true"></span>
        <span class="envelope__flap" aria-hidden="true"></span>
        <span class="envelope__label">Open when you're stressed or overwhelmed</span>
        <span class="envelope__rule" aria-hidden="true"></span>
        <span class="envelope__hint" aria-hidden="true">UNFOLD WHEN READY</span>
        <span class="envelope__seal wax-seal" aria-hidden="true">
          <svg viewBox="0 0 72 72">
            <defs>
              <radialGradient id="wax-2" cx="34%" cy="24%" r="78%">
                <stop offset="0" stop-color="#c65d50"/>
                <stop offset=".38" stop-color="#9d2931"/>
                <stop offset=".76" stop-color="#711421"/>
                <stop offset="1" stop-color="#3d0912"/>
              </radialGradient>
              <linearGradient id="gold-2" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0" stop-color="#f2d99f"/>
                <stop offset=".52" stop-color="#bd9656"/>
                <stop offset="1" stop-color="#f5dba0"/>
              </linearGradient>
            </defs>
            <path d="M36 4c4.5-.2 7.2 3.4 11 4.2 4.5.1 7.4 3.2 8.4 7.5 4.1 2.6 5.1 6.5 3.5 10.7 2.8 4.1 2.5 8.4-.8 11.8 1.1 4.8-.8 8.5-5 10.5-1 4.9-4.6 7.4-9.3 7-3.7 3.5-8 3.6-11.9.8-4.5 1.9-8.6.5-10.9-3.7-4.9-.6-7.7-3.8-7.8-8.6-3.8-3.3-4.3-7.5-1.5-11.4-2.1-4.5-.8-8.6 3.1-11.3.4-4.8 3.6-7.7 8.4-7.8C26.1 5 30.6 3.3 36 4Z" fill="url(#wax-2)" stroke="#d9816b" stroke-opacity=".52" stroke-width="1"/>
            <circle cx="36" cy="36" r="22.5" fill="none" stroke="url(#gold-2)" stroke-opacity=".75" stroke-width="1"/>
            <circle cx="36" cy="36" r="19.5" fill="none" stroke="#e5bd77" stroke-opacity=".38" stroke-width=".7"/>
            <text x="36" y="45" text-anchor="middle" font-family="Georgia,serif" font-size="27" fill="url(#gold-2)">S</text>
            <circle cx="36" cy="15.5" r="1" fill="#f2d99f" opacity=".8"/>
            <circle cx="36" cy="56.5" r="1" fill="#f2d99f" opacity=".8"/>
          </svg>
        </span>
      </button>

      <button
        class="envelope"
        type="button"
        data-note-index="2"
        aria-label="Open when you miss me"
        aria-haspopup="dialog"
        aria-controls="letterModal"
        aria-expanded="false"
      >
        <span class="envelope__frame" aria-hidden="true"></span>
        <span class="envelope__pocket" aria-hidden="true"></span>
        <span class="envelope__grain" aria-hidden="true"></span>
        <span class="envelope__flap" aria-hidden="true"></span>
        <span class="envelope__label">Open when you miss me</span>
        <span class="envelope__rule" aria-hidden="true"></span>
        <span class="envelope__hint" aria-hidden="true">UNFOLD WHEN READY</span>
        <span class="envelope__seal wax-seal" aria-hidden="true">
          <svg viewBox="0 0 72 72">
            <defs>
              <radialGradient id="wax-3" cx="34%" cy="24%" r="78%">
                <stop offset="0" stop-color="#c65d50"/>
                <stop offset=".38" stop-color="#9d2931"/>
                <stop offset=".76" stop-color="#711421"/>
                <stop offset="1" stop-color="#3d0912"/>
              </radialGradient>
              <linearGradient id="gold-3" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0" stop-color="#f2d99f"/>
                <stop offset=".52" stop-color="#bd9656"/>
                <stop offset="1" stop-color="#f5dba0"/>
              </linearGradient>
            </defs>
            <path d="M36 4c4.5-.2 7.2 3.4 11 4.2 4.5.1 7.4 3.2 8.4 7.5 4.1 2.6 5.1 6.5 3.5 10.7 2.8 4.1 2.5 8.4-.8 11.8 1.1 4.8-.8 8.5-5 10.5-1 4.9-4.6 7.4-9.3 7-3.7 3.5-8 3.6-11.9.8-4.5 1.9-8.6.5-10.9-3.7-4.9-.6-7.7-3.8-7.8-8.6-3.8-3.3-4.3-7.5-1.5-11.4-2.1-4.5-.8-8.6 3.1-11.3.4-4.8 3.6-7.7 8.4-7.8C26.1 5 30.6 3.3 36 4Z" fill="url(#wax-3)" stroke="#d9816b" stroke-opacity=".52" stroke-width="1"/>
            <circle cx="36" cy="36" r="22.5" fill="none" stroke="url(#gold-3)" stroke-opacity=".75" stroke-width="1"/>
            <circle cx="36" cy="36" r="19.5" fill="none" stroke="#e5bd77" stroke-opacity=".38" stroke-width=".7"/>
            <text x="36" y="45" text-anchor="middle" font-family="Georgia,serif" font-size="27" fill="url(#gold-3)">S</text>
            <circle cx="36" cy="15.5" r="1" fill="#f2d99f" opacity=".8"/>
            <circle cx="36" cy="56.5" r="1" fill="#f2d99f" opacity=".8"/>
          </svg>
        </span>
      </button>

      <button
        class="envelope"
        type="button"
        data-note-index="3"
        aria-label="Open when you need a reminder of your worth"
        aria-haspopup="dialog"
        aria-controls="letterModal"
        aria-expanded="false"
      >
        <span class="envelope__frame" aria-hidden="true"></span>
        <span class="envelope__pocket" aria-hidden="true"></span>
        <span class="envelope__grain" aria-hidden="true"></span>
        <span class="envelope__flap" aria-hidden="true"></span>
        <span class="envelope__label">Open when you need a reminder of your worth</span>
        <span class="envelope__rule" aria-hidden="true"></span>
        <span class="envelope__hint" aria-hidden="true">UNFOLD WHEN READY</span>
        <span class="envelope__seal wax-seal" aria-hidden="true">
          <svg viewBox="0 0 72 72">
            <defs>
              <radialGradient id="wax-4" cx="34%" cy="24%" r="78%">
                <stop offset="0" stop-color="#c65d50"/>
                <stop offset=".38" stop-color="#9d2931"/>
                <stop offset=".76" stop-color="#711421"/>
                <stop offset="1" stop-color="#3d0912"/>
              </radialGradient>
              <linearGradient id="gold-4" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0" stop-color="#f2d99f"/>
                <stop offset=".52" stop-color="#bd9656"/>
                <stop offset="1" stop-color="#f5dba0"/>
              </linearGradient>
            </defs>
            <path d="M36 4c4.5-.2 7.2 3.4 11 4.2 4.5.1 7.4 3.2 8.4 7.5 4.1 2.6 5.1 6.5 3.5 10.7 2.8 4.1 2.5 8.4-.8 11.8 1.1 4.8-.8 8.5-5 10.5-1 4.9-4.6 7.4-9.3 7-3.7 3.5-8 3.6-11.9.8-4.5 1.9-8.6.5-10.9-3.7-4.9-.6-7.7-3.8-7.8-8.6-3.8-3.3-4.3-7.5-1.5-11.4-2.1-4.5-.8-8.6 3.1-11.3.4-4.8 3.6-7.7 8.4-7.8C26.1 5 30.6 3.3 36 4Z" fill="url(#wax-4)" stroke="#d9816b" stroke-opacity=".52" stroke-width="1"/>
            <circle cx="36" cy="36" r="22.5" fill="none" stroke="url(#gold-4)" stroke-opacity=".75" stroke-width="1"/>
            <circle cx="36" cy="36" r="19.5" fill="none" stroke="#e5bd77" stroke-opacity=".38" stroke-width=".7"/>
            <text x="36" y="45" text-anchor="middle" font-family="Georgia,serif" font-size="27" fill="url(#gold-4)">S</text>
            <circle cx="36" cy="15.5" r="1" fill="#f2d99f" opacity=".8"/>
            <circle cx="36" cy="56.5" r="1" fill="#f2d99f" opacity=".8"/>
          </svg>
        </span>
      </button>
    </section>

    <p class="closing-note">A little care, folded into four.</p>
  </main>

  <div
    class="letter-modal"
    id="letterModal"
    aria-hidden="true"
  >
    <div class="modal-scrim" id="modalScrim"></div>
    <article
      class="letter-card"
      role="dialog"
      aria-modal="true"
      aria-labelledby="letterTitle"
      aria-describedby="letterBody romanUrdu"
      tabindex="-1"
    >
      <p class="letter-kicker">A little note for Sundas</p>
      <h2 class="letter-title" id="letterTitle"></h2>
      <p class="letter-body" id="letterBody"></p>
      <div class="letter-divider" aria-hidden="true">
        <span></span><i>✧</i><span></span>
      </div>
      <p class="couplet" id="romanUrdu"></p>
      <button class="fold-back" id="foldBack" type="button">
        <span aria-hidden="true">↶</span> Fold Back
      </button>
    </article>
  </div>

  <script>
    (() => {
      "use strict";

      const notes = [
        {
          label: "Open after a long, exhausting shift",
          letter: "Take a deep breath and let the day go. You spend so much of your energy caring for others and carrying heavy responsibilities with quiet strength. Tonight, you don't have to hold everything together. Rest your eyes, drink some water, and remember how deeply appreciated you are—even on the days you feel completely drained.",
          couplet: "Thakan se choor ho jab shaam ki dehleez par aao, Toh yaad rakhna koi hai jo har pal tumhari khair maangta hai."
        },
        {
          label: "Open when you're stressed or overwhelmed",
          letter: "Pause for ten seconds. You have already made it through every hard day you once thought you couldn't handle. Take things one small step at a time—you don't have to solve everything tonight. I believe in your resilience more than words can say.",
          couplet: "Ulajh jaaye kabhi raasta toh dil chhota nahi karte, Jo hosla rakhte hain unke liye manzilein khud simat aati hain."
        },
        {
          label: "Open when you miss me",
          letter: "No matter how busy the days get or how much distance sits between two schedules, you are never far from my thoughts. Consider this small corner of the internet proof that wherever you are, someone is quietly cheering for you and counting down until our next conversation.",
          couplet: "Faasle sirf waqt aur shehron ke hote hain, Warna khayalon mein toh har lamha tumhare saath guzarta hai."
        },
        {
          label: "Open when you need a reminder of your worth",
          letter: "Your kindness, your grace, and the quiet dedication you bring into everything you do make a bigger difference than you realize. Never doubt your value or dim your light for anyone. You are rare, genuinely admired, and endlessly worth celebrating.",
          couplet: "Tumhari saadgi mein bhi ek alag si baat hai, Har bheed mein sab se juda tumhara andaaz hai."
        }
      ];

      const motionQuery = window.matchMedia
        ? window.matchMedia("(prefers-reduced-motion: reduce)")
        : { matches: false };

      const envelopeButtons = [...document.querySelectorAll(".envelope")];
      const modal = document.getElementById("letterModal");
      const modalScrim = document.getElementById("modalScrim");
      const title = document.getElementById("letterTitle");
      const letterBody = document.getElementById("letterBody");
      const couplet = document.getElementById("romanUrdu");
      const foldBack = document.getElementById("foldBack");
      const soundToggle = document.getElementById("soundToggle");

      let activeEnvelope = null;
      let busy = false;
      let soundMuted = true;
      let audioContext = null;
      let noiseBuffer = null;

      function updateSoundButton() {
        const state = soundMuted ? "muted" : "on";
        soundToggle.dataset.state = state;
        soundToggle.setAttribute("aria-pressed", String(!soundMuted));
        soundToggle.setAttribute(
          "aria-label",
          soundMuted ? "Turn sound on" : "Mute sound"
        );
        soundToggle.title = soundMuted
          ? "Turn on gentle paper sounds"
          : "Mute gentle paper sounds";
      }

      function getAudioContext() {
        if (audioContext) return audioContext;

        const AudioContextClass = window.AudioContext || window.webkitAudioContext;
        if (!AudioContextClass) return null;

        audioContext = new AudioContextClass();
        const duration = 0.46;
        const length = Math.ceil(audioContext.sampleRate * duration);
        noiseBuffer = audioContext.createBuffer(
          1,
          length,
          audioContext.sampleRate
        );

        const channel = noiseBuffer.getChannelData(0);
        for (let i = 0; i < length; i++) {
          channel[i] = (Math.random() * 2 - 1) * 0.55;
        }

        return audioContext;
      }

      function playRustle() {
        if (soundMuted) return;

        try {
          const context = getAudioContext();
          if (!context || !noiseBuffer) return;

          if (context.state === "suspended") {
            context.resume().catch(() => {});
          }

          const source = context.createBufferSource();
          const filter = context.createBiquadFilter();
          const lowPass = context.createBiquadFilter();
          const volume = context.createGain();
          const now = context.currentTime;

          source.buffer = noiseBuffer;
          source.playbackRate.value = 0.82 + Math.random() * 0.24;

          filter.type = "bandpass";
          filter.Q.value = 0.55;
          filter.frequency.setValueAtTime(850, now);
          filter.frequency.exponentialRampToValueAtTime(2200, now + 0.14);
          filter.frequency.exponentialRampToValueAtTime(620, now + 0.42);

          lowPass.type = "lowpass";
          lowPass.frequency.setValueAtTime(4200, now);

          volume.gain.setValueAtTime(0.0001, now);
          volume.gain.exponentialRampToValueAtTime(0.035, now + 0.035);
          volume.gain.exponentialRampToValueAtTime(0.0001, now + 0.44);

          source.connect(filter);
          filter.connect(lowPass);
          lowPass.connect(volume);
          volume.connect(context.destination);

          source.start(now);
          source.stop(now + 0.46);
        } catch (_) {
          // Audio is an optional enhancement; the envelopes still work without it.
        }
      }

      soundToggle.addEventListener("click", () => {
        soundMuted = !soundMuted;
        updateSoundButton();

        if (!soundMuted) {
          try {
            const context = getAudioContext();
            if (context && context.state === "suspended") {
              context.resume().catch(() => {});
            }
          } catch (_) {
            // Keep the toggle usable even if audio isn't available.
          }
        }
      });

      function openLetter(button, note) {
        if (busy || modal.classList.contains("is-visible")) return;

        busy = true;
        activeEnvelope = button;
        button.classList.add("is-opening");
        button.setAttribute("aria-expanded", "true");

        title.textContent = note.label;
        letterBody.textContent = note.letter;
        couplet.textContent = note.couplet;

        document.body.classList.add("modal-open");
        playRustle();

        const delay = motionQuery.matches ? 100 : 500;
        window.setTimeout(() => {
          modal.setAttribute("aria-hidden", "false");
          modal.classList.add("is-visible");
          busy = false;
          foldBack.focus({ preventScroll: true });
        }, delay);
      }

      function closeLetter() {
        if (busy || !modal.classList.contains("is-visible")) return;

        busy = true;
        modal.classList.remove("is-visible");
        modal.setAttribute("aria-hidden", "true");
        document.body.classList.remove("modal-open");
        playRustle();

        const envelopeToRestore = activeEnvelope;
        if (envelopeToRestore) {
          envelopeToRestore.setAttribute("aria-expanded", "false");
          envelopeToRestore.focus({ preventScroll: true });
        }

        const delay = motionQuery.matches ? 120 : 410;
        window.setTimeout(() => {
          if (envelopeToRestore) {
            envelopeToRestore.classList.remove("is-opening");
          }
          activeEnvelope = null;
          busy = false;
        }, delay);
      }

      envelopeButtons.forEach((button) => {
        button.addEventListener("click", () => {
          const index = Number(button.dataset.noteIndex);
          openLetter(button, notes[index]);
        });
      });

      foldBack.addEventListener("click", closeLetter);
      modalScrim.addEventListener("click", closeLetter);

      modal.addEventListener("keydown", (event) => {
        if (event.key === "Escape") {
          event.preventDefault();
          closeLetter();
          return;
        }

        if (event.key === "Tab" && modal.classList.contains("is-visible")) {
          const focusable = [...modal.querySelectorAll("button:not([disabled])")];
          if (!focusable.length) {
            event.preventDefault();
            return;
          }

          const first = focusable[0];
          const last = focusable[focusable.length - 1];

          if (event.shiftKey && document.activeElement === first) {
            event.preventDefault();
            last.focus();
          } else if (!event.shiftKey && document.activeElement === last) {
            event.preventDefault();
            first.focus();
          }
        }
      });

      // Ambient gold dust, drawn at device-pixel resolution for crispness.
      const canvas = document.getElementById("ambient-dust");
      const ctx = canvas.getContext("2d");
      let particles = [];
      let canvasWidth = 0;
      let canvasHeight = 0;
      let previousFrame = 0;

      function createParticle() {
        return {
          x: Math.random() * canvasWidth,
          y: Math.random() * canvasHeight,
          radius: 0.45 + Math.random() * 1.2,
          opacity: 0.16 + Math.random() * 0.45,
          speed: 0.08 + Math.random() * 0.2,
          drift: 0.25 + Math.random() * 0.7,
          phase: Math.random() * Math.PI * 2
        };
      }

      function resizeCanvas() {
        const ratio = Math.min(window.devicePixelRatio || 1, 2);
        canvasWidth = window.innerWidth;
        canvasHeight = window.innerHeight;
        canvas.width = Math.round(canvasWidth * ratio);
        canvas.height = Math.round(canvasHeight * ratio);
        ctx.setTransform(ratio, 0, 0, ratio, 0, 0);

        const targetCount = Math.min(
          88,
          Math.max(24, Math.round((canvasWidth * canvasHeight) / 19000))
        );

        if (particles.length < targetCount) {
          while (particles.length < targetCount) particles.push(createParticle());
        } else {
          particles.length = targetCount;
        }

        if (motionQuery.matches) drawDust(0, false);
      }

      function drawDust(timestamp, animate = true) {
        const frameScale = previousFrame
          ? Math.min((timestamp - previousFrame) / 16.67, 3)
          : 1;
        previousFrame = timestamp || previousFrame;

        ctx.clearRect(0, 0, canvasWidth, canvasHeight);

        for (const particle of particles) {
          if (animate && !motionQuery.matches) {
            particle.y -= particle.speed * frameScale;
            particle.x += Math.sin(timestamp * 0.00045 + particle.phase) *
              particle.drift * 0.035 * frameScale;

            if (particle.y < -8) {
              particle.y = canvasHeight + 8;
              particle.x = Math.random() * canvasWidth;
            }
            if (particle.x < -8) particle.x = canvasWidth + 8;
            if (particle.x > canvasWidth + 8) particle.x = -8;
          }

          const shimmer = 0.72 + 0.28 * Math.sin(
            timestamp * 0.001 + particle.phase
          );
          const alpha = particle.opacity * shimmer;

          ctx.beginPath();
          ctx.fillStyle = `rgba(210, 164, 91, ${alpha * 0.12})`;
          ctx.arc(
            particle.x,
            particle.y,
            particle.radius * 3.2,
            0,
            Math.PI * 2
          );
          ctx.fill();

          ctx.beginPath();
          ctx.fillStyle = `rgba(239, 199, 119, ${alpha})`;
          ctx.arc(
            particle.x,
            particle.y,
            particle.radius,
            0,
            Math.PI * 2
          );
          ctx.fill();
        }

        if (animate && !motionQuery.matches) {
          window.requestAnimationFrame((time) => drawDust(time, true));
        }
      }

      resizeCanvas();
      if (!motionQuery.matches) {
        window.requestAnimationFrame((time) => drawDust(time, true));
      }

      window.addEventListener("resize", resizeCanvas, { passive: true });

      if (motionQuery.addEventListener) {
        motionQuery.addEventListener("change", () => {
          previousFrame = 0;
          if (motionQuery.matches) {
            drawDust(0, false);
          } else {
            window.requestAnimationFrame((time) => drawDust(time, true));
          }
        });
      }

      updateSoundButton();
    })();
  </script>
</body>
</html>
