<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 300" width="1200" height="300" role="img" aria-labelledby="t d">
  <title id="t">Ajay Chauhan, Frontend Web Developer</title>
  <desc id="d">Name and role on a dark background with a slowly moving accent line.</desc>

  <defs>
    <linearGradient id="accent" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="#6366F1" stop-opacity="0"/>
      <stop offset="0.35" stop-color="#6366F1"/>
      <stop offset="0.65" stop-color="#38BDF8"/>
      <stop offset="1" stop-color="#38BDF8" stop-opacity="0"/>
    </linearGradient>
    <pattern id="dots" width="28" height="28" patternUnits="userSpaceOnUse">
      <circle cx="2" cy="2" r="1.2" fill="#FFFFFF" fill-opacity="0.07"/>
    </pattern>
    <linearGradient id="fade" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0.35" stop-color="#fff" stop-opacity="0"/>
      <stop offset="1" stop-color="#fff" stop-opacity="1"/>
    </linearGradient>
    <mask id="dotmask">
      <rect width="1200" height="300" fill="url(#fade)"/>
    </mask>
  </defs>

  <style>
    .name  { font: 700 68px 'Segoe UI', 'Helvetica Neue', Arial, sans-serif; fill: #F4F5FA; letter-spacing: -1.5px; }
    .role  { font: 500 26px 'Segoe UI', 'Helvetica Neue', Arial, sans-serif; fill: #9CA3C4; }
    .stack { font: 400 18px 'Segoe UI', 'Helvetica Neue', Arial, sans-serif; fill: #6B7194; }
    .in    { opacity: 0; animation: rise 0.9s ease-out forwards; }
    .d1 { animation-delay: 0.1s; }
    .d2 { animation-delay: 0.35s; }
    .d3 { animation-delay: 0.6s; }
    .line  { animation: slide 7s ease-in-out infinite alternate; }
    @keyframes rise  { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }
    @keyframes slide { from { transform: translateX(-160px); } to { transform: translateX(160px); } }
    @media (prefers-reduced-motion: reduce) {
      .in   { animation: none; opacity: 1; }
      .line { animation: none; }
    }
  </style>

  <rect width="1200" height="300" rx="16" fill="#0D0E14"/>
  <rect width="1200" height="300" rx="16" fill="url(#dots)" mask="url(#dotmask)"/>

  <text class="name in d1" x="80" y="125">Ajay Chauhan</text>
  <text class="role in d2" x="82" y="170">Frontend Web Developer</text>

  <g class="in d3">
    <rect x="80" y="196" width="520" height="2" rx="1" fill="#1C1E2B"/>
    <g clip-path="inset(0)">
      <rect class="line" x="80" y="196" width="520" height="2" rx="1" fill="url(#accent)"/>
    </g>
    <text class="stack" x="82" y="232">JavaScript, HTML, CSS and AI-assisted development</text>
  </g>
</svg>
