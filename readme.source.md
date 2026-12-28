```aura width=800 height=420
(() => {
  const W = 44, H = 22;
  const lift = [10, 46, 22, 64, 4, 34, 54, 16, 40, 0, 58, 28, 8];
  const blocks = [];
  for (let r = 0; r < 9; r++) for (let c = 0; c < 9; c++) {
    const x = c * 100 + (r % 2) * 50, y = 296 + r * 25;
    const k = (c * 5 + r * 7) % 13, h = lift[k];
    const red = h > 44;
    const [top, left, right] = red ? ['#FF2B35', '#B50C15', '#6E070C'] : ['#34343A', '#1F1F23', '#121215'];
    const t = y - h;
    blocks.push(
      <g id={`b${r}-${c}-w${(c + Math.floor(r / 2)) % 12}`}>
        <path d={`M${x - W} ${t}L${x} ${t + H}V${t + H + 190}L${x - W} ${t + 190}Z`} fill={left} />
        <path d={`M${x + W} ${t}L${x} ${t + H}V${t + H + 190}L${x + W} ${t + 190}Z`} fill={right} />
        <path d={`M${x} ${t - H}L${x + W} ${t}L${x} ${t + H}L${x - W} ${t}Z`} fill={top} stroke={red ? '#FF7078' : '#55555E'} strokeWidth="1.5" />
      </g>
    );
  }
  const name = { position: 'absolute', fontFamily: 'DelaGothicOne', fontSize: 92, lineHeight: 1, letterSpacing: -2 };
  return (
    <div style={{ position: 'relative', display: 'flex', width: 800, height: 420, background: '#000000', borderRadius: 16, overflow: 'hidden' }}>
      <style>{`
        @keyframes swell { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-12px); } }
        [id*="-w"] { animation: swell 6s ease-in-out infinite; }
        ${Array.from({ length: 12 }, (_, i) => `[id$="-w${i}"] { animation-delay: ${-6 + i * 0.5}s; }`).join('\n')}
        @media (prefers-reduced-motion: reduce) { [id*="-w"] { animation: none; } }
      `}</style>
      <svg width="800" height="420" viewBox="0 0 800 420" style={{ position: 'absolute', top: 0, left: 0 }}>{blocks}</svg>
      {Array.from({ length: 11 }, (_, i) => <span style={{ ...name, left: 40 + 11 - i, top: 36 + 11 - i, color: '#7A080E' }}>Jatin Sisodia</span>)}
      <span style={{ ...name, left: 40, top: 36, color: '#FF2B35' }}>Jatin Sisodia</span>
      <span style={{ position: 'absolute', left: 42, top: 154, fontFamily: 'SchibstedGrotesk', fontSize: 29, color: '#FFFFFF' }}>I build AI tools for code, security and research.</span>
    </div>
  );
})()
```

MS Computer Science, WPI '26. Based in Jersey City, NJ.

## Projects

