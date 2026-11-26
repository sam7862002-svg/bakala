<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <meta name="theme-color" content="#0f172a">
  <meta name="mobile-web-app-capable" content="yes">
  <title>Mobile Tag Printer</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background: #0f172a; color: #f8fafc; padding: 12px; padding-bottom: 60px; }
    .container { max-width: 600px; margin: 0 auto; }

    .top-bar {
      display: flex; justify-content: space-between; align-items: center; gap: 8px;
      background: #1e293b; border: 1px solid #334155; border-radius: 12px;
      padding: 10px 14px; margin-bottom: 12px;
    }
    .top-bar h2 { font-size: 16px; font-weight: 800; color: #38bdf8; }
    .top-actions { display: flex; gap: 6px; }
    .btn-sm {
      background: #334155; color: #fff; border: 1px solid #475569;
      padding: 7px 11px; border-radius: 8px; font-size: 12px; font-weight: 700;
      cursor: pointer; text-decoration: none; display: inline-flex; align-items: center; gap: 4px;
    }
    .btn-sm.stk-link { background: #0d9488; border-color: #2dd4bf; }

    .card {
      background: #1e293b; border: 1px solid #334155; border-radius: 12px;
      padding: 14px; margin-bottom: 12px; box-shadow: 0 6px 16px rgba(0,0,0,0.35);
    }
    .card-hdr {
      display: flex; justify-content: space-between; align-items: center;
      font-size: 13px; font-weight: 800; color: #38bdf8; margin-bottom: 10px;
    }

    .search-row { display: grid; grid-template-columns: 1fr auto; gap: 8px; position: relative; }
    .inp {
      width: 100%; background: #0f172a; border: 1.5px solid #38bdf8; color: #fff;
      padding: 11px 12px; border-radius: 9px; font-size: 14px; font-weight: 700;
    }
    .inp:focus { outline: none; box-shadow: 0 0 0 3px rgba(56,189,248,0.25); }

    .btn-cam {
      background: #059669; color: #fff; border: none; padding: 11px 14px;
      border-radius: 9px; font-size: 13px; font-weight: 800; cursor: pointer; white-space: nowrap;
    }

    .suggestions {
      position: absolute; top: 100%; left: 0; right: 0; background: #0f172a;
      border: 1.5px solid #38bdf8; border-radius: 9px; max-height: 250px;
      overflow-y: auto; z-index: 120; display: none; margin-top: 4px;
      box-shadow: 0 12px 24px rgba(0,0,0,0.6);
    }
    .sug-item {
      padding: 10px 12px; border-bottom: 1px solid #1e293b; cursor: pointer;
      display: flex; justify-content: space-between; align-items: center; font-size: 13px;
    }
    .sug-item:hover { background: #1e293b; color: #38bdf8; }

    #scannerWrapper {
      display: none; position: relative; width: 100%; border-radius: 10px;
      overflow: hidden; border: 2px solid #38bdf8; background: #000; margin-top: 10px;
    }
    #scannerVideo { width: 100%; height: 230px; object-fit: cover; display: block; }
    .laser {
      position: absolute; left: 8%; right: 8%; height: 2.5px; background: #ef4444;
      box-shadow: 0 0 10px #ef4444; animation: moveLaser 1.6s infinite ease-in-out;
    }
    @keyframes moveLaser { 0% { top: 18%; } 50% { top: 82%; } 100% { top: 18%; } }

    .tabs { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; margin-bottom: 12px; }
    .tab-btn {
      background: #0f172a; border: 1.5px solid #475569; color: #cbd5e1;
      border-radius: 8px; padding: 9px 6px; font-size: 11.5px; font-weight: 800; cursor: pointer;
    }
    .tab-btn.active { background: #0284c7; border-color: #38bdf8; color: #fff; }

    .field { margin-bottom: 10px; }
    .field label {
      display: flex; justify-content: space-between; align-items: center;
      font-size: 11.5px; color: #94a3b8; font-weight: 700; margin-bottom: 4px;
    }
    .ar-badge {
      background: #064e3b; color: #34d399; border: 1px solid #10b981;
      padding: 1px 7px; border-radius: 5px; font-size: 10.5px; cursor: pointer;
    }
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }

    .preview-wrap {
      background: #cbd5e1; border-radius: 10px; padding: 14px; margin: 12px 0;
      display: flex; align-items: center; justify-content: center; min-height: 155px;
    }
    .preview-card {
      background: #fff; color: #000; border: 1.5px solid #000; border-radius: 6px;
      padding: 9px 11px; width: 100%; max-width: 270px; text-align: center;
      box-shadow: 0 6px 16px rgba(0,0,0,0.25);
    }

    .btn-row { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
    .btn-save {
      background: #0284c7; color: #fff; border: none; padding: 12px;
      border-radius: 9px; font-size: 13.5px; font-weight: 800; cursor: pointer;
    }
    .btn-print {
      background: #16a34a; color: #fff; border: none; padding: 12px;
      border-radius: 9px; font-size: 13.5px; font-weight: 800; cursor: pointer;
    }

    #toast {
      position: fixed; top: 16px; left: 50%; transform: translateX(-50%);
      padding: 9px 18px; border-radius: 999px; font-weight: 800; font-size: 13px;
      z-index: 9999; display: none; box-shadow: 0 8px 20px rgba(0,0,0,0.5);
    }
  </style>
</head>
<body>
  <div id="toast"></div>
  <div class="container">
    <div class="top-bar">
      <h2>🏷️ Mobile Tag Printer</h2>
      <div class="top-actions">
        <a href="stock_take_mobile.html" class="btn-sm stk-link">📊 Stock Take</a>
        <button type="button" class="btn-sm" onclick="loadProducts(true)">🔄 Sync</button>
        <button type="button" class="btn-sm" onclick="configureServerPrompt()">⚙️ IP</button>
      </div>
    </div>

    <div class="card">
      <div class="card-hdr">
        <span>🔍 Scan or Search Item</span>
        <span id="connBadge" style="font-size:11px; color:#f59e0b;">⏳ Connecting...</span>
      </div>
      <div class="search-row">
        <input type="text" id="searchInput" class="inp" placeholder="Scan Barcode / PLU / Name..." oninput="handleSearch(this.value)" onkeydown="handleSearchKey(event)">
        <button type="button" class="btn-cam" id="btnCam" onclick="toggleScanner()">📷 Scan</button>
        <input type="file" id="imgFileInput" accept="image/*" capture="environment" style="display:none;" onchange="handleImageScan(this)">
        <div id="suggestions" class="suggestions"></div>
      </div>
      <div id="scannerWrapper">
        <video id="scannerVideo" playsinline autoplay muted></video>
        <div class="laser"></div>
      </div>
    </div>

    <div class="card">
      <div class="tabs">
        <button type="button" class="tab-btn active" id="tab_shelf_tag" onclick="selectTemplate('shelf_tag')">1. Shelf Tag (1.5x3 in)</button>
        <button type="button" class="tab-btn" id="tab_barcode_1x2" onclick="selectTemplate('barcode_1x2')">2. Barcode (1x2 in)</button>
        <button type="button" class="tab-btn" id="tab_offer_label" onclick="selectTemplate('offer_label')">3. Offer (3x5 in)</button>
      </div>

      <div class="field">
        <label><span>Name (English) / الاسم بالإنجليزي</span></label>
        <input type="text" id="tagNameEn" class="inp" style="text-transform:uppercase;" oninput="this.value=this.value.toUpperCase(); renderPreview();">
      </div>

      <div class="field">
        <label>
          <span>Name (Arabic) / الاسم بالعربي</span>
          <span class="ar-badge" id="arBtn" onclick="toggleAutoArabic()">⌨️ Auto AR ON</span>
        </label>
        <input type="text" id="tagNameAr" class="inp" style="direction:rtl;" placeholder="اكتب بالعربية..." oninput="renderPreview();">
      </div>

      <div class="field" id="offerBannerField" style="display:none;">
        <label><span>Offer Banner / عنوان العرض</span></label>
        <input type="text" id="tagOfferHeader" class="inp" style="direction:rtl;" value="عرض خاص" oninput="renderPreview();">
      </div>

      <div class="grid-2">
        <div class="field">
          <label><span>Price (SAR) / السعر</span></label>
          <input type="number" step="0.01" id="tagPrice" class="inp" style="color:#4ade80;" onclick="this.select()" onfocus="this.select()" oninput="renderPreview();">
        </div>
        <div class="field">
          <label><span>Copies / العدد</span></label>
          <input type="number" min="1" max="50" id="tagCopies" class="inp" value="1" onclick="this.select()" onfocus="this.select()">
        </div>
      </div>

      <div class="preview-wrap">
        <div class="preview-card" id="previewBox"></div>
      </div>

      <div class="btn-row">
        <button type="button" class="btn-save" onclick="saveItemChangesOnly()">💾 Save Edits</button>
        <button type="button" class="btn-print" onclick="printTagNow()">🖨️ Print Tag (Wi-Fi)</button>
      </div>
    </div>
  </div>

  <script>
    const AR_MAP = {
      'q':'ض','w':'ص','e':'ث','r':'ق','t':'ف','y':'غ','u':'ع','i':'ه','o':'خ','p':'ح','[':'ج',']':'د',
      'a':'ش','s':'س','d':'ي','f':'ب','g':'ل','h':'ا','j':'ت','k':'ن','l':'م',';':'ك','\'':'ط',
      'z':'ئ','x':'ء','c':'ؤ','v':'ر','b':'لا','n':'ى','m':'ة',',':'و','.':'ز','/':'ظ','`':'ذ'
    };

    let autoArabicOn = true;

    function toggleAutoArabic() {
      autoArabicOn = !autoArabicOn;
      const b = document.getElementById('arBtn');
      b.innerText = autoArabicOn ? '⌨️ Auto AR ON' : '⌨️ Auto AR OFF';
      b.style.background = autoArabicOn ? '#064e3b' : '#334155';
      b.style.color = autoArabicOn ? '#34d399' : '#cbd5e1';
      b.style.borderColor = autoArabicOn ? '#10b981' : '#475569';
    }

    function attachAutoArabic(el) {
      if (!el) return;
      el.addEventListener('keydown', (e) => {
        if (!autoArabicOn || e.ctrlKey || e.altKey || e.metaKey) return;
        const ch = AR_MAP[e.key] || AR_MAP[(e.key || '').toLowerCase()];
        if (ch) {
          e.preventDefault();
          const s = el.selectionStart ?? el.value.length;
          const end = el.selectionEnd ?? el.value.length;
          el.value = el.value.slice(0, s) + ch + el.value.slice(end);
          el.selectionStart = el.selectionEnd = s + ch.length;
          el.dispatchEvent(new Event('input', { bubbles: true }));
        }
      });
    }

    let productsList = [];
    let currentProd = null;
    let activeTpl = 'shelf_tag';
    let matches = [];
    let stream = null;
    let detector = null;
    let rafId = null;

    function getServerConfig() {
      const defIp = (window.location.hostname && window.location.hostname !== 'localhost' && window.location.hostname !== '127.0.0.1')
        ? window.location.hostname : '192.168.100.141';
      return {
        ip: localStorage.getItem('pos_mobile_server_ip') || defIp,
        port: localStorage.getItem('pos_mobile_server_port') || '6060'
      };
    }

    function getApiBase() {
      const cfg = getServerConfig();
      if (window.location.protocol.startsWith('http') && window.location.hostname === cfg.ip && window.location.port === cfg.port) return '';
      return `http://${cfg.ip}:${cfg.port}`;
    }

    function configureServerPrompt() {
      const cfg = getServerConfig();
      const ip = prompt('Server IP:', cfg.ip);
      if (ip === null) return;
      const port = prompt('Server Port:', cfg.port) || '6060';
      if (ip.trim()) localStorage.setItem('pos_mobile_server_ip', ip.trim());
      localStorage.setItem('pos_mobile_server_port', port.trim());
      loadProducts(true);
    }

    function showToast(msg, isErr = false) {
      const t = document.getElementById('toast');
      t.style.background = isErr ? '#dc2626' : '#16a34a';
      t.style.color = '#fff';
      t.innerText = msg;
      t.style.display = 'block';
      setTimeout(() => { t.style.display = 'none'; }, 1600);
    }

    async function loadProducts(toast = false) {
      const badge = document.getElementById('connBadge');
      try {
        const res = await fetch(`${getApiBase()}/api/products`);
        if (!res.ok) throw new Error('HTTP ' + res.status);
        const json = await res.json();
        productsList = Array.isArray(json) ? json : (json.data || []);
        localStorage.setItem('mobile_cached_products', JSON.stringify(productsList));
        badge.innerText = `🟢 Connected (${productsList.length})`;
        badge.style.color = '#4ade80';
        if (toast) showToast('✅ Synced with PC Server');
      } catch (e) {
        try {
          const cached = JSON.parse(localStorage.getItem('mobile_cached_products') || '[]');
          if (Array.isArray(cached) && cached.length) productsList = cached;
        } catch (_) {}
        badge.innerText = '🔴 Offline Cache';
        badge.style.color = '#f87171';
      }
    }

    function loadProductIntoForm(p) {
      currentProd = p;
      localStorage.setItem('mobile_last_tag_item', JSON.stringify(p));
      document.getElementById('tagNameEn').value = (p.name_en || '').toUpperCase();
      document.getElementById('tagNameAr').value = p.name_ar || '';
      document.getElementById('tagPrice').value = Number(p.selling_price || 0).toFixed(2);
      document.getElementById('tagCopies').value = '1';
      document.getElementById('tagOfferHeader').value = localStorage.getItem('mobile_tag_offer_banner') || 'عرض خاص';
      renderPreview();
    }

    function selectTemplate(tpl) {
      activeTpl = tpl;
      ['shelf_tag', 'barcode_1x2', 'offer_label'].forEach(k => {
        document.getElementById('tab_' + k).classList.toggle('active', k === tpl);
      });
      document.getElementById('offerBannerField').style.display = tpl === 'offer_label' ? 'block' : 'none';
      renderPreview();
    }

    function renderPreview() {
      const p = currentProd || {};
      const en = (document.getElementById('tagNameEn').value || '').trim().toUpperCase();
      const ar = (document.getElementById('tagNameAr').value || '').trim();
      const price = parseFloat(document.getElementById('tagPrice').value || 0) || 0;
      const banner = (document.getElementById('tagOfferHeader').value || 'عرض خاص').trim();
      const box = document.getElementById('previewBox');

      if (activeTpl === 'shelf_tag') {
        box.innerHTML = `
          <div style="display:flex; justify-content:space-between; border-bottom:1px solid #000; padding-bottom:4px; text-align:left;">
            <div>
              <div style="font-size:12px; font-weight:900;">${en || 'ITEM NAME'}</div>
              <div style="font-size:11px; font-weight:700; direction:rtl; text-align:right;">${ar}</div>
            </div>
            <div style="font-size:9px; font-weight:bold; text-align:right;">UNIT: ${p.unit || 'PCS'}<br>PLU: ${p.item_code || '--'}</div>
          </div>
          <div style="display:flex; justify-content:space-between; align-items:center; padding:6px 0;">
            <div><span style="font-size:11px; font-weight:900;">SAR</span> <span style="font-size:24px; font-weight:900;">${price.toFixed(2)}</span></div>
            <div style="font-size:8px; font-weight:900; border:1px solid #000; padding:2px 4px;">INCL. 15% VAT<br>شامل الضريبة</div>
          </div>
          <div style="border-top:1px dashed #000; padding-top:4px; font-size:9px; font-weight:bold;">BARCODE: ${p.barcode1 || p.item_code || '00000000'}</div>
        `;
      } else if (activeTpl === 'barcode_1x2') {
        box.innerHTML = `
          <div style="font-size:9.5px; font-weight:800; border-bottom:1px dashed #000; padding-bottom:2px;">BARCODE LABEL (1x2)</div>
          <div style="font-size:11.5px; font-weight:900; margin-top:4px;">${en || 'ITEM NAME'}</div>
          ${ar ? `<div style="font-size:10.5px; font-weight:700; direction:rtl;">${ar}</div>` : ''}
          <div style="margin:6px 0; font-family:monospace; letter-spacing:2px; font-size:12px; border:1px solid #000; padding:4px;">|||| |||| ||||<br>${p.barcode1 || p.item_code || '00000000'}</div>
          <div style="display:flex; justify-content:space-between; border-top:1px solid #000; padding-top:3px; font-weight:900; font-size:13px;">
            <span style="font-size:10px;">PLU: ${p.item_code || '--'}</span>
            <span>SAR ${price.toFixed(2)}</span>
          </div>
        `;
      } else {
        const cleanPrice = price % 1 === 0 ? price.toFixed(0) : price.toFixed(2);
        box.innerHTML = `
          <div style="background:#000; color:#fff; font-size:16px; font-weight:900; padding:3px 16px; border-radius:5px; display:inline-block; direction:rtl; margin-bottom:6px;">${banner}</div>
          ${ar ? `<div style="font-size:13px; font-weight:800; direction:rtl;">${ar}</div>` : ''}
          <div style="font-size:12px; font-weight:800; margin:2px 0;">${en}</div>
          <div style="border-top:1.5px dashed #000; margin-top:6px; padding-top:4px; font-size:20px; font-weight:900;">${cleanPrice} SAR</div>
        `;
      }
    }

    async function persistChanges() {
      const en = (document.getElementById('tagNameEn').value || '').trim().toUpperCase();
      const ar = (document.getElementById('tagNameAr').value || '').trim();
      const price = parseFloat(document.getElementById('tagPrice').value);
      const sell = (!isNaN(price) && price >= 0) ? price : (currentProd ? (parseFloat(currentProd.selling_price) || 0) : 0);
      const banner = (document.getElementById('tagOfferHeader').value || 'عرض خاص').trim();
      localStorage.setItem('mobile_tag_offer_banner', banner);

      if (currentProd) {
        const updated = {
          ...currentProd,
          name_en: en || currentProd.name_en || ar,
          name_ar: ar || currentProd.name_ar || en,
          selling_price: sell
        };
        currentProd = updated;
        localStorage.setItem('mobile_last_tag_item', JSON.stringify(updated));
        const idx = productsList.findIndex(x => x.id === updated.id);
        if (idx >= 0) productsList[idx] = updated;
        localStorage.setItem('mobile_cached_products', JSON.stringify(productsList));

        if (updated.id) {
          try {
            await fetch(`${getApiBase()}/api/products/${updated.id}`, {
              method: 'PUT',
              headers: { 'Content-Type': 'application/json' },
              body: JSON.stringify(updated)
            });
          } catch (_) {}
        }
      }

      return {
        id: (currentProd && currentProd.id) ? String(currentProd.id) : '',
        barcode: (currentProd && (currentProd.barcode1 || currentProd.item_code)) || '',
        name_en: en || (currentProd && currentProd.name_en) || '',
        name_ar: ar || (currentProd && currentProd.name_ar) || '',
        price: sell.toFixed(2),
        banner
      };
    }

    async function saveItemChangesOnly() {
      await persistChanges();
      showToast('✅ മാറ്റങ്ങൾ സേവ് ചെയ്തു');
    }

    async function printTagNow() {
      const saved = await persistChanges();
      const copies = Math.min(50, Math.max(1, parseInt(document.getElementById('tagCopies').value || '1', 10)));
      const apiPrefix = getApiBase() || window.location.origin;

      const qs = new URLSearchParams();
      if (saved.id) qs.set('id', saved.id);
      qs.set('barcode', saved.barcode);
      qs.set('name_en', saved.name_en);
      qs.set('name_ar', saved.name_ar);
      qs.set('price', saved.price);
      qs.set('copies', String(copies));
      qs.set('autoprint', '1');

      let url = '';
      if (activeTpl === 'shelf_tag') {
        url = `${apiPrefix}/templates/shelf_tag_1_5x3.html?${qs.toString()}`;
      } else if (activeTpl === 'barcode_1x2') {
        url = `${apiPrefix}/templates/barcode_label_1x2.html?${qs.toString()}`;
      } else {
        qs.set('header', saved.banner || 'عرض خاص');
        url = `${apiPrefix}/templates/special_offer_label.html?${qs.toString()}`;
      }

      const win = window.open(url, '_blank');
      if (win) {
        setTimeout(() => { try { win.focus(); win.print(); } catch (_) {} }, 900);
      } else {
        window.location.href = url;
      }
    }

    function handleSearch(q) {
      const query = (q || '').trim().toUpperCase();
      const dd = document.getElementById('suggestions');
      if (!query) { dd.style.display = 'none'; return; }
      matches = productsList.filter(p =>
        (p.name_en && p.name_en.toUpperCase().includes(query)) ||
        (p.name_ar && p.name_ar.includes(q.trim())) ||
        (p.barcode1 && String(p.barcode1).toUpperCase().includes(query)) ||
        (p.item_code && String(p.item_code).toUpperCase().includes(query))
      ).slice(0, 15);

      dd.innerHTML = matches.map((p, i) => `
        <div class="sug-item" onclick="chooseMatch(${i})">
          <div><b>${p.name_en || p.name_ar}</b><br><small style="color:#94a3b8;">${p.name_ar || ''} | BC: ${p.barcode1 || '--'}</small></div>
          <b style="color:#38bdf8;">${Number(p.selling_price || 0).toFixed(2)} SAR</b>
        </div>
      `).join('');
      dd.style.display = matches.length ? 'block' : 'none';
    }

    function chooseMatch(i) {
      const p = matches[i];
      if (!p) return;
      loadProductIntoForm(p);
      document.getElementById('searchInput').value = '';
      document.getElementById('suggestions').style.display = 'none';
    }

    function handleSearchKey(e) {
      if (e.key === 'Enter') {
        e.preventDefault();
        const code = e.target.value.trim().toUpperCase();
        if (!code) return;
        const found = productsList.find(p =>
          (p.barcode1 && String(p.barcode1).trim().toUpperCase() === code) ||
          (p.item_code && String(p.item_code).trim().toUpperCase() === code)
        ) || matches[0];
        if (found) {
          loadProductIntoForm(found);
          e.target.value = '';
          document.getElementById('suggestions').style.display = 'none';
        }
      }
    }

    async function toggleScanner() {
      const wrap = document.getElementById('scannerWrapper');
      if (wrap.style.display === 'block') { stopScanner(); return; }
      if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
        document.getElementById('imgFileInput').click();
        return;
      }
      try {
        stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: { ideal: 'environment' } } });
        const vid = document.getElementById('scannerVideo');
        vid.srcObject = stream;
        await vid.play();
        wrap.style.display = 'block';
        document.getElementById('btnCam').innerText = '⏹️ Stop';

        const loop = async () => {
          if (!stream || vid.readyState !== vid.HAVE_ENOUGH_DATA) { rafId = requestAnimationFrame(loop); return; }
          if (detector) {
            try {
              const codes = await detector.detect(vid);
              if (codes.length > 0) {
                const code = codes[0].rawValue.trim().toUpperCase();
                stopScanner();
                const p = productsList.find(x =>
                  (x.barcode1 && String(x.barcode1).trim().toUpperCase() === code) ||
                  (x.item_code && String(x.item_code).trim().toUpperCase() === code)
                );
                if (p) { loadProductIntoForm(p); showToast(`✅ ${p.name_en}`); }
                else showToast(`Not found: ${code}`, true);
                return;
              }
            } catch (_) {}
          }
          rafId = requestAnimationFrame(loop);
        };
        rafId = requestAnimationFrame(loop);
      } catch (_) {
        stopScanner();
        document.getElementById('imgFileInput').click();
      }
    }

    function stopScanner() {
      if (rafId) cancelAnimationFrame(rafId);
      rafId = null;
      if (stream) { stream.getTracks().forEach(t => t.stop()); stream = null; }
      document.getElementById('scannerWrapper').style.display = 'none';
      document.getElementById('btnCam').innerText = '📷 Scan';
    }

    async function handleImageScan(inp) {
      if (!inp.files || !inp.files[0] || !detector) return;
      const img = new Image();
      img.src = URL.createObjectURL(inp.files[0]);
      img.onload = async () => {
        try {
          const codes = await detector.detect(img);
          if (codes.length > 0) {
            const code = codes[0].rawValue.trim().toUpperCase();
            const p = productsList.find(x =>
              (x.barcode1 && String(x.barcode1).trim().toUpperCase() === code) ||
              (x.item_code && String(x.item_code).trim().toUpperCase() === code)
            );
            if (p) loadProductIntoForm(p);
            else showToast(`Not found: ${code}`, true);
          }
        } catch (_) {}
      };
    }

    window.onload = async () => {
      attachAutoArabic(document.getElementById('tagNameAr'));
      attachAutoArabic(document.getElementById('tagOfferHeader'));
      attachAutoArabic(document.getElementById('searchInput'));
      if ('BarcodeDetector' in window) {
        try { detector = new BarcodeDetector({ formats: ['ean_13','ean_8','code_128','code_39','upc_a','upc_e','qr_code'] }); } catch (_) {}
      }
      await loadProducts(false);
      renderPreview();
      try {
        const last = JSON.parse(localStorage.getItem('mobile_last_tag_item') || 'null');
        if (last && (last.id || last.name_en || last.barcode1)) loadProductIntoForm(last);
      } catch (_) {}
    };
  </script>
</body>
</html>
