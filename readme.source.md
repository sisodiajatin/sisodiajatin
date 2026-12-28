```aura width=800 height=400
<div style={{ position: 'relative', display: 'flex', width: 800, height: 400, background: '#F5121D' }}>
  <style>{`
    @keyframes glance { 0%, 8%, 40%, 100% { transform: translateX(0); } 14%, 20% { transform: translateX(-13px); } 27%, 34% { transform: translateX(13px); } }
    @keyframes blink { 0%, 46%, 50%, 100% { transform: scaleY(1); } 48% { transform: scaleY(0.06); } }
    [id^="eye-"] { transform-box: fill-box; transform-origin: center; animation: blink 9s ease-in-out infinite; }
    [id^="iris-"] { animation: glance 9s ease-in-out infinite; }
    ${Array.from({ length: 10 }, (_, c) => `[id$="-c${c}"] { animation-delay: ${c * 0.09}s; }`).join('\n')}
    @media (prefers-reduced-motion: reduce) { [id^="eye-"], [id^="iris-"] { animation: none; } }
  `}</style>
  <svg width="800" height="200" viewBox="0 0 800 200" style={{ position: 'absolute', top: 0, left: 0 }}>
    {Array.from({ length: 40 }, (_, i) => {
      const c = i % 10, r = Math.floor(i / 10), x = c * 80 + 40, y = r * 50 + 25;
      return (
        <g id={`eye-${r}-c${c}`}>
          <path d={`M${x - 40} ${y}Q${x} ${y - 46} ${x + 40} ${y}Q${x} ${y + 46} ${x - 40} ${y}Z`} fill="#000000" />
          <g id={`iris-${r}-c${c}`}>
            <circle cx={x} cy={y} r="14" fill="#F5121D" />
            <circle cx={x} cy={y} r="6" fill="#000000" />
          </g>
        </g>
      );
    })}
  </svg>
  <div style={{ position: 'absolute', top: 216, left: 32, display: 'flex', flexDirection: 'column', color: '#000000' }}>
    <span style={{ fontFamily: 'DelaGothicOne', fontSize: 94, lineHeight: 1, letterSpacing: -3 }}>Jatin Sisodia</span>
    <span style={{ fontFamily: 'SchibstedGrotesk', fontSize: 31, lineHeight: 1.25, marginTop: 14 }}>AI that watches code, documents and networks.</span>
  </div>
</div>
```

MS Computer Science, WPI '26. Based in Jersey City, NJ.

## Projects

```aura width=400 height=300 link="https://github.com/sisodiajatin/Argus---Ai-Code-Review-Assistant" inline
<div style={{ display: 'flex', width: 400, height: 300, paddingRight: 4 }}>
  <div style={{ position: 'relative', display: 'flex', flexDirection: 'column', justifyContent: 'flex-end', width: 396, height: 300, padding: 24, background: '#000000', color: '#FFFFFF' }}>
    <svg width="396" height="150" viewBox="0 0 396 150" style={{ position: 'absolute', top: 0, left: 0 }}>
      <path d="M24 78Q124 -34 224 78Q124 190 24 78Z" fill="#F5121D" />
      <circle cx="124" cy="78" r="38" fill="#000000" />
      <circle cx="124" cy="78" r="15" fill="#F5121D" />
    </svg>
    <span style={{ fontFamily: 'DelaGothicOne', fontSize: 34, lineHeight: 1.1, color: '#F5121D' }}>Argus</span>
    <span style={{ fontFamily: 'SchibstedGrotesk', fontSize: 20, lineHeight: 1.3, marginTop: 8 }}>Reviews pull requests and flags bugs, security holes and slow code.</span>
  </div>
</div>
```

```aura width=400 height=300 link="https://github.com/sisodiajatin/Forgery-Lab" inline
<div style={{ display: 'flex', width: 400, height: 300, paddingLeft: 4 }}>
  <div style={{ position: 'relative', display: 'flex', flexDirection: 'column', justifyContent: 'flex-end', width: 396, height: 300, padding: 24, background: '#F5121D', color: '#000000' }}>
    <svg width="396" height="150" viewBox="0 0 396 150" style={{ position: 'absolute', top: 0, left: 0 }}>
      {Array.from({ length: 21 }, (_, i) => {
        const x = 24 + (i % 7) * 40, y = 26 + Math.floor(i / 7) * 40;
        return <rect x={x} y={y} width="28" height="28" fill="#000000" transform={i === 11 ? `rotate(20 ${x + 14} ${y + 14})` : 'rotate(0)'} />;
      })}
    </svg>
    <span style={{ fontFamily: 'DelaGothicOne', fontSize: 34, lineHeight: 1.1 }}>Forgery Lab</span>
    <span style={{ fontFamily: 'SchibstedGrotesk', fontSize: 20, lineHeight: 1.3, marginTop: 8 }}>Attacks AI detectors with fakes to see whether you can trust them.</span>
  </div>
</div>
```

