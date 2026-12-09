---
layout: home
---

{% include quick-links.html %}
{% include table-export.html %}

<style>
  :root {
    --rd-ink: #1b2433;
    --rd-muted: #5b6678;
    --rd-line: #e2e6ed;
    --rd-tint: #f7f9fc;
    --rd-surface: #ffffff;
    --rd-blue: #2b5ca8;
    --rd-amber: #cf7a1a;
    --rd-serif: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif;
  }

  /* Headings */
  .rd-title {
    font-family: var(--rd-serif); font-size: 2rem; font-weight: 600; line-height: 1.2;
    color: var(--rd-ink); margin: 0 0 1.25rem;
  }
  .rd-section {
    font-family: var(--rd-serif); font-size: 1.4rem; font-weight: 600; line-height: 1.2;
    color: var(--rd-ink); margin: 2.75rem 0 1rem;
  }

  /* This year / last year cards */
  .year-cols { display: flex; flex-wrap: wrap; gap: 20px; }
  .year-col {
    flex: 1 1 260px; padding: 20px 24px 22px;
    background: var(--rd-surface); border: 1px solid var(--rd-line); border-radius: 12px;
  }
  .year-col h3 {
    font-family: var(--rd-serif); font-size: 1.25rem; font-weight: 600;
    color: var(--rd-ink); margin: 0 0 16px;
  }
  .stat-row { display: flex; flex-wrap: wrap; gap: 12px 40px; }
  .stat-value {
    font-family: var(--rd-serif); font-size: 2.4rem; font-weight: 600; line-height: 1.1;
    color: var(--rd-ink); font-variant-numeric: lining-nums tabular-nums;
  }
  .stat-label { margin-top: 4px; font-size: 0.875rem; color: var(--rd-muted); }

  /* Charts */
  .chart-grid { display: flex; flex-wrap: wrap; gap: 20px; }
  .chart-card {
    flex: 1 1 300px; min-width: 0; padding: 18px 16px 8px;
    background: var(--rd-surface); border: 1px solid var(--rd-line); border-radius: 12px;
  }
  .chart-title { font-size: 1rem; font-weight: 600; color: var(--rd-ink); margin: 0 0 4px 8px; }
  .pie { width: 100%; height: 300px; }
  .pie.empty {
    display: flex; align-items: center; justify-content: center; height: auto;
    padding: 56px 0; color: var(--rd-muted); font-size: 0.95rem;
  }

  /* All years table */
  .table-wrap {
    background: var(--rd-surface); border: 1px solid var(--rd-line);
    border-radius: 12px; overflow-x: auto;
  }
  #prev-table {
    width: 100%; margin: 0; border: 0; border-collapse: collapse;
    font-variant-numeric: tabular-nums;
  }
  #prev-table tr { background: transparent; }
  #prev-table th, #prev-table td {
    padding: 12px 20px; border: 0; border-bottom: 1px solid var(--rd-line);
    background: transparent; text-align: left;
  }
  #prev-table th { background: var(--rd-tint); font-size: 0.85rem; font-weight: 600; color: var(--rd-muted); }
  #prev-table th:not(:first-child), #prev-table td:not(:first-child) { text-align: right; }
  #prev-table tbody tr:last-child td { border-bottom: 0; }
  #prev-table tbody tr:hover td { background: var(--rd-tint); }
  #prev-table tr.is-current td { background: #eef4fb; font-weight: 600; }
  #prev-table tr.is-current:hover td { background: #e6eff9; }
</style>
<script src="https://cdn.jsdelivr.net/npm/plotly.js-dist-min@2.35.2/plotly.min.js"></script>

<h1 class="rd-title" id="cur-heading">Reading This Year vs Last Year</h1>
<div class="year-cols">
  {% assign cols = "cur,prev" | split: "," %}
  {% for c in cols %}
  <div class="year-col">
    <h3 id="{{ c }}-label">Loading...</h3>
    <div class="stat-row">
      <div class="stat">
        <div class="stat-value" id="{{ c }}-books">Loading...</div>
        <div class="stat-label">Books read</div>
      </div>
      <div class="stat">
        <div class="stat-value" id="{{ c }}-pages">Loading...</div>
        <div class="stat-label">Pages read</div>
      </div>
    </div>
  </div>
  {% endfor %}
</div>

<h2 class="rd-section" id="genre-heading">Genre Stats</h2>
<div class="chart-grid">
  <div class="chart-card">
    <h3 class="chart-title">Comic/manga vs chapter books</h3>
    <div class="pie" id="cur-pie-format"></div>
  </div>
  <div class="chart-card">
    <h3 class="chart-title">Fiction vs nonfiction</h3>
    <div class="pie" id="cur-pie-fiction"></div>
  </div>
