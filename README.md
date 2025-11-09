# AlexBets
Alex's Bets
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Alex's Weekly Bets</title>
<style>
  :root{
    --bg:#fbfbfb; --card:#fff; --muted:#6b7280; --accent:#0f766e;
    --accent-2:#d97706; --danger:#dc2626; --glass: rgba(15,118,110,0.06);
    --text:#0f172a;
    --radius:12px;
  }
  @media (prefers-color-scheme:dark){
    :root{
      --bg:#0b1220; --card:#071127; --muted:#9aa4b2; --accent:#34d399;
      --accent-2:#f59e0b; --danger:#fb7185; --glass: rgba(255,255,255,0.03);
      --text:#ecf0f6;
    }
  }
  body{margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial;
       background:linear-gradient(180deg,var(--bg),var(--bg)); color:var(--text); -webkit-font-smoothing:antialiased;}
  .container{max-width:980px;margin:28px auto;padding:20px;}
  header{display:flex;gap:16px;align-items:center;justify-content:space-between;margin-bottom:18px;}
  .brand{display:flex;gap:12px;align-items:center}
  .logo{
    width:58px;height:58px;border-radius:10px;background:var(--glass);display:flex;align-items:center;justify-content:center;
    font-weight:700;font-size:18px;color:var(--accent);
  }
  h1{margin:0;font-size:20px;}
  .meta{color:var(--muted);font-size:13px}
  .tracker{display:flex;gap:12px;align-items:center}
  .tracker .box{background:var(--card);padding:10px 14px;border-radius:10px;box-shadow:0 6px 18px rgba(2,6,23,0.06);}
  .net-positive{color:var(--accent);font-weight:700}
  .net-negative{color:var(--danger);font-weight:700}
  .controls{display:flex;gap:10px;align-items:center}
  select,input[type=search]{padding:8px 10px;border-radius:10px;border:1px solid rgba(0,0,0,0.06);background:transparent;color:var(--text)}
  main{margin-top:14px}
  .week{margin-bottom:18px}
  .week-header{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:12px;border-radius:12px;background:var(--card);cursor:pointer}
  .week-left{display:flex;gap:12px;align-items:center}
  .week-title{font-weight:700}
  .week-meta{color:var(--muted);font-size:13px}
  .chev{font-size:14px;color:var(--muted)}
  .cards{margin-top:10px;display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:12px}
  .bet{background:var(--card);padding:12px;border-radius:12px;box-shadow:0 6px 16px rgba(2,6,23,0.04);position:relative}
  .bet .top{display:flex;justify-content:space-between;align-items:flex-start;gap:8px}
  .badge{font-size:12px;padding:6px 8px;border-radius:999px;background:var(--glass);color:var(--muted)}
  .match{font-weight:700;margin-top:8px}
  .meta-row{margin-top:8px;color:var(--muted);font-size:13px;display:flex;gap:8px;flex-wrap:wrap}
  .units{font-weight:700}
  .confidence{font-size:14px}
  .notes{margin-top:8px;font-size:14px;color:var(--muted);white-space:pre-wrap}
  .result{position:absolute;right:12px;top:12px;padding:6px 8px;border-radius:8px;font-weight:700}
  .result.win{background:rgba(34,197,94,0.12);color:#10b981}
  .result.loss{background:rgba(239,68,68,0.08);color:#ef4444}
  .result.pending{background:rgba(148,163,184,0.06);color:var(--muted)}
  footer{margin-top:20px;color:var(--muted);font-size:13px;text-align:center}
  .about{margin-top:18px;background:var(--card);padding:12px;border-radius:12px;color:var(--muted)}
  .stars{letter-spacing:4px}
  .leg-list{margin-top:8px;padding-left:14px;color:var(--muted)}
  .small{font-size:13px;color:var(--muted)}
  /* responsive */
  @media (max-width:560px){
    header{flex-direction:column;align-items:flex-start}
    .controls{width:100%}
  }
</style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo" aria-hidden>AWB</div>
        <div>
          <h1>Alex's Weekly Bets</h1>
          <div class="meta">Simple picks — notes included · Edit this file weekly to update picks</div>
        </div>
      </div>

      <div class="tracker">
        <div class="box small">Last updated: <span id="lastUpdated" style="font-weight:700;margin-left:6px">—</span></div>
        <div class="box">
          <div style="font-size:12px;color:var(--muted)">Net units</div>
          <div id="netUnits" style="font-size:20px;margin-top:4px">0</div>
        </div>
      </div>
    </header>

    <div class="controls" style="margin-bottom:12px">
      <label class="small">Filter:</label>
      <select id="sportFilter" aria-label="Filter by sport">
        <option value="all">All sports</option>
        <option value="NFL">NFL</option>
        <option value="NBA">NBA</option>
        <option value="MLB">MLB</option>
        <option value="NHL">NHL</option>
        <option value="Other">Other</option>
      </select>
      <div style="flex:1"></div>
      <div class="small">Tip: edit bets directly in this file. Save and refresh to auto-update totals.</div>
    </div>

    <main id="weeksRoot">
      <!-- ===== Example: Current Week (always expanded) ===== -->
      <section class="week" data-week="Week 11" data-week-id="week-11">
        <div class="week-header" data-toggle>
          <div class="week-left">
            <div style="font-size:13px" class="badge">Current</div>
            <div>
              <div class="week-title">Week 11 — (Current picks)</div>
              <div class="week-meta">Nov 9 — Nov 16 &middot; Click card to expand/collapse previous weeks</div>
            </div>
          </div>
          <div class="chev">▼</div>
        </div>

        <div class="cards" data-cards>
          <!-- ----- Single bet example ----- -->
          <article class="bet" data-sport="NFL">
            <div class="top">
              <div>
                <div class="badge">NFL · Spread</div>
                <div class="match">Buffalo Bills @ New England Patriots</div>
                <div class="meta-row">
                  <div class="small">Pick: <strong>Bills -3</strong></div>
                  <div class="small">Odds: -110</div>
                  <div class="small">Units: <span class="units">1.5</span></div>
                  <div class="small confidence" data-rating="4">Confidence: <span class="stars" aria-hidden>⭐⭐⭐⭐☆</span> (4/5)</div>
                </div>
              </div>
              <div class="result pending">Pending</div>
            </div>
            <div class="notes">Reasoning: Bills have a stronger run game and QB is trending up. Expect Pats defense to miss a couple plays late.</div>
          </article>

          <!-- ----- Parlay example ----- -->
          <article class="bet" data-sport="NFL" data-type="parlay">
            <div class="top">
              <div>
                <div class="badge">NFL · 3-Leg Parlay</div>
                <div class="match">3-leg NFL Parlay</div>
                <div class="meta-row">
                  <div class="small">Odds: +750</div>
                  <div class="small">Units: <span class="units">1</span></div>
                  <div class="small confidence" data-rating="3">Confidence: <span class="stars">⭐⭐⭐☆☆</span> (3/5)</div>
                </div>
              </div>
              <div class="result pending">Pending</div>
            </div>
            <div class="leg-list">
              • KC -3 (Single) — Reason: defense mismatch<br>
              • DAL ML — Reason: matchup favorable<br>
              • Over 49.5 TB @ NO — Reason: both offenses rough up secondary
            </div>
            <div class="notes">Notes: Small 3-leg parlay for upside. Risk 1 unit.</div>
          </article>

          <!-- ----- Another single bet example (loss example showing negative units entry) ----- -->
          <article class="bet" data-sport="NBA">
            <div class="top">
              <div>
                <div class="badge">NBA · Moneyline</div>
                <div class="match">Lakers @ Warriors</div>
                <div class="meta-row">
                  <div class="small">Pick: Warriors ML</div>
                  <div class="small">Odds: -140</div>
                  <div class="small">Units: <span class="units">-0.5</span></div>
                  <div class="small confidence" data-rating="2">Confidence: <span class="stars">⭐⭐☆☆☆</span> (2/5)</div>
                </div>
              </div>
              <div class="result loss">Loss</div>
            </div>
            <div class="notes">Entered as -0.5 to reflect realized P/L (lost half unit).</div>
          </article>
        </div>
      </section>

      <!-- ===== Example: Previous Week (collapsible) ===== -->
      <section class="week" data-week="Week 10" data-week-id="week-10">
        <div class="week-header" data-toggle>
          <div class="week-left">
            <div style="font-size:13px" class="badge">Week 10</div>
            <div>
              <div class="week-title">Week 10 — Archive</div>
              <div class="week-meta">Oct 26 — Nov 2</div>
            </div>
          </div>
          <div class="chev">▼</div>
        </div>

        <div class="cards" data-cards style="display:none">
          <article class="bet" data-sport="NFL">
            <div class="top">
              <div>
                <div class="badge">NFL · Prop</div>
                <div class="match">Jonathan Taylor Over 78.5 Rush Yds</div>
                <div class="meta-row">
                  <div class="small">Odds: -120</div>
                  <div class="small">Units: <span class="units">1</span></div>
                  <div class="small confidence" data-rating="5">Confidence: <span class="stars">⭐⭐⭐⭐⭐</span> (5/5)</div>
                </div>
              </div>
              <div class="result win">Win</div>
            </div>
            <div class="notes">Taylor gets workhorse usage this week per matchup. Result: won +1u.</div>
          </article>

          <article class="bet" data-sport="MLB">
            <div class="top">
              <div>
                <div class="badge">MLB · Spread</div>
                <div class="match">Yankees @ Red Sox</div>
                <div class="meta-row">
                  <div class="small">Pick: Yankees +1.5</div>
                  <div class="small">Odds: -110</div>
                  <div class="small">Units: <span class="units">0.5</span></div>
                  <div class="small confidence" data-rating="3">Confidence: <span class="stars">⭐⭐⭐☆☆</span> (3/5)</div>
                </div>
              </div>
              <div class="result loss">Loss</div>
            </div>
            <div class="notes">Small hedge play. Result: lost -0.5u.</div>
          </article>
        </div>
      </section>
      <!-- ===== Add more weeks below using the same structure ===== -->
    </main>

    <div class="about">
      <strong>About / Disclaimer:</strong> For entertainment purposes only. This site shows picks and notes; it is not financial or betting advice. You control what you enter here.
    </div>

    <footer>
      <div style="margin-top:12px" class="small">Edit this file each week: add or update bet cards under the appropriate week section, then save and push to your host.</div>
    </footer>
  </div>

<script>
(function init(){
  // Utility helpers
  function qsAll(sel, root=document) { return Array.from(root.querySelectorAll(sel)); }
  function qs(sel, root=document) { return root.querySelector(sel); }

  // Render last updated: use document.lastModified when available, else current date/time
  const lastEl = qs('#lastUpdated');
  const lm = document.lastModified;
  if (lm && lm !== '') {
    lastEl.textContent = new Date(lm).toLocaleString();
  } else {
    lastEl.textContent = new Date().toLocaleString();
  }

  // Expand/Collapse logic for weeks: current week should be visible (we left cards visible for current)
  qsAll('.week-header').forEach(header => {
    header.addEventListener('click', () => {
      const week = header.parentElement;
      const cards = week.querySelector('[data-cards]');
      if (!cards) return;
      // toggle display, allowing multiple open
      if (cards.style.display === 'none' || cards.style.display === '') {
        cards.style.display = 'grid';
        header.querySelector('.chev').textContent = '▲';
      } else {
        cards.style.display = 'none';
        header.querySelector('.chev').textContent = '▼';
      }
    });
  });

  // Render star visuals from data-rating if present
  qsAll('.confidence').forEach(el => {
    const r = parseInt(el.getAttribute('data-rating')||'0',10);
    const stars = '★★★★★'.slice(0,r) + '☆☆☆☆☆'.slice(0,5-r);
    el.querySelector('.stars').textContent = stars;
  });

  // Filtering by sport
  const sportFilter = qs('#sportFilter');
  sportFilter.addEventListener('change', () => {
    const val = sportFilter.value;
    qsAll('.bet').forEach(b => {
      const s = b.getAttribute('data-sport') || 'Other';
      if (val === 'all' || s === val) b.style.display = '';
      else b.style.display = 'none';
    });
  });

  // Net units calculation
  function parseUnitsText(txt){
    if (!txt) return NaN;
    txt = String(txt).trim();
    // If has explicit + or - sign at start
    const explicitMatch = txt.match(/^([+-]\s*\d+(\.\d+)?)/);
    if (explicitMatch) return parseFloat(explicitMatch[1].replace(/\s+/,''));
    // otherwise parse as positive number
    const n = parseFloat(txt.replace(/[^\d.\-]/g,''));
    return isNaN(n) ? NaN : n;
  }

  function computeNetUnits(){
    const bets = qsAll('.bet');
    let net = 0;
    bets.forEach(b => {
      const unitsEl = b.querySelector('.units');
      const unitsTxt = unitsEl ? unitsEl.textContent.trim() : '';
      let u = parseUnitsText(unitsTxt);
      const resultEl = b.querySelector('.result');
      const result = resultEl ? resultEl.textContent.trim().toLowerCase() : 'pending';
      // If explicit signed units provided (e.g., +1.5 or -0.5) then use that directly
      const hasExplicitSign = (/^[+-]\s*\d/).test(unitsTxt);
      if (!hasExplicitSign) {
        // apply sign based on result
        if (result === 'win') u = Math.abs(u);
        else if (result === 'loss') u = -Math.abs(u);
        else u = 0; // pending / push
      }
      if (!isNaN(u)) net += u;
    });
    // format net with sign and one or two decimals
    const out = (Math.abs(net) % 1 === 0) ? net.toFixed(0) : net.toFixed(2);
    const el = qs('#netUnits');
    el.textContent = (net > 0 ? '+' : '') + out + ' u';
    el.className = net >= 0 ? 'net-positive' : 'net-negative';
  }

  // initial compute
  computeNetUnits();

  // Expose a global function in case you edit DOM and want to recompute without reload
  window.recomputeNet = computeNetUnits;

  // Accessibility: keyboard toggle for weeks
  qsAll('.week-header').forEach(h => { h.tabIndex = 0; h.addEventListener('keydown', e => { if(e.key === 'Enter' || e.key === ' ') h.click(); }); });

  // Optional: make clicking a bet card toggle a "details" class - (you can extend)
  qsAll('.bet').forEach(card => {
    card.addEventListener('click', (e) => {
      // avoid toggling when clicking elements like links in the future
      if (e.target.tagName.toLowerCase() === 'a') return;
      card.classList.toggle('expanded');
    });
  });

  // If you change units or result directly in the file and re-save, totals will update on load.
})();
</script>
</body>
</html>
