<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Rekap Harian - Martingale</title>
  <style>
    :root{font-family:system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial;}
    body{background:#fff;color:#111;margin:20px;font-size:14px}
    .container{max-width:980px;margin:0 auto}
    header{display:flex;gap:12px;align-items:center;margin-bottom:14px}
    select,input,button{font-size:14px;padding:6px 8px}
    .controls{display:flex;gap:8px;align-items:center}
    table{width:100%;border-collapse:collapse;margin-top:10px}
    th,td{border:1px solid #ddd;padding:8px;text-align:center}
    th{background:#f9f9f9;font-weight:600}
    .small{font-size:13px}
    .muted{color:#666}
    .actions{display:flex;gap:8px}
    .right{margin-left:auto}
    .note-input{width:100%}
    .num{min-width:80px}
    .wide{min-width:130px}
    .footer-note{margin-top:10px;color:#555}
    button{cursor:pointer}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div>
        <label for="market">Pasaran</label>
        <select id="market"></select>
      </div>
      <div class="muted small" id="tanggal"></div>
      <div class="right actions">
        <button id="saveBtn">Simpan</button>
        <button id="resetBtn">Reset Pasaran</button>
      </div>
    </header>

    <main>
      <table id="rekapTable">
        <thead>
          <tr>
            <th>Baris</th>
            <th>Catatan</th>
            <th>Stake Saat Ini</th>
            <th>Action (WIN/LOSE)</th>
            <th>Stake Selanjutnya</th>
            <th>Total Modal</th>
            <th>Total Menang</th>
          </tr>
        </thead>
        <tbody></tbody>
      </table>

      <div class="footer-note small muted">
        Catatan: stake awal setiap baris otomatis 600. Kamu memasang 10 angka per baris.
        Modal per lose = stake × 10. Payout = stake × 98.
      </div>
    </main>
  </div>

<script>
(function(){
  // Pasaran
  const MARKETS = ['CAMBODIA','SYDNEY','SINGAPORE','TAIWAN','HONGKONG'];

  // Martingale list (as provided)
  const MARTI = [600,700,700,800,900,1000,1100,1200,1400,1500,1700,1900,2100,2300,2600,2900,3200,3600,4000,4400,4900,5400,6000,6700,7400,8300,9200,10200,11300,12600];
  const LAST_INDEX = MARTI.length - 1;

  // DOM
  const marketEl = document.getElementById('market');
  const tanggalEl = document.getElementById('tanggal');
  const tbody = document.querySelector('#rekapTable tbody');
  const saveBtn = document.getElementById('saveBtn');
  const resetBtn = document.getElementById('resetBtn');

  // default state template for 5 rows
  function makeEmptyRows(){
    return Array.from({length:5}).map(()=>({
      note:'',
      index:0, // martingale index
      totalModal:0,
      totalWin:0
    }));
  }

  // storage key
  const LS_KEY = 'rekap_martingale_v1';

  // load or init full data object
  function loadAll(){
    try{
      const raw = localStorage.getItem(LS_KEY);
      if(!raw) return initAll();
      const obj = JSON.parse(raw);
      // ensure all markets exist
      MARKETS.forEach(m=>{ if(!obj[m]) obj[m] = makeEmptyRows(); });
      return obj;
    }catch(e){
      return initAll();
    }
  }
  function initAll(){
    const obj = {};
    MARKETS.forEach(m=> obj[m] = makeEmptyRows());
    localStorage.setItem(LS_KEY, JSON.stringify(obj));
    return obj;
  }

  let data = loadAll();
  let currentMarket = MARKETS[0];

  // populate market select
  function populateMarkets(){
    marketEl.innerHTML = MARKETS.map(m=>`<option value="${m}">${m}</option>`).join('');
    marketEl.value = currentMarket;
  }

  // render date
  function renderDate(){
    const d = new Date();
    const yyyy = d.getFullYear();
    const mm = String(d.getMonth()+1).padStart(2,'0');
    const dd = String(d.getDate()).padStart(2,'0');
    tanggalEl.textContent = `${yyyy}-${mm}-${dd}`;
  }

  // format number with thousand separator
  function fmt(n){ return Number(n).toLocaleString('id-ID'); }

  // render table for current market
  function renderTable(){
    const rows = data[currentMarket];
    tbody.innerHTML = rows.map((r,i)=>{
      const stakeNow = MARTI[r.index];
      const nextIndex = (r.index < LAST_INDEX) ? r.index + 1 : LAST_INDEX;
      const stakeNext = MARTI[nextIndex];
      return `
        <tr data-row="${i}">
          <td>${i+1}</td>
          <td><input class="note-input" data-field="note" value="${escapeHtml(r.note)}"></td>
          <td class="num">${fmt(stakeNow)}</td>
          <td>
            <select data-action>
              <option value="">Pilih</option>
              <option value="WIN">WIN</option>
              <option value="LOSE">LOSE</option>
            </select>
          </td>
          <td class="num wide">${fmt(stakeNext)}</td>
          <td class="num">${fmt(r.totalModal)}</td>
          <td class="num">${fmt(r.totalWin)}</td>
        </tr>
      `;
    }).join('');

    // attach listeners
    tbody.querySelectorAll('input[data-field]').forEach(inp=>{
      inp.addEventListener('input', onNoteChange);
    });
    tbody.querySelectorAll('select[data-action]').forEach(sel=>{
      sel.addEventListener('change', onAction);
    });
  }

  function escapeHtml(str){ return (str+'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;').replace(/'/g,'&#039;'); }

  // note input handler
  function onNoteChange(e){
    const tr = e.target.closest('tr');
    const idx = Number(tr.dataset.row);
    data[currentMarket][idx].note = e.target.value;
    // auto-save in-memory (not to LS until user clicks save)
  }

  // action handler (WIN/LOSE)
  function onAction(e){
    const val = e.target.value;
    if(!val) return;
    const tr = e.target.closest('tr');
    const idx = Number(tr.dataset.row);
    const row = data[currentMarket][idx];
    const stakeNow = MARTI[row.index];

    if(val === 'WIN'){
      // add win amount (stake * 98)
      const win = stakeNow * 98;
      row.totalWin += win;
      row.index = 0; // reset
    } else if(val === 'LOSE'){
      // add modal (stake * 10)
      const modal = stakeNow * 10;
      row.totalModal += modal;
      // advance index but cap at last
      row.index = Math.min(row.index + 1, LAST_INDEX);
    }

    // after action, reset the select to default (so user can choose again next step)
    // but do it after small delay to allow user to see selection (instant is fine)
    e.target.value = '';
    renderTable();
  }

  // save to localStorage
  function saveAll(){
    localStorage.setItem(LS_KEY, JSON.stringify(data));
    alert('Data pasaran ' + currentMarket + ' tersimpan.');
  }

  // reset market
  function resetMarket(){
    if(!confirm('Reset data pasaran ' + currentMarket + ' ?')) return;
    data[currentMarket] = makeEmptyRows();
    renderTable();
    // persist reset immediately
    localStorage.setItem(LS_KEY, JSON.stringify(data));
  }

  // market change
  marketEl.addEventListener('change', ()=>{
    currentMarket = marketEl.value;
    renderTable();
  });

  saveBtn.addEventListener('click', saveAll);
  resetBtn.addEventListener('click', resetMarket);

  // init
  populateMarkets();
  renderDate();
  renderTable();
})();
</script>
</body>
</html>