```aura width=400 height=310 link="https://github.com/sisodiajatin/Argus---Ai-Code-Review-Assistant" inline
(() => {
  const box = (cx, cy, a, b, z, w, d, h, [top, left, right]) => {
    const p = (i, j, k) => `${(cx + (i - j) * 0.866).toFixed(1)} ${(cy + (i + j) * 0.5 - k).toFixed(1)}`;
    return (
      <g>
        <path d={`M${p(a, b + d, z + h)}L${p(a + w, b + d, z + h)}L${p(a + w, b + d, z)}L${p(a, b + d, z)}Z`} fill={left} />
        <path d={`M${p(a + w, b, z + h)}L${p(a + w, b + d, z + h)}L${p(a + w, b + d, z)}L${p(a + w, b, z)}Z`} fill={right} />
        <path d={`M${p(a, b, z + h)}L${p(a + w, b, z + h)}L${p(a + w, b + d, z + h)}L${p(a, b + d, z + h)}Z`} fill={top} />
      </g>
    );
  };
  const red = ['#FF2B35', '#B50C15', '#7A080E'], dark = ['#3A3A41', '#232328', '#141417'], white = ['#FFFFFF', '#D2D2D6', '#A3A3AA'];
  return (
    <div style={{ position: 'relative', display: 'flex', width: 400, height: 310 }}>
      <div style={{ position: 'absolute', left: 0, top: 12, width: 394, height: 292, borderRadius: 16, background: '#2A2A2F' }} />
      <div style={{ position: 'absolute', left: 0, top: 0, width: 394, height: 292, borderRadius: 16, background: '#17171A', border: '2px solid #34343A', display: 'flex' }} />
      <svg width="394" height="292" viewBox="0 0 394 292" style={{ position: 'absolute', top: 0, left: 0 }}>
        {box(197, 74, 0, 0, 0, 100, 100, 12, dark)}
        {box(197, 74, 0, 0, 26, 100, 100, 12, white)}
        {[[14, 60], [30, 72], [46, 44], [62, 66], [78, 36]].map(([b, w], i) => box(197, 74, 14, b, 38, w, 8, i === 2 ? 14 : 2, i === 2 ? red : dark))}
      </svg>
      <span style={{ position: 'absolute', left: 24, top: 176, fontFamily: 'DelaGothicOne', fontSize: 32, lineHeight: 1.1, color: '#FF2B35' }}>Argus</span>
      <span style={{ position: 'absolute', left: 24, top: 220, width: 350, fontFamily: 'SchibstedGrotesk', fontSize: 20, lineHeight: 1.3, color: '#FFFFFF' }}>Reviews pull requests and flags bugs, security holes and slow code.</span>
    </div>
  );
})()
```

```aura width=400 height=310 link="https://github.com/sisodiajatin/Forgery-Lab" inline
(() => {
  const box = (cx, cy, a, b, z, w, d, h, [top, left, right]) => {
    const p = (i, j, k) => `${(cx + (i - j) * 0.866).toFixed(1)} ${(cy + (i + j) * 0.5 - k).toFixed(1)}`;
    return (
      <g>
        <path d={`M${p(a, b + d, z + h)}L${p(a + w, b + d, z + h)}L${p(a + w, b + d, z)}L${p(a, b + d, z)}Z`} fill={left} />
        <path d={`M${p(a + w, b, z + h)}L${p(a + w, b + d, z + h)}L${p(a + w, b + d, z)}L${p(a + w, b, z)}Z`} fill={right} />
        <path d={`M${p(a, b, z + h)}L${p(a + w, b, z + h)}L${p(a + w, b + d, z + h)}L${p(a, b + d, z + h)}Z`} fill={top} />
      </g>
    );
  };
  const red = ['#FF2B35', '#B50C15', '#7A080E'], dark = ['#3A3A41', '#232328', '#141417'], white = ['#FFFFFF', '#D2D2D6', '#A3A3AA'];
  return (
    <div style={{ position: 'relative', display: 'flex', width: 400, height: 310 }}>
      <div style={{ position: 'absolute', left: 6, top: 12, width: 394, height: 292, borderRadius: 16, background: '#6A070C' }} />
      <div style={{ position: 'absolute', left: 6, top: 0, width: 394, height: 292, borderRadius: 16, background: '#F5121D', border: '2px solid #8E0A11', display: 'flex' }} />
      <svg width="394" height="292" viewBox="0 0 394 292" style={{ position: 'absolute', top: 0, left: 6 }}>
        {Array.from({ length: 9 }, (_, i) => {
          const a = (i % 3) * 38, b = Math.floor(i / 3) * 38;
          return box(197, 58, a, b, i === 4 ? 24 : 0, 30, 30, 30, i === 4 ? white : dark);
        })}
      </svg>
      <span style={{ position: 'absolute', left: 30, top: 176, fontFamily: 'DelaGothicOne', fontSize: 32, lineHeight: 1.1, color: '#000000' }}>Forgery Lab</span>
      <span style={{ position: 'absolute', left: 30, top: 220, width: 350, fontFamily: 'SchibstedGrotesk', fontSize: 20, lineHeight: 1.3, color: '#000000' }}>Attacks AI detectors with fakes to see whether you can trust them.</span>
    </div>
  );
})()
```

