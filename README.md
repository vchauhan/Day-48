[gcc-provider-compare.html](https://github.com/user-attachments/files/30160124/gcc-provider-compare.html)
# Day-48
Build The Verdict Engine
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GCC-as-a-Service Provider Comparison | India</title>
<style>
  :root{
    --bg:#0f1420; --panel:#161d2e; --panel2:#1c2438; --border:#2a3450;
    --text:#e8ecf5; --sub:#95a1c0; --accent:#5b8def; --accent2:#3ecf8e;
    --warn:#e8a33d; --danger:#e8615b; --radius:12px;
  }
  *{box-sizing:border-box;}
  body{
    margin:0; font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;
    background:radial-gradient(1200px 800px at 10% -10%, #1a2440 0%, var(--bg) 55%);
    color:var(--text); line-height:1.5; padding-bottom:60px;
  }
  header{
    padding:36px 24px 20px; max-width:1180px; margin:0 auto;
  }
  header h1{margin:0 0 6px; font-size:28px; letter-spacing:-.02em;}
  header p{margin:0; color:var(--sub); max-width:720px; font-size:15px;}
  .tag{
    display:inline-block; font-size:11px; text-transform:uppercase; letter-spacing:.08em;
    color:var(--accent); background:rgba(91,141,239,.12); border:1px solid rgba(91,141,239,.3);
    padding:3px 9px; border-radius:20px; margin-bottom:12px;
  }
  main{max-width:1180px; margin:0 auto; padding:0 24px;}

  .panel{
    background:linear-gradient(180deg,var(--panel),var(--panel2));
    border:1px solid var(--border); border-radius:var(--radius); padding:22px;
    margin-bottom:20px;
  }
  .panel h2{margin:0 0 14px; font-size:17px;}
  .panel h2 small{color:var(--sub); font-weight:400; font-size:12px; display:block; margin-top:3px;}

  /* Weights */
  .weights-grid{display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:16px;}
  .weight-item{background:rgba(255,255,255,.02); border:1px solid var(--border); border-radius:10px; padding:12px 14px;}
  .weight-item label{display:flex; justify-content:space-between; font-size:13px; margin-bottom:8px;}
  .weight-item label span.val{color:var(--accent); font-weight:600;}
  input[type=range]{width:100%; accent-color:var(--accent); cursor:pointer;}
  .reset-btn{
    background:none; border:1px solid var(--border); color:var(--sub); padding:6px 12px;
    border-radius:8px; font-size:12px; cursor:pointer; margin-top:14px;
  }
  .reset-btn:hover{border-color:var(--accent); color:var(--accent);}

  /* Ranking */
  .rank-list{display:flex; flex-direction:column; gap:10px;}
  .rank-row{
    display:grid; grid-template-columns:34px 1fr 110px; align-items:center; gap:14px;
    background:rgba(255,255,255,.02); border:1px solid var(--border); border-radius:10px; padding:12px 16px;
    transition:transform .25s ease, border-color .25s ease;
  }
  .rank-row .medal{font-size:18px; font-weight:700; color:var(--sub); text-align:center;}
  .rank-row.first{border-color:var(--accent2);}
  .rank-row.first .medal{color:var(--accent2);}
  .rank-name{font-size:15px; font-weight:600;}
  .rank-name small{display:block; font-weight:400; color:var(--sub); font-size:12px; margin-top:2px;}
  .bar-track{height:8px; background:rgba(255,255,255,.06); border-radius:6px; overflow:hidden; margin-top:6px;}
  .bar-fill{height:100%; background:linear-gradient(90deg,var(--accent),var(--accent2)); border-radius:6px; transition:width .3s ease;}
  .score-num{font-size:20px; font-weight:700; text-align:right;}
  .score-num small{display:block; font-size:11px; color:var(--sub); font-weight:400;}

  /* Table */
  table{width:100%; border-collapse:collapse; font-size:13.5px;}
  th,td{text-align:left; padding:10px 12px; border-bottom:1px solid var(--border); vertical-align:top;}
  th{color:var(--sub); font-weight:600; font-size:12px; text-transform:uppercase; letter-spacing:.03em;}
  td.provider-cell{font-weight:600; white-space:nowrap;}
  .flag{
    display:inline-block; font-size:10.5px; padding:2px 7px; border-radius:20px; margin-left:6px;
    vertical-align:middle; white-space:nowrap;
  }
  .flag.est{background:rgba(232,163,61,.15); color:var(--warn); border:1px solid rgba(232,163,61,.35);}
  .flag.sourced{background:rgba(62,207,142,.15); color:var(--accent2); border:1px solid rgba(62,207,142,.35);}
  .cite{color:var(--accent); font-size:11px; cursor:pointer; text-decoration:none; border-bottom:1px dotted var(--accent);}
  .cite:hover{color:#8fb3f7;}

  /* Sources */
  .source-item{padding:10px 0; border-bottom:1px solid var(--border); font-size:13px;}
  .source-item:last-child{border-bottom:none;}
  .source-item a{color:var(--accent); text-decoration:none; font-weight:600;}
  .source-item a:hover{text-decoration:underline;}
  .source-item .meta{color:var(--sub); font-size:12px; margin-top:2px;}
  .source-id{display:inline-block; background:var(--border); color:var(--text); font-size:11px; padding:1px 7px; border-radius:5px; margin-right:8px; font-weight:700;}

  /* Collapsible */
  details{border:1px solid var(--border); border-radius:var(--radius); background:linear-gradient(180deg,var(--panel),var(--panel2)); margin-bottom:20px; overflow:hidden;}
  details summary{
    padding:18px 22px; cursor:pointer; font-weight:600; font-size:15px; list-style:none;
    display:flex; justify-content:space-between; align-items:center;
  }
  details summary::-webkit-details-marker{display:none;}
  details summary .chev{transition:transform .2s ease; color:var(--sub);}
  details[open] summary .chev{transform:rotate(90deg);}
  details .content{padding:0 22px 22px; color:var(--sub); font-size:13.5px;}
  details .content h4{color:var(--text); font-size:13px; margin:16px 0 6px;}
  details .content p{margin:6px 0;}

  .conflict-box{
    background:rgba(232,163,61,.08); border:1px solid rgba(232,163,61,.3); border-radius:8px;
    padding:12px 14px; margin-top:10px; font-size:13px; color:var(--text);
  }

  footer{text-align:center; color:var(--sub); font-size:12px; padding:30px 24px 0;}

  .empty-state, .loading-state{
    text-align:center; padding:40px 20px; color:var(--sub);
  }
  .spinner{
    width:26px; height:26px; border:3px solid var(--border); border-top-color:var(--accent);
    border-radius:50%; margin:0 auto 12px; animation:spin .8s linear infinite;
  }
  @keyframes spin{to{transform:rotate(360deg);}}

  @media (max-width:640px){
    .rank-row{grid-template-columns:28px 1fr 80px; padding:10px 12px;}
    table{font-size:12px;}
    th,td{padding:8px 6px;}
  }
</style>
</head>
<body>

<header>
  <span class="tag">Compare & Decide</span>
  <h1>GCC-as-a-Service Providers in India</h1>
  <p>Built for a US/UK/Australia/Canada SME founder deciding which provider to engage for launching a Global Capability Center. Adjust the weights below to match what matters most to you — the ranking updates live.</p>
</header>

<main>

  <!-- WEIGHTS -->
  <section class="panel" id="weights-panel">
    <h2>Your priorities <small>Drag each slider — 0 means "ignore this criterion," 10 means "this matters a lot."</small></h2>
    <div class="weights-grid" id="weights-grid"></div>
    <button class="reset-btn" id="reset-weights">Reset to equal weights</button>
  </section>

  <!-- RANKING -->
  <section class="panel" id="ranking-panel">
    <h2>Live ranking <small>Recalculated instantly from your weights × sourced scores below.</small></h2>
    <div id="ranking-list" class="rank-list"></div>
  </section>

  <!-- DATA TABLE -->
  <section class="panel">
    <h2>Data behind the scores <small>Every cell is either a sourced fact (green) or an estimate/placeholder (amber) — hover the citation for the source.</small></h2>
    <div style="overflow-x:auto;">
      <table id="data-table"></table>
    </div>
  </section>

  <!-- SOURCES -->
  <section class="panel" id="sources-panel">
    <h2>Sources panel <small>Every citation used to build this comparison.</small></h2>
    <div id="sources-list"></div>
  </section>

  <!-- METHODOLOGY -->
  <details id="methodology">
    <summary>How this was researched <span class="chev">›</span></summary>
    <div class="content" id="methodology-content"></div>
  </details>

</main>

<footer>
  Built as a decision-support tool, not financial or legal advice. Provider pricing changes frequently and is often quoted only after a scoping call — verify current terms directly with each provider before signing.
</footer>

<script>
/* ============ DATA MODEL ============
   Every scored field carries: value (display string), score (1-5, our normalized synthesis),
   sourced (bool), note (short explanation), sourceIds (array into SOURCES)
   ==================================== */

const SOURCES = [
  {id:"S1", org:"ANSR", title:"Global Capability Center-as-a-Service", url:"https://ansr.com/global-capability-center/", note:"Vendor site — states 4–6 week end-to-end GCC setup and a 12-week predictable timeline via its Growth Kit."},
  {id:"S2", org:"ANSR", title:"What is a Global Capability Center?", url:"https://ansr.com/insights-overview/all-about-global-capability-centers/", note:"Vendor site — entity setup timelines, general capex figures for traditional GCC builds."},
  {id:"S3", org:"ANSR", title:"Set Up a Global Capability Center in 12 Weeks", url:"https://ansr.com/videos/set-up-a-gcc-in-12-weeks/", note:"Vendor page confirming the 12-week engagement model."},
  {id:"S4", org:"GCCX Global (third-party comparison)", title:"GCCX vs ANSR vs Wisemonk: How to Choose a GCC Setup", url:"https://gccxglobal.com/blog/competitor-analysis/gccx-vs-ansr-vs-wisemonk-vs-the-founder-led-path-how-to-choose-your-gcc-setup-partner-in-india/", note:"Independent blog (published by a competing GCC advisory) positioning ANSR as enterprise/Fortune 500-scale. Treated as opinion, not vendor-disclosed fact — flagged."},
  {id:"S5", org:"Wisemonk", title:"GCC Setup in India: 2026 Cost & Step Guide", url:"https://www.wisemonk.io/global-capability-centers-in-india", note:"Vendor site — 48-hour EOR onboarding, general market GCC setup cost range ($500K–$2M+), client volume claims."},
  {id:"S6", org:"Wisemonk", title:"GCC India Setup Timeline: How Long It Really Takes (2026)", url:"https://www.wisemonk.io/blogs/timeline-to-launch-a-gcc-in-india", note:"Vendor blog — EOR first hire in 1–2 weeks, SOC 2 Type II / ISO 27001 certified infrastructure, DPDP alignment, scaling timelines by GCC size."},
  {id:"S7", org:"Wisemonk", title:"Employer of Record (EOR) in India: Hire Without an Entity", url:"https://www.wisemonk.io/eor", note:"Vendor pricing page — EOR fees $99–$699/employee/month depending on tier."},
  {id:"S8", org:"Wisemonk", title:"Why Companies Setup GCC in India in 2026", url:"https://www.wisemonk.io/blogs/why-companies-setup-gcc-in-india", note:"Vendor blog — 12–24 week planning-to-operational claim, 300+ client / 2,000+ employee figures."},
  {id:"S9", org:"Sansovi / GoodWorks", title:"Top 10 GCC Companies Transforming India in 2025", url:"https://www.sansovi.com/top-10-gcc-companies-in-india/", note:"Vendor site — 4–8 week GCC setup claim vs. 6–12 month traditional timeline; 13+ years GoodWorkLabs delivery experience."},
  {id:"S10", org:"Sansovi / GoodWorks", title:"GCC Setup in Bengaluru End-to-End", url:"https://www.sansovi.com/gcc-setup-in-bengaluru/", note:"Vendor site — workspace live in 2–4 weeks, contract-to-operational GCC in 90 days, zero-capex pay-as-you-grow model, 1M+ sq ft managed space."},
  {id:"S11", org:"Sansovi / GoodWorks", title:"Partnering With an India-Based GCC Service Provider", url:"https://sansovi.com/india-based-gcc-service-provider/", note:"Vendor site — 6–8 week speed-to-scale claim, BOT engagement model."},
  {id:"S12", org:"Business of GCC (third-party directory)", title:"Sansovi | GCC Partners", url:"https://www.businessofgcc.com/gcc-partners/sansovi", note:"Independent GCC industry directory — Sansovi launched Jan 2025, small dedicated platform team (~6), Hyderabad facility scaling 500→1,500 hires by 2027. Revenue not disclosed."},
  {id:"S13", org:"Alcor", title:"GCC as a Service: Fast, Scalable, Cost-Efficient", url:"https://alcor.com/global-capability-center/", note:"Vendor site — 8–12 week launch timeline for the as-a-service model vs. 6–12 months traditional."},
  {id:"S14", org:"Alcor", title:"Global Capability Center [Setup Guide 2026]", url:"https://alcor.com/global-capability-center-setup/", note:"Vendor guide — governance/compliance frameworks referenced (GDPR, ISO 27001, local labor law) as considerations, not confirmed Alcor certifications."},
  {id:"S15", org:"Opsio (industry explainer, third-party)", title:"Is SOC 2 Applicable in India?", url:"https://opsiocloud.com/in/knowledge-base/is-soc-2-applicable-in-india/", note:"Independent explainer used to confirm SOC 2 / ISO 27001 are the relevant compliance benchmarks North American/European buyers expect from an India GCC partner."}
];

const CRITERIA = [
  {key:"cost", label:"Cost", unit:"lower = cheaper", defaultWeight:6},
  {key:"time", label:"Time to Launch", unit:"lower = faster", defaultWeight:8},
  {key:"talent", label:"Talent Quality / Availability", unit:"higher = better", defaultWeight:7},
  {key:"compliance", label:"Compliance & Legal Risk", unit:"higher = lower risk", defaultWeight:7},
  {key:"scalability", label:"Scalability", unit:"higher = easier to scale", defaultWeight:6}
];

const PROVIDERS = [
  {
    id:"ansr", name:"ANSR", blurb:"Enterprise-grade GCC lifecycle partner; pioneer of the GCC-as-a-Service category in India.",
    scores:{
      cost:{value:"Not publicly disclosed; pricing quoted per engagement", score:3, sourced:false, note:"No published fee schedule found. Neutral mid-score assigned — treat as unverified until you request a quote.", sourceIds:["S1","S2"]},
      time:{value:"4–6 weeks end-to-end setup (12-week model for the structured Growth Kit path)", score:5, sourced:true, note:"Fastest quoted range among the four, directly stated by the vendor.", sourceIds:["S1","S3"]},
      talent:{value:"Positioned for Fortune 500 / large-headcount mandates", score:4, sourced:true, note:"Vendor markets itself around enterprise scale; a third-party comparison blog independently frames ANSR as built for 'hundreds or thousands of heads' — that framing is opinion, not a benchmark.", sourceIds:["S2","S4"]},
      compliance:{value:"Handles entity registration & regulatory filings; no specific certifications (ISO 27001/SOC 2) publicly cited", score:3, sourced:false, note:"Process is described, but no third-party audit/certification was found on the public site. Flagged as an estimate.", sourceIds:["S2"]},
      scalability:{value:"Enterprise-oriented delivery model, positioned for large/complex GCCs", score:4, sourced:true, note:"Inferred from vendor's own enterprise focus and the independent GCCX comparison; not a quantified scale metric.", sourceIds:["S4"]}
    }
  },
  {
    id:"wisemonk", name:"Wisemonk", blurb:"Employer-of-Record specialist that layers full GCC setup on top of fast compliant hiring.",
    scores:{
      cost:{value:"EOR: $99–$699/employee/month (tiered); entity setup $5K–$15K; full GCC build $500K–$2M+", score:5, sourced:true, note:"Most transparent, specific pricing of the four — published fee ranges rather than 'contact us.'", sourceIds:["S5","S7"]},
      time:{value:"First hires in 1–2 weeks via EOR; full GCC planning-to-operational in 12–24 weeks", score:4, sourced:true, note:"Very fast time-to-first-hire, but the fully operational GCC timeline (12–24 wks) is longer than ANSR's or Sansovi's headline claims — this is a genuine methodology difference across vendors, see research panel.", sourceIds:["S6","S8"]},
      talent:{value:"2,000+ employees onboarded across 300+ client companies", score:4, sourced:true, note:"Concrete, vendor-reported volume metric (self-reported, not independently audited).", sourceIds:["S5","S8"]},
      compliance:{value:"SOC 2 Type II & ISO 27001 certified infrastructure; DPDP Act-aligned data residency", score:5, sourced:true, note:"Only provider of the four with explicitly named, checkable certifications.", sourceIds:["S6","S15"]},
      scalability:{value:"Flexes from 10-person pilot to 500-member GCC on the same model", score:4, sourced:true, note:"Explicit range stated by vendor.", sourceIds:["S6"]}
    }
  },
  {
    id:"sansovi", name:"Sansovi (GoodWorks)", blurb:"GCC-as-a-Service platform from GoodWorks Group, backed by 13+ years of GoodWorkLabs delivery experience.",
    scores:{
      cost:{value:"Not publicly disclosed; markets a 'zero-capex, pay-as-you-grow' model", score:3, sourced:false, note:"No $ figures published — the capex claim is a structure description, not a price. Neutral mid-score assigned.", sourceIds:["S10","S11"]},
      time:{value:"4–8 weeks GCC setup claim; workspace live in 2–4 weeks; contract-to-operational in 90 days", score:4, sourced:true, note:"Vendor states multiple timelines depending on what 'launched' means (workspace vs. fully operational) — see conflict note in research panel.", sourceIds:["S9","S10"]},
      talent:{value:"13+ years of GoodWorkLabs tech hiring; Hyderabad facility scaling 500→1,500 hires by 2027", score:4, sourced:true, note:"Track record is vendor-stated; the 500→1,500 figure is a forward-looking plan, not a completed benchmark.", sourceIds:["S9","S12"]},
      compliance:{value:"States 'adherence to local laws,' GST/transfer pricing/EOR compliance; no ISO 27001/SOC 2 cited", score:3, sourced:false, note:"General compliance language only — no named certification found. Flagged as an estimate.", sourceIds:["S10","S11"]},
      scalability:{value:"1M+ sq ft managed office space; zero-capex, pay-as-you-grow; scaling to 1,500 hires by 2027", score:4, sourced:true, note:"Concrete real-estate and headcount figures reported by an independent GCC industry directory, not just the vendor's own site.", sourceIds:["S10","S12"]}
    }
  },
  {
    id:"alcor", name:"Alcor", blurb:"GCC setup and BPO/staffing group offering an entity-optional GCC-as-a-Service model.",
    scores:{
      cost:{value:"Not publicly disclosed", score:3, sourced:false, note:"No pricing found on public pages. Neutral mid-score assigned as an explicit placeholder.", sourceIds:["S13"]},
      time:{value:"8–12 weeks (as-a-service model vs. 6–12 months traditional)", score:3, sourced:true, note:"Slowest quoted range of the four vendors sourced here.", sourceIds:["S13"]},
      talent:{value:"No India-specific talent volume or track-record figures published on the pages reviewed", score:2, sourced:false, note:"Public content focuses on general market comparisons (India vs. LATAM vs. Eastern Europe) rather than Alcor's own delivery numbers. Scored low due to lack of evidence, not confirmed weakness — flagged.", sourceIds:["S13","S14"]},
      compliance:{value:"References GDPR / ISO 27001 / local labor law as governance considerations — not confirmed as Alcor's own certifications", score:2, sourced:false, note:"These frameworks are discussed as things a mature GCC should adopt, not stated as Alcor's own attestations. Treated as unverified.", sourceIds:["S14"]},
      scalability:{value:"Marketed as 'full operational control, compliance, and scalability' — no quantified scale metric found", score:3, sourced:false, note:"Marketing language without a number attached. Neutral estimate.", sourceIds:["S13"]}
    }
  }
];

let weights = {};
CRITERIA.forEach(c => weights[c.key] = c.defaultWeight);

/* ---------- RENDER WEIGHTS ---------- */
function renderWeights(){
  const grid = document.getElementById("weights-grid");
  grid.innerHTML = "";
  CRITERIA.forEach(c => {
    const div = document.createElement("div");
    div.className = "weight-item";
    div.innerHTML = `
      <label>${c.label} <span class="val" id="val-${c.key}">${weights[c.key]}</span></label>
      <input type="range" min="0" max="10" step="1" value="${weights[c.key]}" id="slider-${c.key}">
      <div style="font-size:11px;color:var(--sub);margin-top:4px;">${c.unit}</div>
    `;
    grid.appendChild(div);
  });
  CRITERIA.forEach(c => {
    document.getElementById(`slider-${c.key}`).addEventListener("input", e => {
      weights[c.key] = parseInt(e.target.value, 10);
      document.getElementById(`val-${c.key}`).textContent = weights[c.key];
      renderRanking();
    });
  });
}

document.getElementById("reset-weights").addEventListener("click", () => {
  CRITERIA.forEach(c => weights[c.key] = c.defaultWeight);
  renderWeights();
  renderRanking();
});

/* ---------- RANKING LOGIC ---------- */
function computeResults(){
  const totalWeight = CRITERIA.reduce((s,c) => s + weights[c.key], 0);
  return PROVIDERS.map(p => {
    let weighted = 0;
    CRITERIA.forEach(c => {
      const raw = p.scores[c.key].score; // 1-5, already oriented "higher=better" for all fields including cost/time (we inverted at authoring time)
      weighted += raw * weights[c.key];
    });
    const pct = totalWeight > 0 ? (weighted / (totalWeight * 5)) * 100 : 0;
    return {provider:p, pct};
  }).sort((a,b) => b.pct - a.pct);
}

function renderRanking(){
  const container = document.getElementById("ranking-list");
  const totalWeight = CRITERIA.reduce((s,c) => s + weights[c.key], 0);

  if (totalWeight === 0){
    container.innerHTML = `<div class="empty-state">All weights are at 0 — move at least one slider to see a ranking.</div>`;
    return;
  }

  const results = computeResults();
  container.innerHTML = "";
  results.forEach((r, i) => {
    const row = document.createElement("div");
    row.className = "rank-row" + (i === 0 ? " first" : "");
    row.innerHTML = `
      <div class="medal">${i+1}</div>
      <div>
        <div class="rank-name">${r.provider.name}<small>${r.provider.blurb}</small></div>
        <div class="bar-track"><div class="bar-fill" style="width:${r.pct.toFixed(1)}%"></div></div>
      </div>
      <div class="score-num">${r.pct.toFixed(0)}<small>match score</small></div>
    `;
    container.appendChild(row);
  });
}

/* ---------- DATA TABLE ---------- */
function renderTable(){
  const table = document.getElementById("data-table");
  let thead = "<thead><tr><th>Criterion</th>" + PROVIDERS.map(p => `<th>${p.name}</th>`).join("") + "</tr></thead>";
  let tbody = "<tbody>";
  CRITERIA.forEach(c => {
    tbody += `<tr><td><strong>${c.label}</strong></td>`;
    PROVIDERS.forEach(p => {
      const d = p.scores[c.key];
      const flag = d.sourced
        ? `<span class="flag sourced">sourced</span>`
        : `<span class="flag est">estimate</span>`;
      const cites = d.sourceIds.map(id => `<a class="cite" data-source="${id}" href="#source-${id}">[${id}]</a>`).join(" ");
      tbody += `<td>${d.value} ${flag}<br><span style="color:var(--sub);font-size:11.5px;">${d.note}</span><br>${cites}</td>`;
    });
    tbody += "</tr>";
  });
  tbody += "</tbody>";
  table.innerHTML = thead + tbody;
}

/* ---------- SOURCES PANEL ---------- */
function renderSources(){
  const list = document.getElementById("sources-list");
  list.innerHTML = SOURCES.map(s => `
    <div class="source-item" id="source-${s.id}">
      <span class="source-id">${s.id}</span><a href="${s.url}" target="_blank" rel="noopener">${s.org} — ${s.title}</a>
      <div class="meta">${s.note}</div>
    </div>
  `).join("");
}

/* ---------- METHODOLOGY PANEL ---------- */
function renderMethodology(){
  document.getElementById("methodology-content").innerHTML = `
    <h4>What "sourced" vs. "estimate" means</h4>
    <p>Every data point tagged <em>sourced</em> traces to a specific claim on a named page (see the [S#] citations in the table and the sources panel). Every data point tagged <em>estimate</em> means no public, verifiable figure was found — those cells were assigned a neutral mid-score (typically 3/5) rather than a guessed number, so they don't unfairly help or hurt a provider just because they publish less.</p>

    <h4>Conflicts we had to resolve</h4>
    <div class="conflict-box">
      <strong>"Time to launch" means different things to different vendors.</strong> ANSR and Sansovi both advertise setup in 4–8 weeks, but Sansovi separately states "workspace live in 2–4 weeks" and "contract-to-operational in 90 days" — these are not the same milestone. Wisemonk's headline number (1–2 weeks) refers to the first EOR hire, while its own steady-state GCC timeline is 12–24 weeks. We used each vendor's most prominent "operational GCC" claim for scoring and noted the discrepancy here rather than silently picking the most flattering number for each.
    </div>
    <div class="conflict-box">
      <strong>Cost data is largely unavailable.</strong> Only Wisemonk publishes concrete pricing (EOR fees, entity setup cost). ANSR, Sansovi, and Alcor all require a scoping call for a quote. Rather than inventing comparable figures, all three were scored at a neutral 3/5 on cost with an explicit "not publicly disclosed" flag — treat the cost dimension as the least reliable part of this comparison until you get live quotes.
    </div>
    <div class="conflict-box">
      <strong>Compliance certifications were confirmed for only one provider.</strong> Wisemonk explicitly states SOC 2 Type II and ISO 27001 certified infrastructure. ANSR, Sansovi, and Alcor describe compliance <em>processes</em> (entity registration, GST, labor law adherence) but none of their public pages name a specific third-party certification — so we did not credit them with one.
    </div>

    <h4>Where talent and scalability scores came from</h4>
    <p>These two criteria are inherently harder to benchmark than cost or time, since none of these firms publish independently audited placement or retention data. Scores here combine vendor-reported figures (e.g., Wisemonk's 2,000+ employees placed; Sansovi's 500→1,500 hire scaling plan) with, in ANSR's case, an independent third-party comparison blog's characterization of its positioning — which is opinion, not a verified benchmark, and is flagged as such in the table.</p>

    <h4>What we did not do</h4>
    <p>We did not invent benchmark numbers, satisfaction scores, or attrition rates for any provider. Where a criterion had no public data, the table says so explicitly rather than presenting a synthetic figure as fact.</p>
  `;
}

/* ---------- INIT ---------- */
function init(){
  renderWeights();
  renderRanking();
  

https://github.com/user-attachments/assets/97fa7d08-4ec0-4492-a2d4-c528894bcdf7

<img width="2430" height="1138" alt="Image 19-07-26 at 9 02 AM" src="https://github.com/user-attachments/assets/a959fbd8-0a96-4f2e-8da8-3018e1b9bce2" />
<img width="2308" height="956" alt="Image 19-07-26 at 9 02 AM (1)" src="https://github.com/user-attachments/assets/995be772-0ddc-4ed2-a9db-e0834456cd44" />
<img width="2392" height="1330" alt="Image 19-07-26 at 9 03 AM" src="https://github.com/user-attachments/assets/c119912c-830b-4a05-b5f0-ef3a7a41cf98" />

  renderTable();
  renderSources();
  renderMethodology();
}
init();
</script>

</body>
</html>
https://claude.ai/public/artifacts/7d0e6c8b-69b8-473f-b5b9-2839e4382d45<img width="2294" height="1400" alt="Image 19-07-26 at 9 03 AM (1)" src="https://github.com/user-attachments/assets/e5fe8a98-8450-4859-ad39-6d69c8aede28" />
