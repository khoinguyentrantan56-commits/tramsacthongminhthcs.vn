!DOCTYPE html>
<!-- saved from url=(0042)https://tramsac.smartlab.io.vn/#statistics -->
<html lang="vi" class=""><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
  
  <meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
  <link rel="manifest" href="https://tramsac.smartlab.io.vn/static/charging/manifest.webmanifest">
  <meta name="theme-color" content="#eef2eb">
  <title>SmartLab · Trạm sạc</title>
  <link rel="icon" href="https://tramsac.smartlab.io.vn/static/charging/icon.svg" type="image/svg+xml">
  <link rel="stylesheet" href="./SmartLab · Trạm sạc_files/fonts.css"><link rel="stylesheet" href="./SmartLab · Trạm sạc_files/bootstrap-icons.min.css">
  <link rel="stylesheet" href="./SmartLab · Trạm sạc_files/app.css">
  <script src="./SmartLab · Trạm sạc_files/motion.js.download" defer=""></script>
  <script src="./SmartLab · Trạm sạc_files/energy.js.download" defer=""></script>
  <script src="./SmartLab · Trạm sạc_files/notifications.js.download" defer=""></script>
  <script src="./SmartLab · Trạm sạc_files/app.js.download" defer=""></script><script src="./SmartLab · Trạm sạc_files/dashboard-ui.js.download" defer=""></script>
</head>
<body class="dashboard">
<a class="skip-link" href="https://tramsac.smartlab.io.vn/#outlets">Đến điều khiển ổ cắm</a>
<aside class="sidebar">
  <a class="brand" href="https://tramsac.smartlab.io.vn/" aria-label="SmartLab trang chủ"><i class="bi bi-lightning-charge-fill" aria-hidden="true"></i><span>SmartLab<span class="brand-dot">.</span></span></a>
  
  <div class="rail-title">Trạm sạc thông minh</div>
  <nav class="app-navigation" aria-label="Điều hướng chính">
<a class="nav-item" href="https://tramsac.smartlab.io.vn/#home" data-page="home"><i class="bi bi-house-door" aria-hidden="true"></i><span>Trang chủ</span></a>
<a class="nav-item selected" href="https://tramsac.smartlab.io.vn/#statistics" data-page="statistics" aria-current="page"><i class="bi bi-bar-chart" aria-hidden="true"></i><span>Thống kê</span></a>
<a class="nav-item " href="https://tramsac.smartlab.io.vn/admin/"><i class="bi bi-gear" aria-hidden="true"></i><span>Cài đặt</span></a>
<a class="nav-item " href="https://tramsac.smartlab.io.vn/account/"><i class="bi bi-person-circle" aria-hidden="true"></i><span>Tài khoản</span></a>
</nav>

  <div class="rail-footer">SmartLab · Trạm sạc</div>
