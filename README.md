# color-finder-117


<!DOCTYPE html>

<html lang="ja">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1">

<title>Color Finder</title>

<style>

:root {

  --pink: #f3a9c4;

  --pink-light: #fff0f5;

  --yellow: #fff176;

  --ink: #51434a;

  --muted: #9b8991;

  --line: #f1dce5;

}

* { box-sizing: border-box; }

body {

  margin: 0;

  padding: 24px 14px 48px;

  background: #fff8fb;

  color: var(--ink);

  font-family: -apple-system, BlinkMacSystemFont, "Hiragino Kaku Gothic ProN",

    "Noto Sans JP", sans-serif;

}

main {

  max-width: 850px;

  margin: auto;

}

header {

  text-align: center;

  margin: 8px 0 24px;

}

h1 {

  margin: 0;

  color: #d77fa1;

  font-size: 29px;

  letter-spacing: .04em;

}

.subtitle {

  color: var(--muted);

  font-size: 12px;

  margin-top: 7px;

}

.search-box {

  background: white;

  border: 1px solid var(--line);

  border-radius: 20px;

  padding: 17px;

  box-shadow: 0 5px 18px #e8cbd633;

}

label {

  display: block;

  font-weight: 700;

  font-size: 13px;

  margin-bottom: 9px;

}

input {

  width: 100%;

  border: 1px solid #ead5df;

  border-radius: 12px;

  padding: 14px;

  font-size: 17px;

  outline: none;

  color: var(--ink);

  background: #fffafd;

}

input:focus { border-color: var(--pink); }

.buttons {

  display: flex;

  gap: 9px;

  margin-top: 11px;

}

button {

  border: 0;

  border-radius: 12px;

  padding: 12px 20px;

  font-size: 14px;

  font-weight: 700;

  cursor: pointer;

}

#searchBtn {

  flex: 1;

  background: var(--pink);

  color: white;

}

#clearBtn {

  background: #f6edf1;

  color: #927985;

}

.hint {

  font-size: 11px;

  color: var(--muted);

  margin: 9px 2px 0;

}

#results {

  margin: 18px 2px 22px;

  font-size: 13px;

  line-height: 1.8;

}

.result-title {

  font-weight: 700;

  color: #c66f93;

}

.result-list {

  display: flex;

  flex-wrap: wrap;

  gap: 6px;

  margin-top: 7px;

}

.result-chip {

  background: white;

  border: 1px solid #f0c7d8;

  border-radius: 9px;

  padding: 6px 9px;

  font-size: 12px;

}

.palette-list {

  display: grid;

  gap: 13px;

}

.palette {

  background: white;

  border: 1px solid var(--line);

  border-radius: 17px;

  padding: 13px;

  box-shadow: 0 3px 12px #e8cbd622;

}

.palette.match {

  border: 2px solid #e9a0bc;

  background: #fffafd;

}

.palette-head {

  display: flex;

  align-items: center;

  justify-content: space-between;

  margin-bottom: 10px;

}

.palette-name {

  font-weight: 800;

  font-size: 15px;

}

.match-label {

  color: #c66f93;

  background: #fff0f5;

  border-radius: 20px;

  padding: 4px 9px;

  font-size: 10px;

  font-weight: 700;

}

.cells {

  display: grid;

  grid-template-columns: repeat(6, minmax(0, 1fr));

  gap: 5px;

}

.cell {

  min-width: 0;

  text-align: center;

  padding: 10px 2px;

  border-radius: 8px;

  background: #f8f3f5;

  font-size: 13px;

  font-weight: 650;

  border: 1px solid transparent;

}

.cell.hit {

  background: var(--yellow);

  border-color: #e8c83f;

  color: #574600;

  font-weight: 900;

  box-shadow: 0 0 0 2px #fff2a6;

}

@media (max-width: 430px) {

  body { padding: 18px 10px 35px; }

  .cell { font-size: 12px; padding: 10px 1px; }

  .palette { padding: 10px; }

}

</style>

</head>

<body>

<main>

  <header>

    <h1>Color Finder</h1>

    <div class="subtitle">Find your favorite color ♡</div>

  </header>

  <section class="search-box">

    <label for="query">カラー番号を検索</label>

    <input id="query" type="text"

      placeholder="例：E11 A14 P12"

      autocomplete="off">

    <div class="buttons">

      <button id="searchBtn" type="button">検索する ♡</button>

      <button id="clearBtn" type="button">クリア</button>

    </div>

    <p class="hint">複数の番号はスペース・カンマ・改行で区切ってね。</p>

  </section>

  <section id="results" aria-live="polite">

    番号を入力して検索してね。

  </section>

  <section id="palettes" class="palette-list"></section>

</main>

<script>