```aura width=400 height=300 link="https://github.com/sisodiajatin/Sentinel-DDos-Attack-Map" inline
<div style={{ display: 'flex', width: 400, height: 300, paddingRight: 4 }}>
  <div style={{ position: 'relative', display: 'flex', flexDirection: 'column', justifyContent: 'flex-end', width: 396, height: 300, padding: 24, background: '#F5121D', color: '#000000' }}>
    <svg width="396" height="150" viewBox="0 0 396 150" style={{ position: 'absolute', top: 0, left: 0 }}>
      <circle cx="84" cy="82" r="60" fill="#000000" />
      <path d="M84 22V142M24 82H144M84 22Q34 82 84 142M84 22Q134 82 84 142" fill="none" stroke="#F5121D" strokeWidth="3" />
      <path d="M112 60Q190 -10 268 98M112 60Q220 -30 340 98M112 60Q160 20 200 98" fill="none" stroke="#000000" strokeWidth="5" />
      <circle cx="112" cy="60" r="8" fill="#F5121D" />
      <circle cx="200" cy="98" r="9" fill="#000000" />
      <circle cx="268" cy="98" r="9" fill="#000000" />
      <circle cx="340" cy="98" r="9" fill="#000000" />
    </svg>
    <span style={{ fontFamily: 'DelaGothicOne', fontSize: 34, lineHeight: 1.1 }}>SentinelVis</span>
    <span style={{ fontFamily: 'SchibstedGrotesk', fontSize: 20, lineHeight: 1.3, marginTop: 8 }}>Maps DDoS attacks on a 3D globe as they cross the world.</span>
  </div>
</div>
```

```aura width=400 height=300 link="https://github.com/sisodiajatin/Agentic-RL-Training-Infrastructure" inline
<div style={{ display: 'flex', width: 400, height: 300, paddingLeft: 4 }}>
  <div style={{ position: 'relative', display: 'flex', flexDirection: 'column', justifyContent: 'flex-end', width: 396, height: 300, padding: 24, background: '#000000', color: '#FFFFFF' }}>
    <div style={{ position: 'absolute', top: 26, left: 24, display: 'flex', flexDirection: 'column', fontFamily: 'DelaGothicOne', fontSize: 24 }}>
      <div style={{ display: 'flex', alignItems: 'center', width: 164, height: 50, paddingLeft: 12, background: '#FFFFFF', color: '#000000' }}>17.5%</div>
      <div style={{ display: 'flex', alignItems: 'center', width: 348, height: 50, paddingLeft: 12, marginTop: 8, background: '#F5121D', color: '#000000' }}>37.0%</div>
    </div>
    <span style={{ fontFamily: 'DelaGothicOne', fontSize: 34, lineHeight: 1.1, color: '#F5121D' }}>Agentic RL</span>
    <span style={{ fontFamily: 'SchibstedGrotesk', fontSize: 20, lineHeight: 1.3, marginTop: 8 }}>Doubled a small model's test score on one laptop GPU.</span>
  </div>
</div>
```

Open a repo: [Argus](https://github.com/sisodiajatin/Argus---Ai-Code-Review-Assistant), [Forgery Lab](https://github.com/sisodiajatin/Forgery-Lab), [SentinelVis](https://github.com/sisodiajatin/Sentinel-DDos-Attack-Map), [Agentic RL](https://github.com/sisodiajatin/Agentic-RL-Training-Infrastructure)

## What I work with

```aura width=800 height=212
<div style={{ display: 'flex', flexWrap: 'wrap', alignContent: 'center', width: 800, height: 212, padding: '0 32px', background: '#000000', color: '#F5121D', fontFamily: 'DelaGothicOne', fontSize: 38, lineHeight: 1.35 }}>
  Python, TypeScript, JavaScript, C#, Java, C++, PyTorch, Next.js, PostgreSQL, MySQL, Docker
</div>
```

## Say hello

[LinkedIn](https://linkedin.com/in/jatin-sisodia-9b3436197) or [Instagram](https://instagram.com/jatin__sisodia)