</aside>
<main>
  <header class="topbar"><span id="station-name">SmartLab / Trạm sạc</span><span class="connection" id="connection"><i></i>Ngoại tuyến</span></header>
  <div data-home-view="" hidden=""><div class="page-heading" id="station">
    <div><h1>Trạm sạc chính</h1><strong class="period-mark">12/2026</strong></div><div class="notification-actions"><button id="enable-notifications" class="chart-open" type="button">Nhận thông báo</button><button id="toggle-notifications" class="chart-open" type="button" aria-controls="notifications" aria-expanded="false"><i class="bi bi-bell" aria-hidden="true"></i> Thông báo</button></div>
  </div>
  <section id="notification-permission" class="notification-permission" aria-labelledby="permission-heading">
    <div><strong id="permission-heading">Nhận thông báo sạc trên thiết bị này?</strong><p id="permission-message" role="status">Cho phép thông báo để nhận trên điện thoại hoặc laptop này.</p></div>
    <div class="notification-actions"><button id="allow-notifications" class="chart-open" type="button">Cho phép thông báo</button><button id="dismiss-notifications" class="chart-open" type="button">Để sau</button></div>
  </section>
  <div id="notice" class="notice" role="status">Ngoại tuyến</div>

  <section class="station-board" data-motion-zone="" aria-label="Tổng quan trạm sạc">
    <section class="power-panel" aria-labelledby="power-heading">
      <div class="panel-head"><h2 id="power-heading">Tổng công suất trạm</h2></div>
      <dl class="power-facts">
        <div><dt>Giới hạn tổng</dt><dd id="power-limit">200 W</dd></div>
        <div><dt>Dòng điện tổng</dt><dd id="total-current">— A</dd></div>
        <div><dt>Ổ đang sử dụng</dt><dd id="active-count">— / 4 ổ</dd></div>
      </dl>
      <div class="mobile-power"><strong id="mobile-power">—</strong><span>kW</span></div><div class="mobile-capacity" aria-hidden="true"><span id="mobile-capacity-fill" style="width: 0%;"></span></div>
      <div class="capacity-copy"><span id="capacity-text">Chưa có dữ liệu</span><strong id="capacity-percent">—</strong></div>
      <div id="circuit" class="circuit" aria-label="Trạng thái các nhánh cấp điện"><div class="branch unknown" title="Ổ cắm 1: Chờ trạng thái"><i class="bi bi-power" aria-hidden="true"></i><span>Ổ cắm 1</span></div><div class="branch unknown" title="Ổ cắm 2: Chờ trạng thái"><i class="bi bi-power" aria-hidden="true"></i><span>Ổ cắm 2</span></div><div class="branch unknown" title="Ổ cắm 3: Chờ trạng thái"><i class="bi bi-power" aria-hidden="true"></i><span>Ổ cắm 3</span></div><div class="branch unknown" title="Ổ cắm 4: Chờ trạng thái"><i class="bi bi-power" aria-hidden="true"></i><span>Ổ cắm 4</span></div></div>
      <div class="month-energy-fact"><span>Số điện sử dụng tháng hiện tại</span><strong id="month-energy">0,46 kWh</strong></div>
      <div class="panel-foot"><span id="updated-at">14:27:01 · Quá hạn</span></div>
    </section>

    <section class="load-dial" aria-label="Mức tải hiện tại">
      <div class="dial-orbit" id="capacity-meter" role="meter" aria-label="Tỉ lệ công suất sử dụng" aria-valuemin="0" aria-valuemax="100" aria-valuetext="Chưa có dữ liệu" style="--load: 0deg;">
        <div class="dial-core"><span id="total-power">—</span><small>W</small></div>
      </div>
      
    </section>

    <section id="outlets" class="outlets-section" aria-labelledby="outlet-heading">
      <div class="section-heading"><h2 id="outlet-heading">Ổ cắm</h2><span id="outlet-count">4 ổ cắm</span></div>
      <div id="outlet-list"><article class="outlet-row"><div class="outlet-main"><header class="outlet-identity"><div class="socket-symbol"><i class="bi bi-plug" aria-hidden="true"></i></div><div><div class="outlet-name" data-field="name">Ổ cắm 1</div><div class="outlet-status" data-field="status">Chờ trạng thái</div></div><span class="outlet-live" data-field="live">—</span></header><div class="measure"><span class="reading-label">Công suất</span><div class="reading"><span data-field="power">—</span><small>W</small></div><div class="reading-sub" data-field="power-limit">Tối đa 200 W</div></div><div class="measure"><span class="reading-label">Dòng điện</span><div class="reading"><span data-field="current">—</span><small>A</small></div><div class="reading-sub" data-field="current-limit"></div></div><div class="measure mobile-energy"><span class="reading-label">Điện năng</span><div class="reading"><span data-field="mobile-energy">—</span><small>kWh</small></div></div><button class="outlet-action start" type="button" disabled="" aria-label="Chờ kết nối · Ổ cắm 1" aria-busy="false"><i class="bi bi-power" aria-hidden="true"></i><span data-field="action">Chờ kết nối</span></button></div><button type="button" class="detail-open">Chi tiết <i class="bi bi-chevron-right" aria-hidden="true"></i></button><dialog class="app-dialog outlet-detail" aria-labelledby="outlet-dialog-1"><div class="dialog-heading"><h2 id="outlet-dialog-1" data-field="dialog-name">Ổ cắm 1</h2><button type="button" data-close-dialog="" aria-label="Đóng thông tin chi tiết"><i class="bi bi-x-lg" aria-hidden="true"></i></button></div><div class="detail-content"><span data-field="voltage">Điện áp: — V</span><span data-field="energy">Điện năng: — kWh</span><span data-field="location"></span><span data-field="peak"></span><span data-field="bill"></span></div></dialog></article><article class="outlet-row"><div class="outlet-main"><header class="outlet-identity"><div class="socket-symbol"><i class="bi bi-plug" aria-hidden="true"></i></div><div><div class="outlet-name" data-field="name">Ổ cắm 2</div><div class="outlet-status" data-field="status">Chờ trạng thái</div></div><span class="outlet-live" data-field="live">—</span></header><div class="measure"><span class="reading-label">Công suất</span><div class="reading"><span data-field="power">—</span><small>W</small></div><div class="reading-sub" data-field="power-limit">Tối đa 100 W</div></div><div class="measure"><span class="reading-label">Dòng điện</span><div class="reading"><span data-field="current">—</span><small>A</small></div><div class="reading-sub" data-field="current-limit"></div></div><div class="measure mobile-energy"><span class="reading-label">Điện năng</span><div class="reading"><span data-field="mobile-energy">—</span><small>kWh</small></div></div><button class="outlet-action start" type="button" disabled="" aria-label="Chờ kết nối · Ổ cắm 2" aria-busy="false"><i class="bi bi-power" aria-hidden="true"></i><span data-field="action">Chờ kết nối</span></button></div><button type="button" class="detail-open">Chi tiết <i class="bi bi-chevron-right" aria-hidden="true"></i></button><dialog class="app-dialog outlet-detail" aria-labelledby="outlet-dialog-2"><div class="dialog-heading"><h2 id="outlet-dialog-2" data-field="dialog-name">Ổ cắm 2</h2><button type="button" data-close-dialog="" aria-label="Đóng thông tin chi tiết"><i class="bi bi-x-lg" aria-hidden="true"></i></button></div><div class="detail-content"><span data-field="voltage">Điện áp: — V</span><span data-field="energy">Điện năng: — kWh</span><span data-field="location"></span><span data-field="peak"></span><span data-field="bill"></span></div></dialog></article><article class="outlet-row"><div class="outlet-main"><header class="outlet-identity"><div class="socket-symbol"><i class="bi bi-plug" aria-hidden="true"></i></div><div><div class="outlet-name" data-field="name">Ổ cắm 3</div><div class="outlet-status" data-field="status">Chờ trạng thái</div></div><span class="outlet-live" data-field="live">—</span></header><div class="measure"><span class="reading-label">Công suất</span><div class="reading"><span data-field="power">—</span><small>W</small></div><div class="reading-sub" data-field="power-limit">Tối đa 100 W</div></div><div class="measure"><span class="reading-label">Dòng điện</span><div class="reading"><span data-field="current">—</span><small>A</small></div><div class="reading-sub" data-field="current-limit"></div></div><div class="measure mobile-energy"><span class="reading-label">Điện năng</span><div class="reading"><span data-field="mobile-energy">—</span><small>kWh</small></div></div><button class="outlet-action start" type="button" disabled="" aria-label="Chờ kết nối · Ổ cắm 3" aria-busy="false"><i class="bi bi-power" aria-hidden="true"></i><span data-field="action">Chờ kết nối</span></button></div><button type="button" class="detail-open">Chi tiết <i class="bi bi-chevron-right" aria-hidden="true"></i></button><dialog class="app-dialog outlet-detail" aria-labelledby="outlet-dialog-3"><div class="dialog-heading"><h2 id="outlet-dialog-3" data-field="dialog-name">Ổ cắm 3</h2><button type="button" data-close-dialog="" aria-label="Đóng thông tin chi tiết"><i class="bi bi-x-lg" aria-hidden="true"></i></button></div><div class="detail-content"><span data-field="voltage">Điện áp: — V</span><span data-field="energy">Điện năng: — kWh</span><span data-field="location"></span><span data-field="peak"></span><span data-field="bill"></span></div></dialog></article><article class="outlet-row"><div class="outlet-main"><header class="outlet-identity"><div class="socket-symbol"><i class="bi bi-plug" aria-hidden="true"></i></div><div><div class="outlet-name" data-field="name">Ổ cắm 4</div><div class="outlet-status" data-field="status">Chờ trạng thái</div></div><span class="outlet-live" data-field="live">—</span></header><div class="measure"><span class="reading-label">Công suất</span><div class="reading"><span data-field="power">—</span><small>W</small></div><div class="reading-sub" data-field="power-limit">Tối đa 100 W</div></div><div class="measure"><span class="reading-label">Dòng điện</span><div class="reading"><span data-field="current">—</span><small>A</small></div><div class="reading-sub" data-field="current-limit"></div></div><div class="measure mobile-energy"><span class="reading-label">Điện năng</span><div class="reading"><span data-field="mobile-energy">—</span><small>kWh</small></div></div><button class="outlet-action start" type="button" disabled="" aria-label="Chờ kết nối · Ổ cắm 4" aria-busy="false"><i class="bi bi-power" aria-hidden="true"></i><span data-field="action">Chờ kết nối</span></button></div><button type="button" class="detail-open">Chi tiết <i class="bi bi-chevron-right" aria-hidden="true"></i></button><dialog class="app-dialog outlet-detail" aria-labelledby="outlet-dialog-4"><div class="dialog-heading"><h2 id="outlet-dialog-4" data-field="dialog-name">Ổ cắm 4</h2><button type="button" data-close-dialog="" aria-label="Đóng thông tin chi tiết"><i class="bi bi-x-lg" aria-hidden="true"></i></button></div><div class="detail-content"><span data-field="voltage">Điện áp: — V</span><span data-field="energy">Điện năng: — kWh</span><span data-field="location"></span><span data-field="peak"></span><span data-field="bill"></span></div></dialog></article></div>
      <noscript><p>Bật JavaScript để nhận số đo và điều khiển trạm sạc.</p></noscript>
    </section>
  </section>

  </div><div data-statistics-view=""><div class="statistics-heading"><h1>Thống kê</h1></div>
  <!--Chart position--><section class="energy-panel motion-live" id="energy" data-energy-panel="" data-motion-zone="" aria-labelledby="energy-heading" aria-busy="false">
    <div class="energy-head">
      <div><h2 id="energy-heading">Thống kê điện năng</h2></div>
      <button type="button" class="chart-open" data-open-chart=""><i class="bi bi-arrows-fullscreen" aria-hidden="true"></i> Mở biểu đồ</button><div class="energy-filters">
        <label>Phạm vi<select data-energy-range=""><option value="24h" selected="">24 giờ</option><option value="30d">30 ngày</option><option value="month">Theo tháng</option></select></label>
        <label data-energy-month-label="" hidden="">Tháng<input type="month" data-energy-month="" value="2026-12"></label><label>Nguồn<select data-energy-outlet=""><option value="total">Toàn trạm</option><option value="1">Ổ cắm 1</option><option value="2">Ổ cắm 2</option><option value="3">Ổ cắm 3</option><option value="4">Ổ cắm 4</option></select></label>
      </div>
    </div>
    <span data-energy-sample="" hidden=""></span><div class="energy-summary"><span>Điện năng trong kỳ<strong data-energy-total="">0,46 kWh</strong></span></div>
    <div class="energy-legend" data-energy-legend=""><span><i style="background-color: rgb(211, 131, 1);"></i>Ổ cắm 1</span><span><i style="background-color: rgb(55, 255, 0);"></i>Ổ cắm 2</span><span><i style="background-color: rgb(6, 126, 219);"></i>Ổ cắm 3</span><span><i style="background-color: rgb(147, 51, 234);"></i>Ổ cắm 4</span></div><div class="energy-tooltip" data-energy-tooltip="" role="status" style="left: 997px; top: 461.375px;" hidden="">08:00