```aura width=400 height=310 link="https://github.com/sisodiajatin/Agentic-RL-Training-Infrastructure" inline
(() => {
  const box = (cx, cy, a, b, z, w, d, h, [top, left, right]) => {
    const p = (i, j, k) => `${(cx + (i - j) * 0.866).toFixed(1)} ${(cy + (i + j) * 0.5 - k).toFixed(1)}`;
    return (
      <g>
        <path d={`M${p(a, b + d, z + h)}L${p(a + w, b + d, z + h)}L${p(a + w, b + d, z)}L${p(a, b + d, z)}Z`} fill={left} />
        <path d={`M${p(a + w, b, z + h)}L${p(a + w, b + d, z + h)}L${p(a + w, b + d, z)}L${p(a + w, b, z)}Z`} fill={right} />
        <path d={`M${p(a, b, z + h)}L${p(a + w, b, z + h)}L${p(a + w, b + d, z + h)}L${p(a, b + d, z + h)}Z`} fill={top} />
      </g>
    );
  };
  const red = ['#FF2B35', '#B50C15', '#7A080E'], dark = ['#3A3A41', '#232328', '#141417'], white = ['#FFFFFF', '#D2D2D6', '#A3A3AA'];
  return (
    <div style={{ position: 'relative', display: 'flex', width: 400, height: 310 }}>
      <div style={{ position: 'absolute', left: 0, top: 12, width: 394, height: 292, borderRadius: 16, background: '#6A070C' }} />
      <div style={{ position: 'absolute', left: 0, top: 0, width: 394, height: 292, borderRadius: 16, background: '#F5121D', border: '2px solid #8E0A11', display: 'flex' }} />
      <svg width="394" height="292" viewBox="0 0 394 292" style={{ position: 'absolute', top: 0, left: 0 }}>
        {box(130, 116, 0, 0, 0, 44, 44, 38, dark)}
        {box(236, 116, 0, 0, 0, 44, 44, 80, white)}
      </svg>
      <span style={{ position: 'absolute', left: 24, top: 176, fontFamily: 'DelaGothicOne', fontSize: 32, lineHeight: 1.1, color: '#000000' }}>Agentic RL</span>
      <span style={{ position: 'absolute', left: 24, top: 220, width: 350, fontFamily: 'SchibstedGrotesk', fontSize: 20, lineHeight: 1.3, color: '#000000' }}>Took a small model from 17.5% to 37% correct on one laptop GPU.</span>
    </div>
  );
})()
```

