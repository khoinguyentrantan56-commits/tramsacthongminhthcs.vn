<html lang="vi">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
  <link rel="manifest" href="/static/charging/manifest.webmanifest">
  <meta name="theme-color" content="#eef2eb">
  <title>SmartLab · Trạm sạc</title>
  <link rel="icon" href="/static/charging/icon.svg" type="image/svg+xml">
  <link rel="stylesheet" href="/static/charging/fonts.css"><link rel="stylesheet" href="/static/charging/vendor/bootstrap-icons/bootstrap-icons.min.css">
  <link rel="stylesheet" href="/static/charging/app.css">
  <script src="/static/charging/motion.js" defer></script>
  <script src="/static/charging/energy.js" defer></script>
  <script src="/static/charging/notifications.js" defer></script>
  <script src="/static/charging/app.js?v=20260916-control-recovery" defer></script><script src="/static/charging/dashboard-ui.js" defer></script>
</head>
<body class="dashboard">
<a class="skip-link" href="#outlets">Đến điều khiển ổ cắm</a>
<aside class="sidebar">
  <a class="brand" href="/" aria-label="SmartLab trang chủ"><i class="bi bi-lightning-charge-fill" aria-hidden="true"></i><span>SmartLab<span class="brand-dot">.</span></span></a>
  
  <div class="rail-title">Trạm sạc thông minh</div>
  <nav class="app-navigation" aria-label="Điều hướng chính">
<a class="nav-item selected" href="/#home" data-page="home"><i class="bi bi-house-door" aria-hidden="true"></i><span>Trang chủ</span></a>
<a class="nav-item" href="/#statistics" data-page="statistics"><i class="bi bi-bar-chart" aria-hidden="true"></i><span>Thống kê</span></a>
<a class="nav-item " href="/admin/"><i class="bi bi-gear" aria-hidden="true"></i><span>Cài đặt</span></a>
<a class="nav-item " href="/account/" ><i class="bi bi-person-circle" aria-hidden="true"></i><span>Tài khoản</span></a>
</nav>

  <div class="rail-footer">SmartLab · Trạm sạc</div>