Ổ cắm 1: 0 kWh
Ổ cắm 2: 0,02 kWh
Ổ cắm 3: 0 kWh
Ổ cắm 4: 0 kWh
Tổng: 0,02 kWh</div><div class="chart-wrap" tabindex="0" role="button" aria-label="Mở biểu đồ điện năng trong popup"><svg data-energy-chart="" viewBox="0 0 960 420" role="img" aria-label="Toàn trạm: 0,46 kWh" class="chart-entering"><line x1="86" x2="908" y1="30" y2="30" class="chart-grid"></line><text x="74" y="34" class="chart-axis" text-anchor="end">0,38</text><line x1="86" x2="908" y1="109.5" y2="109.5" class="chart-grid"></line><text x="74" y="113.5" class="chart-axis" text-anchor="end">0,29</text><line x1="86" x2="908" y1="189" y2="189" class="chart-grid"></line><text x="74" y="193" class="chart-axis" text-anchor="end">0,19</text><line x1="86" x2="908" y1="268.5" y2="268.5" class="chart-grid"></line><text x="74" y="272.5" class="chart-axis" text-anchor="end">0,1</text><line x1="86" x2="908" y1="348" y2="348" class="chart-grid"></line><text x="74" y="352" class="chart-axis" text-anchor="end">0</text><g tabindex="0" role="img" aria-label="08:00
Ổ cắm 1: 0 kWh
Ổ cắm 2: 0,02 kWh
Ổ cắm 3: 0 kWh
Ổ cắm 4: 0 kWh
Tổng: 0,02 kWh"><rect x="673.73" y="331.2983193277311" width="23.290000000000003" height="16.701680672268903" fill="#37ff00"></rect><rect x="669.9625" y="30" width="30.825" height="318" fill="transparent"></rect></g><g tabindex="0" role="img" aria-label="09:00
Ổ cắm 1: 0,09 kWh
Ổ cắm 2: 0,09 kWh
Ổ cắm 3: 0,14 kWh
Ổ cắm 4: 0,02 kWh
Tổng: 0,34 kWh"><rect x="707.98" y="272.84243697478996" width="23.290000000000003" height="75.15756302521007" fill="#d38301"></rect><rect x="707.98" y="197.68487394957987" width="23.290000000000003" height="75.15756302521007" fill="#37ff00"></rect><rect x="707.98" y="80.77310924369755" width="23.290000000000003" height="116.91176470588235" fill="#067edb"></rect><rect x="707.98" y="64.07142857142861" width="23.290000000000003" height="16.701680672268903" fill="#9333ea"></rect><rect x="704.2125" y="30" width="30.825" height="318" fill="transparent"></rect></g><g tabindex="0" role="img" aria-label="10:00
Ổ cắm 1: 0,01 kWh
Ổ cắm 2: 0,01 kWh
Ổ cắm 3: 0,03 kWh
Ổ cắm 4: 0 kWh
Tổng: 0,05 kWh"><rect x="742.23" y="339.64915966386553" width="23.290000000000003" height="8.350840336134452" fill="#d38301"></rect><rect x="742.23" y="331.2983193277311" width="23.290000000000003" height="8.350840336134452" fill="#37ff00"></rect><rect x="742.23" y="306.2457983193277" width="23.290000000000003" height="25.052521008403357" fill="#067edb"></rect><rect x="738.4625" y="30" width="30.825" height="318" fill="transparent"></rect></g><g tabindex="0" role="img" aria-label="13:00
Ổ cắm 1: 0 kWh
Ổ cắm 2: 0 kWh
Ổ cắm 3: 0 kWh
Ổ cắm 4: 0 kWh
Tổng: 0 kWh"><rect x="841.2125" y="30" width="30.825" height="318" fill="transparent"></rect></g><g tabindex="0" role="img" aria-label="14:00
Ổ cắm 1: 0,02 kWh
Ổ cắm 2: 0,03 kWh
Ổ cắm 3: 0 kWh
Ổ cắm 4: 0 kWh
Tổng: 0,05 kWh"><rect x="879.23" y="331.2983193277311" width="23.290000000000003" height="16.701680672268903" fill="#d38301"></rect><rect x="879.23" y="306.2457983193277" width="23.290000000000003" height="25.052521008403357" fill="#37ff00"></rect><rect x="875.4625" y="30" width="30.825" height="318" fill="transparent"></rect></g><text x="103.125" y="398" class="chart-axis" text-anchor="middle">15:00</text><text x="240.125" y="398" class="chart-axis" text-anchor="middle">19:00</text><text x="377.125" y="398" class="chart-axis" text-anchor="middle">23:00</text><text x="514.125" y="398" class="chart-axis" text-anchor="middle">03:00</text><text x="651.125" y="398" class="chart-axis" text-anchor="middle">07:00</text><text x="788.125" y="398" class="chart-axis" text-anchor="middle">11:00</text><text x="890.875" y="398" class="chart-axis" text-anchor="middle">14:00</text></svg><p class="chart-empty" data-energy-empty="" hidden="">Chưa có dữ liệu</p></div>
  </section>

  <section class="history-panel monthly-panel" aria-labelledby="monthly-heading"><div class="section-heading"><h2 id="monthly-heading">Tiền điện phiên của bạn</h2><div class="energy-filters"><label>Nguồn<select id="monthly-outlet"><option value="total">Tất cả ổ của bạn</option><option value="1">Ổ cắm 1</option><option value="2">Ổ cắm 2</option><option value="3">Ổ cắm 3</option><option value="4">Ổ cắm 4</option></select></label></div></div><div class="monthly-table-wrap"><table class="monthly-table"><thead><tr><th scope="col">Thời gian</th><th scope="col">Số điện</th><th scope="col">Giá tiền</th></tr></thead><tbody id="monthly-bills"><tr><td colspan="3">—</td></tr></tbody></table></div></section>
  </div>
  <section id="notifications" class="notification-panel" aria-labelledby="notifications-heading" hidden="">
    <div class="notification-heading"><h2 id="notifications-heading">Thông báo</h2><button id="close-notifications" class="chart-open" type="button" aria-label="Đóng thông báo"><i class="bi bi-x-lg" aria-hidden="true"></i></button></div>
    <p id="notification-status" role="status">Cho phép thông báo để nhận trên điện thoại hoặc laptop này.</p>
    <ul id="notification-list" aria-label="Thông báo ổ cắm"><li>Chưa có thông báo</li></ul>
  </section>
  <footer class="main-footer"><span>SmartLab</span><span>Trạm sạc thông minh</span></footer>