const paletteData = [

[

"B3","C3","D9","E2","G1","A4",

"B5","C5","D6","E4","G5","A6",

"B8","C8","D7","F5","G7","A7",

"H1","H2","H3","H4","H5","H7"

],

[

"C2","C13","D19","E8","A13","A11",

"C10","C6","D18","E3","A10","G9",

"C11","C7","D21","D13","F13","G13",

"B12","D3","D15","E7","F8","G8"

],

[

"A3","B20","D16","D8","E1","G2",

"B18","B10","D11","D12","E12","G3",

"B14","B19","D2","D20","E5","F10",

"B17","B7","C16","D14","E13","F7"

],

[

"E11","E14","F1","A14","M6","M5",

"E15","F14","F9","F2","G14","M9",

"E9","E6","F12","F3","F11","M12",

"D5","E10","F4","F6","G17","H6"

],

[

"A15","A5","A8","A12","A9","G6",

"A1","B13","B1","B2","B4","B11",

"H12","C1","B16","B6","C15","B15",

"C14","D17","D1","C4","C17","C9"

],

[

"H8","G15","A2","H13","G16","H9",

"H10","M1","G11","G4","M4","H14",

"M10","M2","G12","M13","M7","H11",

"M11","M3","G10","M14","M8","M15"

],

[

"P18","P16","P3","P12","P1","T1",

"P7","P17","P6","P13","P9","P11",

"P4","P5","P15","P14","P2","P12",

"P23","P22","P21","P20","P19","P8"

],

[

"P10","R11","Y2","Y3","Q2","Y4",

"Y5","Y1","R3","R4","R5","R8",

"R9","R2","R1","R10","R6","R7",

"D10","R13","Q5","B9","C12","D4"

],

[

"H17","H18","H19","E16","F16","F17",

"D23","E24","E19","E18","E17","E20",

"B24","A16","A17","A18","F24","F23",

"A24","A22","A21","F21","F22","A19"

],

[

"A26","A25","A20","A23","G18","H21",

"B26","B32","B31","B30","B27","B29",

"C22","C23","C24","B28","C25","C27",

"H15","H20","H23","H22","C28","C21"

],

[

"F15","F19","G20","E21","E22","D26",

"F25","F20","G19","F18","G21","E23",

"D25","D22","D24","C20","B21","B25",

"H16","B23","C18","B22","C19","C26"

]

];

const queryInput = document.getElementById("query");

const palettesEl = document.getElementById("palettes");

const resultsEl = document.getElementById("results");

function getSearchCodes(value) {

  return [...new Set(

    (value.toUpperCase().match(/[A-Z]\d+/g) || [])

  )];

}

function search() {

  const codes = getSearchCodes(queryInput.value);

  const matches = [];

  const sorted = paletteData.map((cells, index) => {

    const found = [];

    cells.forEach((code, cellIndex) => {

      if (codes.includes(code)) {

        found.push({

          code,

          row: Math.floor(cellIndex / 6) + 1,

          col: (cellIndex % 6) + 1

        });

      }

    });

    if (found.length) {

      matches.push({

        palette: index + 1,

        found

      });

    }

    return {

      number: index + 1,

      cells,

      found

    };

  });

  sorted.sort((a, b) => {

    const aMatch = a.found.length > 0;

    const bMatch = b.found.length > 0;

    if (aMatch !== bMatch) return aMatch ? -1 : 1;

    return a.number - b.number;

  });

  renderPalettes(sorted, codes);

  renderResults(codes, matches);

}

function renderResults(codes, matches) {

  if (!codes.length) {

    resultsEl.textContent = "番号を入力して検索してね。";

    return;

  }

  if (!matches.length) {

    resultsEl.innerHTML =

      '<span class="result-title">該当する番号は見つかりませんでした。</span>';

    return;

  }

  let html = '<div class="result-title">検索結果</div>';

  matches.forEach(item => {

    item.found.forEach(place => {

      html += `<div class="result-chip" style="display:inline-block;margin:5px 5px 0 0">

        <b>${escapeHTML(place.code)}</b>：

        パレット ${item.palette} ／ ${place.row}行 ${place.col}列

      </div>`;

    });

  });

  resultsEl.innerHTML = html;

}

function renderPalettes(palettes, codes) {

  palettesEl.innerHTML = palettes.map(palette => {

    const hasMatch = palette.found.length > 0;

    const cellsHTML = palette.cells.map((code, index) => {

      const hit = codes.includes(code);

      return `<div class="cell ${hit ? "hit" : ""}">

        ${escapeHTML(code)}

      </div>`;

    }).join("");

    return `

      <article class="palette ${hasMatch ? "match" : ""}">

        <div class="palette-head">

          <span class="palette-name">Palette ${palette.number}</span>

          ${hasMatch

            ? `<span class="match-label">${palette.found.length}件ヒット ♡</span>`

            : ""}

        </div>

        <div class="cells">${cellsHTML}</div>

      </article>

    `;

  }).join("");

}

function escapeHTML(value) {

  return String(value).replace(/[&<>"']/g, char => ({

    "&": "&amp;",

    "<": "&lt;",

    ">": "&gt;",

    '"': "&quot;",

    "'": "&#39;"

  })[char]);

}

document.getElementById("searchBtn").addEventListener("click", search);

queryInput.addEventListener("keydown", event => {

  if (event.key === "Enter") search();

});

document.getElementById("clearBtn").addEventListener("click", () => {

  queryInput.value = "";

  search();

});

search();

</script>

</body>

</html>