</aside>
<main>
  <header class="topbar"><span id="station-name">SmartLab / Trạm sạc</span><span class="connection" id="connection"><i></i>Đang kết nối</span></header>
  <div data-home-view><div class="page-heading" id="station">
    <div><h1>Trạm sạc chính</h1><strong class="period-mark">12/2026</strong></div><div class="notification-actions"><button id="enable-notifications" class="chart-open" type="button">Nhận thông báo</button><button id="toggle-notifications" class="chart-open" type="button" aria-controls="notifications" aria-expanded="false"><i class="bi bi-bell" aria-hidden="true"></i> Thông báo</button></div>
  </div>
  <section id="notification-permission" class="notification-permission" aria-labelledby="permission-heading" hidden>
    <div><strong id="permission-heading">Nhận thông báo sạc trên thiết bị này?</strong><p id="permission-message" role="status">Cho phép để nhận thông báo sạc đầy và quá công suất.</p></div>
    <div class="notification-actions"><button id="allow-notifications" class="chart-open" type="button">Cho phép thông báo</button><button id="dismiss-notifications" class="chart-open" type="button">Để sau</button></div>
  </section>
  <div id="notice" class="notice" role="status" hidden></div>

  <section class="station-board" data-motion-zone aria-label="Tổng quan trạm sạc">
    <section class="power-panel" aria-labelledby="power-heading">
      <div class="panel-head"><h2 id="power-heading">Tổng công suất trạm</h2></div>
      <dl class="power-facts">
        <div><dt>Giới hạn tổng</dt><dd id="power-limit">Chưa thiết lập</dd></div>
        <div><dt>Dòng điện tổng</dt><dd id="total-current">— A</dd></div>
        <div><dt>Ổ đang sử dụng</dt><dd id="active-count">— / — ổ</dd></div>
      </dl>
      <div class="mobile-power"><strong id="mobile-power">—</strong><span>kW</span></div><div class="mobile-capacity" aria-hidden="true"><span id="mobile-capacity-fill"></span></div>
      <div class="capacity-copy"><span id="capacity-text">Chưa có dữ liệu</span><strong id="capacity-percent">—</strong></div>
      <div id="circuit" class="circuit" aria-label="Trạng thái các nhánh cấp điện"></div>
      <div class="month-energy-fact"><span>Số điện sử dụng tháng hiện tại</span><strong id="month-energy">— kWh</strong></div>
      <div class="panel-foot"><span id="updated-at">—</span></div>
    </section>

    <section class="load-dial" aria-label="Mức tải hiện tại">
      <div class="dial-orbit" id="capacity-meter" role="meter" aria-label="Tỉ lệ công suất sử dụng" aria-valuemin="0" aria-valuemax="100">
        <div class="dial-core"><span id="total-power">—</span><small>W</small></div>
      </div>
      
    </section>

    <section id="outlets" class="outlets-section" aria-labelledby="outlet-heading">
      <div class="section-heading"><h2 id="outlet-heading">Ổ cắm</h2><span id="outlet-count">Đang tải…</span></div>
      <div id="outlet-list"><p class="empty">…</p></div>
      <noscript><p>Bật JavaScript để nhận số đo và điều khiển trạm sạc.</p></noscript>
    </section>
  </section>

  </div><div data-statistics-view hidden><div class="statistics-heading"><h1>Thống kê</h1></div>
  <section class="energy-panel" id="energy" data-energy-panel data-motion-zone aria-labelledby="energy-heading">
    <div class="energy-head">
      <div><h2 id="energy-heading">Thống kê điện năng</h2></div>
      <button type="button" class="chart-open" data-open-chart><i class="bi bi-arrows-fullscreen" aria-hidden="true"></i> Mở biểu đồ</button><div class="energy-filters">
        <label>Phạm vi<select data-energy-range><option value="24h" selected>24 giờ</option><option value="30d">30 ngày</option><option value="month">Theo tháng</option></select></label>
        <label data-energy-month-label hidden>Tháng<input type="month" data-energy-month value="2026-12"></label><label>Nguồn<select data-energy-outlet><option value="total">Toàn trạm</option></select></label>
      </div>
    </div>
    <span data-energy-sample hidden></span><div class="energy-summary"><span>Điện năng trong kỳ<strong data-energy-total>— kWh</strong></span></div>
    <div class="energy-legend" data-energy-legend></div><div class="energy-tooltip" data-energy-tooltip hidden role="status"></div><div class="chart-wrap"><svg data-energy-chart viewBox="0 0 960 420" role="img" aria-label="Biểu đồ điện năng"></svg><p class="chart-empty" data-energy-empty>—</p></div>
  </section>

  <section class="history-panel monthly-panel" aria-labelledby="monthly-heading"><div class="section-heading"><h2 id="monthly-heading">Tiền điện hàng tháng</h2><div class="energy-filters"><label>Nguồn<select id="monthly-outlet"><option value="total">Toàn trạm</option></select></label></div></div><div class="monthly-table-wrap"><table class="monthly-table"><thead><tr><th scope="col">Thời gian</th><th scope="col">Số điện</th><th scope="col">Giá tiền</th></tr></thead><tbody id="monthly-bills"><tr><td colspan="3">…</td></tr></tbody></table></div></section>
  </div>
  <section id="notifications" class="notification-panel" aria-labelledby="notifications-heading" hidden>
    <div class="notification-heading"><h2 id="notifications-heading">Thông báo</h2><button id="close-notifications" class="chart-open" type="button" aria-label="Đóng thông báo"><i class="bi bi-x-lg" aria-hidden="true"></i></button></div>
    <p id="notification-status" role="status"></p>
    <ul id="notification-list" aria-label="Thông báo ổ cắm"><li>Đang tải…</li></ul>
  </section>
  <footer class="main-footer"><span>SmartLab</span><span>Trạm sạc thông minh</span></footer>
</main>

<dialog id="chart-dialog" class="app-dialog" aria-labelledby="chart-dialog-heading"><div class="dialog-heading"><h2 id="chart-dialog-heading">Biểu đồ điện năng</h2><button type="button" data-close-dialog aria-label="Đóng biểu đồ"><i class="bi bi-x-lg" aria-hidden="true"></i></button></div><div id="chart-dialog-content"></div></dialog>
<div class="toast" id="toast" role="alert" hidden></div>
<button class="back-to-top" type="button" aria-label="Cuộn lên đầu trang" aria-hidden="true" tabindex="-1"><i class="bi bi-arrow-up" aria-hidden="true"></i></button>
<script type="module" src="https://static.cloudflareinsights.com/beacon.min.js/vce701823e78c4301a35b7e07294d87301792088814092" integrity="sha512-UKNk8GbxkABxKcXYuLkO16EleLGUkcvJWtpSNmExE0Too3ZaFAxTscNWEc1OdAv5/BikHawapSCaiD2XCmp+Bw==" data-cf-beacon='{"version":"2024.11.0","token":"82f51d50e0c14d88b43e1dbf06fd7010","r":1,"spa":2}' crossorigin="anonymous"></script>
</body>
</html>
