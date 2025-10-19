<!-- save this as banner.svg in your repo root -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 160" width="1000" height="160" preserveAspectRatio="xMidYMid meet" role="img" aria-label="Hello Developers, I'm Duda">
  <defs>
    <linearGradient id="grad" x1="0" x2="1" y1="0" y2="0">
      <stop offset="0%" stop-color="#ff7eb9">
        <animate attributeName="stop-color" values="#ff7eb9;#d291ff;#fbeaff;#ff7eb9" dur="4s" repeatCount="indefinite"/>
      </stop>
      <stop offset="50%" stop-color="#d291ff">
        <animate attributeName="stop-color" values="#d291ff;#fbeaff;#ff7eb9;#d291ff" dur="4s" repeatCount="indefinite"/>
      </stop>
      <stop offset="100%" stop-color="#fbeaff">
        <animate attributeName="stop-color" values="#fbeaff;#ff7eb9;#d291ff;#fbeaff" dur="4s" repeatCount="indefinite"/>
      </stop>
    </linearGradient>

    <!-- optional soft glow -->
    <filter id="softGlow" x="-40%" y="-40%" width="180%" height="180%">
      <feGaussianBlur stdDeviation="8" result="blur"/>
      <feMerge>
        <feMergeNode in="blur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
  </defs>

  <!-- background (transparent) -->

  <!-- main text -->
  <text x="50%" y="50%" dominant-baseline="middle" text-anchor="middle"
        font-family="Segoe UI, Roboto, Helvetica, Arial, sans-serif"
        font-size="36" font-weight="700" fill="url(#grad)" filter="url(#softGlow)">
    💗 Hello Developers, I'm Duda 💗
  </text>

  <!-- small subtitle -->
  <text x="50%" y="76%" dominant-baseline="middle" text-anchor="middle"
        font-family="Segoe UI, Roboto, Helvetica, Arial, sans-serif"
        font-size="14" fill="#f2e8f0" opacity="0.95">
    Planning Intern @ Lenovo • Java • Python • Salesforce • Indaiatuba - SP
  </text>
</svg>