</main>

<dialog id="chart-dialog" class="app-dialog" aria-labelledby="chart-dialog-heading"><div class="dialog-heading"><h2 id="chart-dialog-heading">Biểu đồ điện năng</h2><button type="button" data-close-dialog="" aria-label="Đóng biểu đồ"><i class="bi bi-x-lg" aria-hidden="true"></i></button></div><div id="chart-dialog-content"></div></dialog>
<div class="toast" id="toast" role="alert" hidden=""></div>
<button class="back-to-top" type="button" aria-label="Cuộn lên đầu trang" aria-hidden="true" tabindex="-1"><i class="bi bi-arrow-up" aria-hidden="true"></i></button>
<script type="module" src="./SmartLab · Trạm sạc_files/vce701823e78c4301a35b7e07294d87301792088814092" integrity="sha512-UKNk8GbxkABxKcXYuLkO16EleLGUkcvJWtpSNmExE0Too3ZaFAxTscNWEc1OdAv5/BikHawapSCaiD2XCmp+Bw==" data-cf-beacon="{&quot;version&quot;:&quot;2024.11.0&quot;,&quot;token&quot;:&quot;82f51d50e0c14d88b43e1dbf06fd7010&quot;,&quot;r&quot;:1,&quot;spa&quot;:2}" crossorigin="anonymous"></script>


</body></html>