```aura width=400 height=310 link="https://github.com/sisodiajatin/Sentinel-DDos-Attack-Map" inline
(() => {
  const box = (cx, cy, a, b, z, w, d, h, [top, left, right]) => {
    const p = (i, j, k) => `${(cx + (i - j) * 0.866).toFixed(1)} ${(cy + (i + j) * 0.5 - k).toFixed(1)}`;
    return (
      <g>
        <path d={`M${p(a, b + d, z + h)}L${p(a + w, b + d, z + h)}L${p(a + w, b + d, z)}L${p(a, b + d, z)}Z`} fill={left} />
        <path d={`M${p(a + w, b, z + h)}L${p(a + w, b + d, z + h)}L${p(a + w, b + d, z)}L${p(a + w, b, z)}Z`} fill={right} />
        <path d={`M${p(a, b, z + h)}L${p(a + w, b, z + h)}L${p(a + w, b + d, z + h)}L${p(a, b + d, z + h)}Z`} fill={top} />
      </g>
    );
  };
  const red = ['#FF2B35', '#B50C15', '#7A080E'], dark = ['#3A3A41', '#232328', '#141417'], white = ['#FFFFFF', '#D2D2D6', '#A3A3AA'];
  return (
    <div style={{ position: 'relative', display: 'flex', width: 400, height: 310 }}>
      <div style={{ position: 'absolute', left: 6, top: 12, width: 394, height: 292, borderRadius: 16, background: '#2A2A2F' }} />
      <div style={{ position: 'absolute', left: 6, top: 0, width: 394, height: 292, borderRadius: 16, background: '#17171A', border: '2px solid #34343A', display: 'flex' }} />
      <svg width="394" height="292" viewBox="0 0 394 292" style={{ position: 'absolute', top: 0, left: 6 }}>
        <defs>
          <radialGradient id="globe" cx="36%" cy="30%" r="75%">
            <stop offset="0%" stopColor="#FFFFFF" /><stop offset="50%" stopColor="#C9C9CE" /><stop offset="100%" stopColor="#55555E" />
          </radialGradient>
        </defs>
        <ellipse cx="197" cy="158" rx="62" ry="8" fill="#000000" />
        <circle cx="197" cy="90" r="64" fill="url(#globe)" />
        <path d="M133 90H261M142 58H252M142 122H252M197 26V154" fill="none" stroke="#6E6E78" strokeWidth="1.5" />
        <ellipse cx="197" cy="90" rx="26" ry="64" fill="none" stroke="#6E6E78" strokeWidth="1.5" />
        <ellipse cx="197" cy="90" rx="48" ry="64" fill="none" stroke="#6E6E78" strokeWidth="1.5" />
        <path d="M172 74Q120 -10 60 96M172 74Q250 -30 334 96" fill="none" stroke="#FF2B35" strokeWidth="4" strokeLinecap="round" />
        <circle cx="172" cy="74" r="7" fill="#FF2B35" />
        {box(60, 96, -13, -13, -26, 26, 26, 26, red)}
        {box(334, 96, -13, -13, -26, 26, 26, 26, red)}
      </svg>
      <span style={{ position: 'absolute', left: 30, top: 176, fontFamily: 'DelaGothicOne', fontSize: 32, lineHeight: 1.1, color: '#FF2B35' }}>SentinelVis</span>
      <span style={{ position: 'absolute', left: 30, top: 220, width: 350, fontFamily: 'SchibstedGrotesk', fontSize: 20, lineHeight: 1.3, color: '#FFFFFF' }}>Maps DDoS attacks on a 3D globe as they cross the world.</span>
    </div>
  );
})()
```

Open a repo: [Argus](https://github.com/sisodiajatin/Argus---Ai-Code-Review-Assistant), [Forgery Lab](https://github.com/sisodiajatin/Forgery-Lab), [SentinelVis](https://github.com/sisodiajatin/Sentinel-DDos-Attack-Map), [Agentic RL](https://github.com/sisodiajatin/Agentic-RL-Training-Infrastructure)

## My last 12 months

<img src="./profile/city-3d.svg" width="800" alt="A 3D city of my GitHub contributions over the last 12 months, one building per day, with commits, pull requests, public repos and best streak. Updated daily.">

## What I work with

```aura width=800 height=244
<div style={{ display: 'flex', flexWrap: 'wrap', alignContent: 'center', gap: 14, width: 800, height: 244 }}>
  {['Python', 'TypeScript', 'JavaScript', 'PyTorch', 'Next.js', 'PostgreSQL', 'MySQL', 'Docker', 'Java', 'C#', 'C++'].map((s, i) => {
    const red = i % 3 === 0;
    return (
      <div style={{ display: 'flex', paddingBottom: 9, borderRadius: 12, background: red ? '#7A080E' : '#34343A' }}>
        <div style={{ display: 'flex', padding: '11px 20px', borderRadius: 12, fontFamily: 'DelaGothicOne', fontSize: 23, background: red ? '#F5121D' : '#17171A', color: red ? '#000000' : '#FFFFFF', border: `2px solid ${red ? '#FF5A62' : '#4A4A52'}` }}>{s}</div>
      </div>
    );
  })}
</div>
```

## Say hello

[LinkedIn](https://www.linkedin.com/in/jatin-sisodia/) or [Instagram](https://instagram.com/jatin__sisodia)