</div>
<script>
  (function () {
    const fmt = v => v.toLocaleString();
    // Minimal CSV parser that handles quoted fields containing commas.
    function parseCSV(text) {
      const rows = [];
      let row = [], field = "", inQuotes = false;
      for (let i = 0; i < text.length; i++) {
        const c = text[i];
        if (inQuotes) {
          if (c === '"' && text[i + 1] === '"') { field += '"'; i++; }
          else if (c === '"') inQuotes = false;
          else field += c;
        } else if (c === '"') inQuotes = true;
        else if (c === ",") { row.push(field); field = ""; }
        else if (c === "\n" || c === "\r") {
          if (c === "\r" && text[i + 1] === "\n") i++;
          row.push(field); field = "";
          rows.push(row); row = [];
        } else field += c;
      }
      if (field !== "" || row.length) { row.push(field); rows.push(row); }
      return rows;
    }

    const INK = "#1b2433", MUTED = "#5b6678", BLUE = "#2b5ca8", AMBER = "#cf7a1a";
    const SERIF = '"Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif';

    const year = new Date().getFullYear();
    document.getElementById("genre-heading").textContent = year + " Genre Stats";
    const url = "{{ '/data/Raw Book Data.csv' | relative_url }}".replace(/ /g, "%20");
    fetch(url).then(res => {
      if (!res.ok) throw new Error("could not load book data");
      return res.text();
    }).then(text => {
      const rows = parseCSV(text);
      const header = rows[0].map(h => h.trim());
      const fi = header.indexOf("Date Finished"), pi = header.indexOf("Page Count");
      if (fi < 0 || pi < 0) throw new Error("missing Date Finished or Page Count column");
      const fiI = header.indexOf("Fiction vs Nonfiction"), fmI = header.indexOf("Comic/Manga vs Chapter Books");
      const byYear = {};
      rows.slice(1).forEach(r => {
        const m = (r[fi] || "").trim().match(/^(\d{1,2})\/(\d{1,2})\/(\d{2}|\d{4})$/);
        if (!m) return;
        const y = m[3].length === 2 ? 2000 + Number(m[3]) : Number(m[3]);
        const s = byYear[y] = byYear[y] || { books: 0, pages: 0, F: 0, NF: 0, CM: 0, CB: 0 };
        s.books++;
        s.pages += parseInt((r[pi] || "").replace(/,/g, ""), 10) || 0;
        const f = (r[fiI] || "").trim().toUpperCase(), c = (r[fmI] || "").trim().toUpperCase();
        if (f === "F" || f === "NF") s[f]++;
        if (c === "CM" || c === "CB") s[c]++;
      });

      // Donut chart with the total in the middle; counts appear in the legend.
      function pie(id, names, values) {
        const total = values.reduce((a, b) => a + b, 0);
        const sans = getComputedStyle(document.body).fontFamily;
        const centered = { xref: "paper", yref: "paper", x: 0.5, showarrow: false };
        Plotly.newPlot(id, [{
          type: "pie", hole: 0.6, sort: false, direction: "clockwise",
          labels: names.map((n, i) => n + " (" + values[i] + ")"), values,
          textinfo: "percent", textposition: "inside",
          textfont: { family: sans, size: 13, color: "#ffffff" },
          marker: { colors: [BLUE, AMBER], line: { color: "#ffffff", width: 3 } },
          hovertemplate: "%{label}<br>%{percent}<extra></extra>"
        }], {
          margin: { t: 8, r: 8, b: 44, l: 8 },
          showlegend: true,
          legend: { orientation: "h", x: 0.5, xanchor: "center", y: -0.02, yanchor: "top", font: { size: 13 } },
          annotations: [
            Object.assign({ text: String(total), y: 0.54, font: { family: SERIF, size: 30, color: INK } }, centered),
            Object.assign({ text: "books", y: 0.43, font: { family: sans, size: 13, color: MUTED } }, centered)
          ],
          paper_bgcolor: "rgba(0,0,0,0)", plot_bgcolor: "rgba(0,0,0,0)",
          font: { family: sans, color: INK },
          hoverlabel: { bgcolor: INK, bordercolor: INK, font: { family: sans, color: "#ffffff" } }
        }, { displaylogo: false, displayModeBar: false, responsive: true });
      }

      function showYear(prefix, y) {
        const s = byYear[y] || { books: 0, pages: 0, F: 0, NF: 0, CM: 0, CB: 0 };
        document.getElementById(prefix + "-label").textContent = y;
        document.getElementById(prefix + "-books").textContent = fmt(s.books);
        document.getElementById(prefix + "-pages").textContent = fmt(s.pages);
        if (prefix !== "cur") return;
        if (s.books) {
          pie("cur-pie-format", ["Comic/manga", "Chapter books"], [s.CM, s.CB]);
          pie("cur-pie-fiction", ["Fiction", "Nonfiction"], [s.F, s.NF]);
        } else {
          ["cur-pie-format", "cur-pie-fiction"].forEach(id => {
            const el = document.getElementById(id);
            el.classList.add("empty");
            el.textContent = "No books finished in " + y + " yet.";
          });
        }
      }
      showYear("cur", year);
      showYear("prev", year - 1);

      const body = document.querySelector("#prev-table tbody");
      Object.keys(byYear).map(Number).sort((a, b) => b - a).forEach(y => {
        body.insertAdjacentHTML("beforeend", "<tr" + (y === year ? " class='is-current'" : "") + "><td>" + y + "</td><td>" + fmt(byYear[y].books) + "</td><td>" + fmt(byYear[y].pages) + "</td></tr>");
      });
      if (!body.children.length) {
        body.insertAdjacentHTML("beforeend", "<tr><td colspan='3'>No years yet.</td></tr>");
      }
    }).catch(err => {
      document.getElementById("cur-books").textContent = "Failed to load data: " + err.message;
      ["cur-pages", "prev-books", "prev-pages"].forEach(id => { document.getElementById(id).textContent = ""; });
    });
  })();
</script>

<h2 class="rd-section">All years</h2>
<div class="table-wrap">
  <table id="prev-table">
    <thead><tr><th>Year</th><th>Books read</th><th>Pages read</th></tr></thead>
    <tbody></tbody>
  </table>
</div>