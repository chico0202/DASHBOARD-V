<html lang="ar" dir="rtl" style="width:100%; margin:0; padding:0; height:100%;">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes, viewport-fit=cover">
    <title>BanaMoto - لوحة التحكم</title>
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.7.1/dist/leaflet.css" />
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        html, body {
            width: 100%;
            max-width: 100%;
            min-width: 100%;
            margin: 0;
            padding: 0;
            overflow-x: hidden;
            background-color: #f5f7fa;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: #333;
            display: flex;
            flex-direction: column;
            min-height: 100vh;
            width: 100%;
        }
        
        header {
            background: linear-gradient(135deg, #2c3e50, #4a6491);
            color: white;
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
            width: 100%;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .logo img {
            width: 50px;
            height: 50px;
            border-radius: 12px;
            object-fit: cover;
        }
        
        .logo h1 { 
            font-size: 24px; 
            font-weight: bold;
        }
        
        .controls {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }
        
        button {
            padding: 8px 15px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        
        .btn-success { background: #2ecc71; color: white; }
        .btn-purple { background: #9b59b6; color: white; }
        .btn-primary { background: #3498db; color: white; }
        .btn-warning { background: #f39c12; color: white; }
        .btn-danger { background: #e74c3c; color: white; }
        .btn-info { background: #1abc9c; color: white; }
        .btn-dark { background: #2c3e50; color: white; }
        .btn-archive { background: #e67e22; color: white; }
        .btn-archive:hover { background: #d35400; }
        
        .dashboard-container {
            display: flex;
            flex: 1;
            padding: 15px;
            gap: 15px;
            width: 100%;
        }
        
        .drivers-panel {
            flex: 3;
            min-width: 0;
            background: white;
            border-radius: 12px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }
        
        .drivers-header {
            padding: 15px;
            border-bottom: 1px solid #eee;
        }
        
        .drivers-header h2 {
            font-size: 22px;
            margin-bottom: 10px;
        }
        
        .filter-buttons {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }
        
        .filter-btn {
            padding: 6px 14px;
            font-size: 14px;
            border-radius: 20px;
            background: #ecf0f1;
            border: none;
            cursor: pointer;
            font-weight: 500;
        }
        
        .filter-btn.active {
            background: #3498db;
            color: white;
        }
        
        .drivers-grid {
            flex: 1;
            overflow-y: auto;
            padding: 15px;
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 15px;
        }
        
        .driver-card {
            background: #f8f9fa;
            border-radius: 12px;
            padding: 12px 15px;
            border-right: 4px solid #3498db;
            position: relative;
            transition: all 0.3s;
        }
        
        .driver-card.riding {
            border-right-color: #e74c3c;
            background: #fff0f0;
            animation: cardPulse 1.5s infinite;
        }
        
        .driver-card.disabled {
            border-right-color: #2c3e50;
            background: #e8e8e8;
        }
        
        .driver-card.online {
            border-right-color: #2ecc71;
            background: #f0fff4;
        }
        
        @keyframes cardPulse {
            0% { background: #fff0f0; }
            50% { background: #ffe0e0; }
            100% { background: #fff0f0; }
        }
        
        .driver-top-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
        }
        
        .driver-code {
            background: #3498db;
            color: white;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 14px;
            font-weight: bold;
            display: inline-flex;
            align-items: center;
            gap: 5px;
        }
        
        .driver-code i {
            font-size: 12px;
        }
        
        .driver-card.riding .driver-code { 
            background: #e74c3c; 
        }
        
        .driver-card.disabled .driver-code { 
            background: #2c3e50; 
        }
        
        .driver-card.online .driver-code {
            background: #2ecc71;
        }
        
        .driver-status {
            font-size: 12px;
            padding: 5px 14px;
            border-radius: 20px;
            color: white;
            font-weight: bold;
            white-space: nowrap;
        }
        
        .status-available { background: #2ecc71; }
        .status-riding { background: #e74c3c; animation: pulse 1s infinite; }
        .status-disabled { background: #2c3e50; }
        .status-online { background: #2ecc71; }
        .status-offline { background: #95a5a6; }
        
        @keyframes pulse {
            0% { opacity: 1; }
            50% { opacity: 0.7; }
            100% { opacity: 1; }
        }
        
        .driver-name-row {
            margin-bottom: 12px;
            padding-bottom: 8px;
            border-bottom: 1px solid #eee;
        }
        
        .driver-name {
            font-weight: bold;
            font-size: 17px;
            color: #2c3e50;
        }
        
        .following-icon {
            color: #e74c3c;
            font-size: 14px;
            margin-right: 8px;
        }
        
        .driver-details {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
            font-size: 13px;
            margin: 12px 0;
        }
        
        .driver-detail {
            display: flex;
            justify-content: space-between;
            background: white;
            padding: 6px 10px;
            border-radius: 6px;
        }
        
        .driver-detail span:first-child {
            color: #7f8c8d;
            font-size: 12px;
        }
        
        .driver-detail span:last-child {
            font-weight: bold;
            color: #2c3e50;
            font-size: 14px;
        }
        
        .driver-actions {
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
            margin-top: 10px;
        }
        
        .driver-actions button {
            padding: 6px 8px;
            font-size: 11px;
            flex: 1;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            color: white;
            white-space: nowrap;
            font-weight: 500;
        }
        
        .driver-link {
            margin-top: 10px;
            font-size: 10px;
            color: #3498db;
            text-align: center;
            padding-top: 8px;
            border-top: 1px solid #eee;
        }
        
        .map-panel {
            flex: 2;
            min-width: 0;
            background: white;
            border-radius: 12px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }
        
        .map-container {
            flex: 1;
            height: 70vh;
            min-height: 450px;
            position: relative;
        }
        
        #map {
            height: 100%;
            width: 100%;
        }
        
        .map-overlay {
            position: absolute;
            bottom: 10px;
            left: 10px;
            background: rgba(0,0,0,0.7);
            padding: 8px 12px;
            border-radius: 8px;
            color: white;
            font-size: 13px;
            z-index: 1000;
        }
        
        .live-badge {
            background: #e74c3c;
            padding: 2px 8px;
            border-radius: 10px;
            font-size: 10px;
            margin-right: 8px;
            animation: pulse 1s infinite;
        }
        
        .tracking-indicator {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: #3498db;
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 12px;
            z-index: 1000;
            display: none;
            font-weight: bold;
        }
        
        .trips-panel {
            margin: 0 15px 15px 15px;
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            width: calc(100% - 30px);
        }
        
        .trips-header {
            background: #2c3e50;
            color: white;
            padding: 12px 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
        }
        
        .trips-header h3 {
            font-size: 18px;
        }
        
        .trip-filters {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
            align-items: center;
        }
        
        .trip-filters select, .trip-filters input {
            padding: 8px 12px;
            border-radius: 6px;
            border: none;
            font-size: 14px;
        }
        
        .trips-table-container {
            max-height: 400px;
            overflow-y: auto;
            padding: 10px;
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 14px;
        }
        
        th {
            background: #3498db;
            color: white;
            padding: 12px;
            text-align: center;
            position: sticky;
            top: 0;
        }
        
        td {
            padding: 10px;
            text-align: center;
            border-bottom: 1px solid #eee;
        }
        
        tr:hover {
            background: #f5f5f5;
        }
        
        .no-trips {
            text-align: center;
            padding: 40px;
            color: #999;
        }
        
        .driver-header-badge {
            background: linear-gradient(135deg, #2c3e50, #4a6491);
            padding: 12px;
            border-radius: 10px;
            margin-bottom: 15px;
            color: white;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            font-size: 15px;
        }
        
        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            background: #2ecc71;
            color: white;
            padding: 12px 20px;
            border-radius: 8px;
            z-index: 2000;
            display: none;
            animation: slideIn 0.3s;
            font-size: 14px;
        }
        
        .archive-panel {
            margin: 0 15px 15px 15px;
            background: #f8f9fa;
            border-radius: 12px;
            overflow: hidden;
            border: 1px solid #e0e0e0;
            width: calc(100% - 30px);
        }
        
        .archive-header {
            background: #e67e22;
            color: white;
            padding: 10px 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
        }
        
        .archive-header h4 {
            font-size: 16px;
            margin: 0;
        }
        
        .archive-controls {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
            align-items: center;
        }
        
        .archive-controls input {
            padding: 6px 10px;
            border-radius: 5px;
            border: none;
            font-size: 13px;
        }
        
        .archive-filter {
            display: flex;
            gap: 5px;
            align-items: center;
            background: rgba(255,255,255,0.2);
            padding: 5px 10px;
            border-radius: 5px;
        }
        
        .archive-filter input {
            width: 80px;
            background: white;
        }
        
        .archive-filter span {
            font-size: 12px;
        }
        
        .archive-container {
            max-height: 300px;
            overflow-y: auto;
            padding: 10px;
            display: none;
        }
        
        .archive-container.active {
            display: block;
        }
        
        @keyframes slideIn {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }
        
        @media (max-width: 768px) {
            .dashboard-container {
                flex-direction: column;
            }
            .drivers-grid {
                grid-template-columns: 1fr;
            }
            .map-container {
                height: 350px;
            }
            .driver-top-row {
                flex-wrap: wrap;
                gap: 8px;
            }
        }
        
        .empty-drivers {
            text-align: center;
            padding: 40px;
            color: #999;
        }
        
        .custom-marker {
            background: transparent !important;
            border: none !important;
        }
    </style>
</head>
<body>
    <header>
        <div class="logo">
            <img src="https://raw.githubusercontent.com/chico0202/PASSENGER-2/main/db7d8bb4-b76c-4b39-817b-9103b22e2d2a.png" alt="BanaMoto">
            <h1>BanaMoto - لوحة التحكم</h1>
        </div>
        <div class="controls">
            <button id="resetDriversBtn" class="btn-purple"><i class="fas fa-trash"></i> إعادة تعيين السائقين</button>
            <button id="archiveAndClearBtn" class="btn-archive"><i class="fas fa-archive"></i> أرشفة وحذف الرحلات</button>
        </div>
    </header>
    
    <div class="dashboard-container">
        <div class="drivers-panel">
            <div class="drivers-header">
                <h2>قائمة السائقين <span id="driversCount">(0)</span></h2>
                <div class="filter-buttons">
                    <button class="filter-btn active" data-filter="all">الكل</button>
                    <button class="filter-btn" data-filter="available">متاح</button>
                    <button class="filter-btn" data-filter="trip">في رحلة</button>
                    <button class="filter-btn" data-filter="disabled">معطلين</button>
                </div>
            </div>
            
            <div id="driversGrid" class="drivers-grid">
                <div class="empty-drivers">
                    <i class="fas fa-users-slash"></i>
                    <p>لا يوجد سائقين</p>
                    <button id="addFirstDriverBtn" class="btn-success" style="margin-top:15px;">إضافة سائق أول</button>
                </div>
            </div>
        </div>
        
        <div class="map-panel">
            <div class="map-container">
                <div id="map"></div>
                <div class="map-overlay">
                    <i class="fas fa-map-marker-alt"></i> السائقين: <strong id="totalDrivers">0</strong>
                </div>
            </div>
        </div>
    </div>
    
    <div class="archive-panel">
        <div class="archive-header">
            <h4><i class="fas fa-archive"></i> أرشيف الرحلات المحذوفة</h4>
            <div class="archive-controls">
                <button id="toggleArchiveBtn" class="btn-info" style="padding: 5px 12px;">📂 عرض الأرشيف</button>
                <input type="date" id="archiveDateInput" style="display: none; width: 130px; text-align: center;">
                <div class="archive-filter" style="display: none;" id="archiveFilterDiv">
                    <span><i class="fas fa-id-card"></i> كود السائق:</span>
                    <input type="text" id="archiveDriverFilter" placeholder="مثال: 001" maxlength="10" style="width: 80px;">
                    <button id="applyArchiveFilterBtn" class="btn-primary" style="padding: 3px 8px;">تطبيق</button>
                </div>
                <button id="viewArchiveBtn" class="btn-primary" style="padding: 5px 12px; display: none;">عرض</button>
            </div>
        </div>
        <div id="archiveContainer" class="archive-container">
            <div class="no-trips">📭 لا توجد رحلات في الأرشيف</div>
        </div>
    </div>
    
    <div class="trips-panel">
        <div class="trips-header">
            <h3><i class="fas fa-history"></i> سجل الرحلات الحالي</h3>
            <div class="trip-filters">
                <select id="driverFilterSelect">
                    <option value="all">👨‍✈️ جميع السائقين</option>
                </select>
                <input type="date" id="dateFilter" placeholder="YYYY-MM-DD">
            </div>
        </div>
        <div class="trips-table-container" id="tripsContainer">
            <div class="no-trips">📭 لا توجد رحلات مسجلة</div>
        </div>
    </div>

    <div class="notification" id="notification">
        <i class="fas fa-check"></i>
        <span id="notificationText"></span>
    </div>

    <script src="https://unpkg.com/leaflet@1.7.1/dist/leaflet.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-database-compat.js"></script>
    
    <script>
        const TUNISIA_TIMEZONE = 'Africa/Tunis';
        
        function formatNumber(value, decimals = 3) {
            if (value === undefined || value === null) return '0';
            return Number(value).toFixed(decimals);
        }
        
        function convertToStorageDate(dateString) {
            if (!dateString) return null;
            if (dateString.match(/^\d{4}-\d{2}-\d{2}$/)) return dateString;
            const parts = dateString.split('/');
            if (parts.length === 3) {
                return `${parts[2]}-${parts[1]}-${parts[0]}`;
            }
            return null;
        }
        
        function convertToDisplayDate(dateString) {
            if (!dateString) return '';
            const parts = dateString.split('-');
            if (parts.length === 3) {
                return `${parts[2]}/${parts[1]}/${parts[0]}`;
            }
            return dateString;
        }
        
        function formatDateWithAmPm(dateString) {
            if (!dateString) return 'تاريخ غير معروف';
            const date = new Date(dateString);
            return date.toLocaleString('ar-TN', {
                timeZone: TUNISIA_TIMEZONE,
                day: '2-digit',
                month: '2-digit',
                hour: '2-digit',
                minute: '2-digit',
                hour12: true
            });
        }
        
        function getTunisiaDate() {
            return new Date().toLocaleDateString('fr-CA', { timeZone: TUNISIA_TIMEZONE });
        }
        
        const firebaseConfig = {
            apiKey: "AIzaSyDCOLhw0zzNJpmQqKSE8k4aIm-FHJPo2-I",
            authDomain: "beb-el-khadra.firebaseapp.com",
            databaseURL: "https://beb-el-khadra-default-rtdb.firebaseio.com",
            projectId: "beb-el-khadra",
            storageBucket: "beb-el-khadra.firebasestorage.app",
            messagingSenderId: "965904641582",
            appId: "1:965904641582:web:2654c8a36a40cd872d39bf"
        };
        
        firebase.initializeApp(firebaseConfig);
        const database = firebase.database();
        
        let map, drivers = [], markers = [];
        let allTrips = [];
        let archiveVisible = false;
        let liveDriversData = {};
        
        function showNotification(msg, isError = false) {
            const n = document.getElementById('notification');
            n.style.background = isError ? '#e74c3c' : '#2ecc71';
            document.getElementById('notificationText').innerText = msg;
            n.style.display = 'block';
            setTimeout(() => n.style.display = 'none', 3000);
        }
        
        async function viewArchive() {
            let selectedDate = document.getElementById('archiveDateInput').value;
            if (!selectedDate) {
                showNotification("الرجاء اختيار تاريخ من التقويم", true);
                return;
            }
            
            const driverFilter = document.getElementById('archiveDriverFilter').value.trim();
            
            const container = document.getElementById('archiveContainer');
            container.innerHTML = '<div class="no-trips">⏳ جاري التحميل...</div>';
            
            const archiveRef = database.ref('driver-trips-archive/' + selectedDate);
            const snapshot = await archiveRef.once('value');
            const data = snapshot.val();
            
            if (!data) {
                const displayDate = convertToDisplayDate(selectedDate);
                container.innerHTML = `<div class="no-trips">📭 لا توجد رحلات في تاريخ ${displayDate}</div>`;
                return;
            }
            
            let allArchivedTrips = [];
            let totalAmount = 0;
            let totalDistance = 0;
            
            for (const driverId of Object.keys(data)) {
                const driverNum = driverId.replace('driver_', '');
                if (driverFilter && driverNum !== driverFilter && driverId !== driverFilter) {
                    continue;
                }
                
                const driverTrips = data[driverId];
                for (const tripKey of Object.keys(driverTrips)) {
                    const trip = driverTrips[tripKey];
                    const driver = drivers.find(d => d.id === driverId);
                    allArchivedTrips.push({
                        driverId: driverId,
                        driverName: driver ? driver.name : driverId,
                        driverNumber: driverNum,
                        amount: trip.amount || 0,
                        distance: trip.distance || 0,
                        duration: trip.duration || 0,
                        timestamp: trip.timestamp || trip.completedAt,
                        archivedAt: trip.archivedAt
                    });
                    totalAmount += trip.amount || 0;
                    totalDistance += trip.distance || 0;
                }
            }
            
            if (allArchivedTrips.length === 0) {
                const displayDate = convertToDisplayDate(selectedDate);
                container.innerHTML = `<div class="no-trips">📭 لا توجد رحلات${driverFilter ? ' للسائق ' + driverFilter : ''} في تاريخ ${displayDate}</div>`;
                return;
            }
            
            allArchivedTrips.sort((a, b) => new Date(b.timestamp) - new Date(a.timestamp));
            const displayDate = convertToDisplayDate(selectedDate);
            
            let tableHtml = `
                <div class="driver-header-badge" style="background: #e67e22;">
                    <div><i class="fas fa-archive"></i> <strong>أرشيف: ${displayDate}</strong></div>
                    ${driverFilter ? `<div><i class="fas fa-id-card"></i> كود السائق: ${driverFilter}</div>` : ''}
                    <div><i class="fas fa-chart-line"></i> عدد الرحلات: ${allArchivedTrips.length}</div>
                </div>
                <table class="trips-table">
                    <thead>
                        <tr><th>#</th><th>السائق</th><th>المسافة</th><th>المدة</th><th>السعر</th><th>التاريخ</th><th>تاريخ الأرشفة</th></tr>
                    </thead>
                    <tbody>
            `;
            
            allArchivedTrips.forEach((trip, index) => {
                tableHtml += `
                    <tr>
                        <td>${index + 1}</td>
                        <td>${trip.driverName}</td>
                        <td>${formatNumber(trip.distance)} كم<\/td>
                        <td>${formatDuration(trip.duration)}<\/td>
                        <td style="color:#e67e22; font-weight:bold;">${formatNumber(trip.amount)} د.ت<\/td>
                        <td>${formatDateWithAmPm(trip.timestamp)}<\/td>
                        <td>${trip.archivedAt ? new Date(trip.archivedAt).toLocaleDateString() : '-'}<\/td>
                    </tr>
                `;
            });
            
            tableHtml += `
                    </tbody>
                    <tfoot style="background:#f8f9fa; font-weight:bold;">
                        <tr><td colspan="2">📊 الإجمالي:<\/td><td>📏 ${formatNumber(totalDistance)} كم<\/td><td><\/td><td>💰 ${formatNumber(totalAmount)} د.ت<\/td><td><\/td><td><\/td></tr>
                    </tfoot>
                </table>
            `;
            
            container.innerHTML = tableHtml;
        }
        
        function applyArchiveFilter() {
            if (document.getElementById('archiveDateInput').value) {
                viewArchive();
            } else {
                showNotification("الرجاء اختيار تاريخ من التقويم أولاً", true);
            }
        }
        
        function toggleArchive() {
            const container = document.getElementById('archiveContainer');
            const dateInput = document.getElementById('archiveDateInput');
            const viewBtn = document.getElementById('viewArchiveBtn');
            const filterDiv = document.getElementById('archiveFilterDiv');
            const toggleBtn = document.getElementById('toggleArchiveBtn');
            
            if (archiveVisible) {
                container.classList.remove('active');
                dateInput.style.display = 'none';
                viewBtn.style.display = 'none';
                filterDiv.style.display = 'none';
                toggleBtn.innerHTML = '📂 عرض الأرشيف';
                archiveVisible = false;
            } else {
                container.classList.add('active');
                dateInput.style.display = 'inline-block';
                viewBtn.style.display = 'inline-block';
                filterDiv.style.display = 'flex';
                toggleBtn.innerHTML = '📂 إخفاء الأرشيف';
                archiveVisible = true;
            }
        }
        
        async function archiveAndClearAllTrips() {
            if (!confirm("⚠️ تحذير: هل أنت متأكد من أرشفة وحذف جميع الرحلات؟\n\nسيتم حفظ جميع الرحلات في الأرشيف ثم حذفها من القائمة الرئيسية.\nيمكنك الرجوع إلى الأرشيف لاحقاً.\n\nهل تريد المتابعة؟")) {
                return;
            }
            
            showNotification("⏳ جاري أرشفة الرحلات...");
            
            try {
                const tripsRef = database.ref('driver-trips');
                const snapshot = await tripsRef.once('value');
                const data = snapshot.val();
                
                if (data) {
                    let archivedCount = 0;
                    const archiveDate = getTunisiaDate();
                    const archiveTimestamp = Date.now();
                    
                    for (const driverId of Object.keys(data)) {
                        const driverTrips = data[driverId];
                        if (driverTrips && typeof driverTrips === 'object') {
                            for (const tripId of Object.keys(driverTrips)) {
                                const trip = driverTrips[tripId];
                                await database.ref('driver-trips-archive/' + archiveDate + '/' + driverId + '/' + archiveTimestamp + '_' + tripId).set({
                                    ...trip,
                                    archivedAt: new Date().toISOString(),
                                    originalDriverId: driverId,
                                    originalTripId: tripId
                                });
                                archivedCount++;
                            }
                        }
                        await database.ref('driver-trips/' + driverId).remove();
                    }
                    
                    showNotification(`✅ تم أرشفة ${archivedCount} رحلة وحذفها من القائمة الرئيسية`);
                } else {
                    showNotification("📭 لا توجد رحلات للأرشفة");
                }
                
                allTrips = [];
                displayTrips();
                
                for (const driver of drivers) {
                    await database.ref('drivers/' + driver.id).update({
                        earnings: 0,
                        distance: 0
                    });
                    driver.earnings = 0;
                    driver.distance = 0;
                }
                
                renderDriversGrid();
                
            } catch (err) {
                console.error("Error archiving trips:", err);
                showNotification("❌ حدث خطأ أثناء أرشفة الرحلات", true);
            }
        }
        
        function toggleDisable(driverId, disable) {
            const driver = drivers.find(d => d.id === driverId);
            if (!driver) return;
            
            database.ref('drivers/' + driverId).update({ 
                active: !disable,
                status: disable ? 'متاح' : 'معطل'
            }).then(() => {
                showNotification(disable ? `✅ تم تفعيل ${driver.name}` : `⛔ تم تعطيل ${driver.name}`);
            }).catch((err) => {
                showNotification("❌ حدث خطأ", true);
            });
            
            driver.disabled = disable;
            renderDriversGrid();
        }
        
        function editDriverName(driverId) {
            const driver = drivers.find(d => d.id === driverId);
            if (!driver) return;
            const newName = prompt("أدخل الاسم الجديد:", driver.name);
            if (newName && newName.trim()) {
                database.ref('drivers/' + driverId).update({ name: newName });
                driver.name = newName;
                renderDriversGrid();
                loadTrips();
                showNotification(`✅ تم تغيير الاسم إلى ${newName}`);
            }
        }
        
        function editDriverId(driverId) {
            const driver = drivers.find(d => d.id === driverId);
            if (!driver) return;
            const currentNum = driver.id.replace('driver_', '');
            const newNum = prompt("أدخل الرقم الجديد:", currentNum);
            if (newNum && !isNaN(newNum)) {
                const newId = "driver_" + newNum;
                database.ref('drivers/' + driverId).once('value').then(s => {
                    const data = s.val();
                    if (data) database.ref('drivers/' + newId).set(data);
                    database.ref('drivers/' + driverId).remove();
                    driver.id = newId;
                    renderDriversGrid();
                    loadTrips();
                    showNotification(`✅ تم تغيير الرقم إلى ${newNum}`);
                });
            }
        }
        
        function deleteDriver(driverId) {
            if (!confirm("هل أنت متأكد من حذف هذا السائق؟")) return;
            const driver = drivers.find(d => d.id === driverId);
            database.ref('drivers/' + driverId).remove();
            drivers = drivers.filter(d => d.id !== driverId);
            renderDriversGrid();
            loadTrips();
            showNotification(`🗑 تم حذف ${driver.name}`);
        }
        
        function focusOnMap(driverId) {
            const driver = drivers.find(d => d.id === driverId);
            if (driver && driver.lat && driver.lng && map) {
                map.setView([driver.lat, driver.lng], 13);
                showNotification(`📍 تم التركيز على ${driver.name}`);
            }
        }
        
        function initMap() {
            map = L.map('map').setView([36.75, 10.22], 12);
            L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                attribution: '© OpenStreetMap'
            }).addTo(map);
        }
        
        function updateMarkers() {
            if (markers.length) {
                markers.forEach(m => map.removeLayer(m));
                markers = [];
            }
            drivers.forEach(driver => {
                if (driver.lat && driver.lng) {
                    const isOnline = driver.isOnline === true;
                    const isRiding = driver.onTrip === true;
                    const isDisabled = driver.disabled === true;
                    
                    let color = '#95a5a6';
                    if (isDisabled) color = '#2c3e50';
                    else if (isRiding) color = '#e74c3c';
                    else if (isOnline) color = '#2ecc71';
                    
                    const marker = L.marker([driver.lat, driver.lng]).bindPopup(`
                        <b>${driver.name}</b><br>
                        الحالة: ${isDisabled ? 'معطل' : (isRiding ? 'في رحلة' : (isOnline ? '🟢 متصل' : '🔴 غير متصل'))}<br>
                        الأرباح: ${formatNumber(driver.earnings || 0)} د.ت
                    `);
                    marker.addTo(map);
                    markers.push(marker);
                }
            });
        }
        
        function renderDriversGrid() {
            const container = document.getElementById('driversGrid');
            container.innerHTML = '';
            
            if (drivers.length === 0) {
                container.innerHTML = `
                    <div class="empty-drivers">
                        <i class="fas fa-users-slash"></i>
                        <p>لا يوجد سائقين</p>
                        <button id="addFirstDriverBtn" class="btn-success" style="margin-top:15px;">إضافة سائق أول</button>
                    </div>
                `;
                document.getElementById('addFirstDriverBtn').onclick = addDriver;
                return;
            }
            
            drivers.forEach(driver => {
                const isDisabled = driver.disabled === true;
                const isRiding = driver.onTrip === true;
                const isOnline = driver.isOnline === true;
                const driverCode = driver.id.replace('driver_', '');
                
                let statusText = isDisabled ? 'معطل' : (isRiding ? '⚠️ في رحلة' : (isOnline ? '🟢 متصل' : '🔴 غير متصل'));
                let statusClass = '';
                if (isDisabled) statusClass = 'status-disabled';
                else if (isRiding) statusClass = 'status-riding';
                else if (isOnline) statusClass = 'status-online';
                else statusClass = 'status-offline';
                
                let cardClass = 'driver-card';
                if (isDisabled) cardClass += ' disabled';
                else if (isRiding) cardClass += ' riding';
                else if (isOnline) cardClass += ' online';
                
                let codeColor = '#3498db';
                if (isDisabled) codeColor = '#2c3e50';
                else if (isRiding) codeColor = '#e74c3c';
                else if (isOnline) codeColor = '#2ecc71';
                
                const card = document.createElement('div');
                card.className = cardClass;
                card.innerHTML = `
                    <div class="driver-top-row">
                        <div class="driver-code" style="background:${codeColor};">
                            <i class="fas fa-id-card"></i> ${driverCode}
                        </div>
                        <div class="driver-status ${statusClass}">${statusText}</div>
                    </div>
                    
                    <div class="driver-name-row">
                        <div class="driver-name">
                            ${driver.name}
                        </div>
                    </div>
                    
                    <div class="driver-details">
                        <div class="driver-detail">
                            <span>📍 الموقع:</span>
                            <span>${driver.lat ? driver.lat.toFixed(5) : 'غير معروف'}</span>
                        </div>
                        <div class="driver-detail">
                            <span>🗺️ الطول:</span>
                            <span>${driver.lng ? driver.lng.toFixed(5) : 'غير معروف'}</span>
                        </div>
                        <div class="driver-detail">
                            <span>📏 المسافة:</span>
                            <span>${formatNumber(driver.distance || 0)} km</span>
                        </div>
                        <div class="driver-detail">
                            <span>💰 الأرباح:</span>
                            <span>${formatNumber(driver.earnings || 0)} د.ت</span>
                        </div>
                    </div>
                    
                    <div class="driver-actions">
                        <button class="btn-primary" onclick="focusOnMap('${driver.id}')"><i class="fas fa-map-marker-alt"></i> التركيز</button>
                        <button class="btn-info" onclick="editDriverName('${driver.id}')"><i class="fas fa-user-edit"></i> تغيير الاسم</button>
                        <button class="btn-info" onclick="editDriverId('${driver.id}')"><i class="fas fa-id-card"></i> تغيير الرقم</button>
                        ${isDisabled ? 
                            `<button class="btn-success" onclick="toggleDisable('${driver.id}', false)"><i class="fas fa-check"></i> تفعيل</button>` :
                            `<button class="btn-dark" onclick="toggleDisable('${driver.id}', true)"><i class="fas fa-ban"></i> تعطيل</button>`
                        }
                        <button class="btn-danger" onclick="deleteDriver('${driver.id}')"><i class="fas fa-trash"></i> حذف</button>
                    </div>
                    
                    <div class="driver-link">
                        <i class="fas fa-link"></i> ?id=${driverCode}
                        ${isOnline ? ' <span style="color:#2ecc71;">🟢</span>' : ' <span style="color:#95a5a6;">🔴</span>'}
                    </div>
                `;
                container.appendChild(card);
            });
            
            document.getElementById('totalDrivers').innerText = drivers.length;
            document.getElementById('driversCount').innerHTML = `(${drivers.length})`;
            
            const driverSelect = document.getElementById('driverFilterSelect');
            driverSelect.innerHTML = '<option value="all">👨‍✈️ جميع السائقين</option>';
            drivers.forEach(driver => {
                const displayNum = driver.id.replace('driver_', '');
                driverSelect.innerHTML += `<option value="${driver.id}">👤 ${driver.name} (${displayNum})</option>`;
            });
        }
        
        async function loadTrips() {
            const tripsRef = database.ref('driver-trips');
            const snapshot = await tripsRef.once('value');
            const data = snapshot.val();
            allTrips = [];
            
            if (data) {
                Object.keys(data).forEach(driverId => {
                    const driverTrips = data[driverId];
                    if (driverTrips && typeof driverTrips === 'object') {
                        Object.keys(driverTrips).forEach(tripId => {
                            const trip = driverTrips[tripId];
                            const driver = drivers.find(d => d.id === driverId);
                            allTrips.push({
                                id: tripId,
                                driverId: driverId,
                                driverName: driver ? driver.name : driverId,
                                amount: trip.amount || 0,
                                distance: trip.distance || 0,
                                duration: trip.duration || 0,
                                timestamp: trip.timestamp || trip.completedAt
                            });
                        });
                    }
                });
            }
            
            allTrips.sort((a, b) => new Date(b.timestamp) - new Date(a.timestamp));
            displayTrips();
        }
        
        function formatDuration(seconds) {
            if (!seconds) return '0 دقيقة';
            const mins = Math.floor(seconds / 60);
            if (mins < 60) return `${mins} دقيقة`;
            const hours = Math.floor(mins / 60);
            return `${hours} ساعة ${mins % 60} دقيقة`;
        }
        
        function displayTrips() {
            const container = document.getElementById('tripsContainer');
            const driverFilter = document.getElementById('driverFilterSelect').value;
            const dateFilter = document.getElementById('dateFilter').value;
            
            let filteredTrips = [...allTrips];
            
            if (driverFilter !== 'all') {
                filteredTrips = filteredTrips.filter(t => t.driverId === driverFilter);
            }
            
            if (dateFilter) {
                filteredTrips = filteredTrips.filter(t => {
                    const tripDate = new Date(t.timestamp).toISOString().split('T')[0];
                    return tripDate === dateFilter;
                });
            }
            
            if (filteredTrips.length === 0) {
                let message = driverFilter !== 'all' ? 'لا توجد رحلات مسجلة لهذا السائق' : 'لا توجد رحلات مسجلة';
                if (dateFilter) message += ` في تاريخ ${convertToDisplayDate(dateFilter)}`;
                container.innerHTML = `<div class="no-trips">📭 ${message}</div>`;
                return;
            }
            
            let selectedDriverName = "جميع السائقين";
            let selectedDriverCode = "";
            if (driverFilter !== 'all') {
                const selectedDriver = drivers.find(d => d.id === driverFilter);
                if (selectedDriver) {
                    selectedDriverName = selectedDriver.name;
                    selectedDriverCode = driverFilter.replace('driver_', '');
                }
            }
            
            let totalAmount = 0;
            let totalDistance = 0;
            
            let tableHtml = `
                <div class="driver-header-badge">
                    <div><i class="fas fa-motorcycle"></i> <strong>${selectedDriverName}</strong></div>
                    ${selectedDriverCode ? `<div><i class="fas fa-id-card"></i> كود: ${selectedDriverCode}</div>` : ''}
                    <div><i class="fas fa-chart-line"></i> عدد الرحلات: ${filteredTrips.length}</div>
                    ${dateFilter ? `<div><i class="fas fa-calendar-day"></i> التاريخ: ${convertToDisplayDate(dateFilter)}</div>` : ''}
                </div>
                <table class="trips-table">
                    <thead>
                        <tr><th>#</th><th>السائق</th><th>المسافة</th><th>المدة</th><th>السعر</th><th>التاريخ</th></tr>
                    </thead>
                    <tbody>
            `;
            
            filteredTrips.forEach((trip, index) => {
                totalAmount += trip.amount;
                totalDistance += trip.distance;
                tableHtml += `
                    <tr>
                        <td>${index + 1}</td>
                        <td>${trip.driverName}</td>
                        <td>${formatNumber(trip.distance)} كم<\/td>
                        <td>${formatDuration(trip.duration)}<\/td>
                        <td style="color:#2ecc71; font-weight:bold;">${formatNumber(trip.amount)} د.ت<\/td>
                        <td>${formatDateWithAmPm(trip.timestamp)}<\/td>
                    </tr>
                `;
            });
            
            tableHtml += `
                    </tbody>
                    <tfoot style="background:#f8f9fa; font-weight:bold;">
                        <tr><td colspan="2">📊 الإجمالي:<\/td><td>📏 ${formatNumber(totalDistance)} كم<\/td><td><\/td><td>💰 ${formatNumber(totalAmount)} د.ت<\/td><td><\/td></tr>
                    </tfoot>
                </table>
            `;
            
            container.innerHTML = tableHtml;
        }
        
        // ============================================================
        // NEW: Listen for live-drivers updates (REAL TIME LOCATION)
        // ============================================================
        function listenForLiveDrivers() {
            database.ref('live-drivers').on('value', (snapshot) => {
                const data = snapshot.val();
                liveDriversData = data || {};
                
                // Update each driver with live data
                drivers.forEach(driver => {
                    const liveData = liveDriversData[driver.id];
                    if (liveData) {
                        // Update location from live data
                        if (liveData.latitude) {
                            driver.lat = liveData.latitude;
                        }
                        if (liveData.longitude) {
                            driver.lng = liveData.longitude;
                        }
                        // Update online status
                        driver.isOnline = liveData.status === 'online' || liveData.status === 'riding';
                        // Update status
                        if (liveData.status === 'riding') {
                            driver.onTrip = true;
                            driver.status = 'في رحلة';
                        } else if (liveData.status === 'online') {
                            driver.onTrip = false;
                            driver.status = 'متصل';
                        } else if (liveData.status === 'offline') {
                            driver.isOnline = false;
                            driver.onTrip = false;
                            driver.status = 'غير متصل';
                        }
                        // Update earnings and distance from live data
                        if (liveData.distance !== undefined) {
                            driver.distance = liveData.distance;
                        }
                        if (liveData.price !== undefined) {
                            driver.earnings = liveData.price;
                        }
                    } else {
                        // Driver not in live-drivers -> offline
                        driver.isOnline = false;
                        driver.onTrip = false;
                        if (!driver.disabled) {
                            driver.status = 'غير متصل';
                        }
                    }
                });
                
                // Re-render the UI
                renderDriversGrid();
                updateMarkers();
                console.log('📍 Live drivers updated:', Object.keys(liveDriversData).length, 'drivers online');
            });
        }
        
        function loadDrivers() {
            database.ref('drivers').on('value', (snapshot) => {
                const data = snapshot.val();
                drivers = [];
                if (data) {
                    Object.keys(data).forEach(id => {
                        const isActive = data[id].active;
                        const isDisabled = isActive === false;
                        
                        // Check if driver has live data
                        const liveData = liveDriversData[id] || {};
                        const isOnline = liveData.status === 'online' || liveData.status === 'riding';
                        const onTrip = liveData.status === 'riding';
                        
                        drivers.push({
                            id: id,
                            name: data[id].name || id,
                            disabled: isDisabled,
                            status: isDisabled ? 'معطل' : (isOnline ? (onTrip ? 'في رحلة' : 'متصل') : 'غير متصل'),
                            distance: liveData.distance || data[id].distance || 0,
                            earnings: liveData.price || data[id].earnings || 0,
                            speed: 60,
                            location: 'تونس',
                            onTrip: onTrip,
                            isOnline: isOnline,
                            lat: liveData.latitude || data[id].latitude || 36.8065,
                            lng: liveData.longitude || data[id].longitude || 10.1815
                        });
                    });
                }
                renderDriversGrid();
                updateMarkers();
                loadTrips();
            });
        }
        
        function addDriver() {
            const name = prompt("اسم السائق:");
            if (!name) return;
            const number = prompt("رقم السائق (مثال: 5):");
            if (!number || isNaN(number)) return;
            const driverId = "driver_" + number;
            database.ref('drivers/' + driverId).set({
                name: name,
                active: true,
                status: 'متاح',
                earnings: 0,
                lastUpdate: new Date().toISOString()
            });
            showNotification(`✅ تم إضافة السائق ${name} (الرقم: ${number})`);
        }
        
        function resetAllDrivers() {
            if (!confirm("⚠️ هل أنت متأكد؟\n\nهذا سيحذف كل الأرباح والمسافات فقط.\nالسائقين المعطلين سيبقون معطلين.\n\nهل تريد المتابعة؟")) return;
            
            drivers.forEach(driver => {
                database.ref('drivers/' + driver.id).update({
                    earnings: 0,
                    distance: 0
                });
                driver.earnings = 0;
                driver.distance = 0;
            });
            
            renderDriversGrid();
            loadTrips();
            showNotification("✅ تم إعادة تعيين الأرباح والمسافات فقط");
        }
        
        function setupFilters() {
            document.querySelectorAll('.filter-btn').forEach(btn => {
                btn.onclick = () => {
                    document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
                    btn.classList.add('active');
                    const filter = btn.dataset.filter;
                    let filtered = [...drivers];
                    if (filter === 'available') {
                        filtered = drivers.filter(d => !d.disabled && d.isOnline && !d.onTrip);
                    } else if (filter === 'trip') {
                        filtered = drivers.filter(d => d.onTrip);
                    } else if (filter === 'disabled') {
                        filtered = drivers.filter(d => d.disabled);
                    }
                    const container = document.getElementById('driversGrid');
                    container.innerHTML = '';
                    filtered.forEach(driver => {
                        const isDisabled = driver.disabled === true;
                        const isRiding = driver.onTrip === true;
                        const isOnline = driver.isOnline === true;
                        const driverCode = driver.id.replace('driver_', '');
                        
                        let statusText = isDisabled ? 'معطل' : (isRiding ? '⚠️ في رحلة' : (isOnline ? '🟢 متصل' : '🔴 غير متصل'));
                        let statusClass = '';
                        if (isDisabled) statusClass = 'status-disabled';
                        else if (isRiding) statusClass = 'status-riding';
                        else if (isOnline) statusClass = 'status-online';
                        else statusClass = 'status-offline';
                        
                        let cardClass = 'driver-card';
                        if (isDisabled) cardClass += ' disabled';
                        else if (isRiding) cardClass += ' riding';
                        else if (isOnline) cardClass += ' online';
                        
                        let codeColor = '#3498db';
                        if (isDisabled) codeColor = '#2c3e50';
                        else if (isRiding) codeColor = '#e74c3c';
                        else if (isOnline) codeColor = '#2ecc71';
                        
                        const card = document.createElement('div');
                        card.className = cardClass;
                        card.innerHTML = `
                            <div class="driver-top-row">
                                <div class="driver-code" style="background:${codeColor};"><i class="fas fa-id-card"></i> ${driverCode}</div>
                                <div class="driver-status ${statusClass}">${statusText}</div>
                            </div>
                            <div class="driver-name-row">
                                <div class="driver-name">${driver.name}</div>
                            </div>
                            <div class="driver-details">
                                <div class="driver-detail"><span>📍 الموقع:</span><span>${driver.lat ? driver.lat.toFixed(5) : 'غير معروف'}</span></div>
                                <div class="driver-detail"><span>🗺️ الطول:</span><span>${driver.lng ? driver.lng.toFixed(5) : 'غير معروف'}</span></div>
                                <div class="driver-detail"><span>📏 المسافة:</span><span>${formatNumber(driver.distance || 0)} km</span></div>
                                <div class="driver-detail"><span>💰 الأرباح:</span><span>${formatNumber(driver.earnings || 0)} د.ت</span></div>
                            </div>
                            <div class="driver-actions">
                                <button class="btn-primary" onclick="focusOnMap('${driver.id}')"><i class="fas fa-map-marker-alt"></i> التركيز</button>
                                <button class="btn-info" onclick="editDriverName('${driver.id}')"><i class="fas fa-user-edit"></i> تغيير الاسم</button>
                                <button class="btn-info" onclick="editDriverId('${driver.id}')"><i class="fas fa-id-card"></i> تغيير الرقم</button>
                                ${isDisabled ? 
                                    `<button class="btn-success" onclick="toggleDisable('${driver.id}', false)"><i class="fas fa-check"></i> تفعيل</button>` :
                                    `<button class="btn-dark" onclick="toggleDisable('${driver.id}', true)"><i class="fas fa-ban"></i> تعطيل</button>`
                                }
                                <button class="btn-danger" onclick="deleteDriver('${driver.id}')"><i class="fas fa-trash"></i> حذف</button>
                            </div>
                            <div class="driver-link"><i class="fas fa-link"></i> ?id=${driverCode}</div>
                        `;
                        container.appendChild(card);
                    });
                    
                    document.getElementById('totalDrivers').innerText = filtered.length;
                    document.getElementById('driversCount').innerHTML = `(${filtered.length})`;
                };
            });
        }
        
        window.onload = () => {
            initMap();
            loadDrivers();
            
            // ============================================================
            // NEW: Start listening for live drivers
            // ============================================================
            listenForLiveDrivers();
            
            setupFilters();
            
            document.getElementById('addFirstDriverBtn').onclick = addDriver;
            document.getElementById('resetDriversBtn').onclick = resetAllDrivers;
            document.getElementById('archiveAndClearBtn').onclick = archiveAndClearAllTrips;
            document.getElementById('toggleArchiveBtn').onclick = toggleArchive;
            document.getElementById('viewArchiveBtn').onclick = viewArchive;
            document.getElementById('applyArchiveFilterBtn').onclick = applyArchiveFilter;
            document.getElementById('driverFilterSelect').onchange = displayTrips;
            document.getElementById('dateFilter').onchange = displayTrips;
            document.getElementById('archiveDriverFilter').addEventListener('keypress', function(e) {
                if (e.key === 'Enter') applyArchiveFilter();
            });
            
            const todayTunisia = getTunisiaDate();
            document.getElementById('dateFilter').value = todayTunisia;
            
            console.log("✅ Dashboard ready!");
            console.log("🔒 When you disable a driver, they stay disabled forever!");
            console.log("💰 Reset button only resets earnings and distance, not driver status!");
            console.log("📍 Listening for live driver locations...");
        };
    </script>
</body>
</html>
