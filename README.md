!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Trainer Attendance Dashboard</title>

    <style>
        /* ==============================
           GLOBAL
        ============================== */

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "Segoe UI", Arial, sans-serif;
        }

        :root {
            --bg: #070b14;
            --sidebar: #0b1020;
            --card: #101827;
            --card2: #131e30;
            --border: #1e3049;
            --primary: #00e5ff;
            --secondary: #7c3aed;
            --green: #00e676;
            --red: #ff3d71;
            --yellow: #ffc107;
            --text: #f1f5f9;
            --muted: #8b9bb4;
        }

        body {
            background:
                radial-gradient(circle at 10% 10%, rgba(0,229,255,0.08), transparent 25%),
                radial-gradient(circle at 90% 90%, rgba(124,58,237,0.10), transparent 30%),
                var(--bg);
            color: var(--text);
            min-height: 100vh;
        }

        button,
        input,
        select {
            font-family: inherit;
        }

        /* ==============================
           LAYOUT
        ============================== */

        .app {
            display: flex;
            min-height: 100vh;
        }

        /* ==============================
           SIDEBAR
        ============================== */

        .sidebar {
            width: 250px;
            background: rgba(11,16,32,0.96);
            border-right: 1px solid var(--border);
            padding: 25px 18px;
            position: fixed;
            height: 100vh;
            left: 0;
            top: 0;
            z-index: 100;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 5px 10px 35px;
        }

        .logo-icon {
            width: 42px;
            height: 42px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 21px;
            box-shadow: 0 0 25px rgba(0,229,255,0.25);
        }

        .logo h2 {
            font-size: 17px;
            letter-spacing: 1px;
        }

        .logo span {
            color: var(--primary);
        }

        .menu-title {
            color: #52627a;
            font-size: 11px;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            padding: 10px;
            margin-bottom: 8px;
        }

        .nav-item {
            display: flex;
            align-items: center;
            gap: 13px;
            padding: 13px 14px;
            margin-bottom: 6px;
            color: var(--muted);
            border-radius: 10px;
            cursor: pointer;
            transition: 0.3s;
        }

        .nav-item:hover,
        .nav-item.active {
            color: white;
            background: linear-gradient(
                90deg,
                rgba(0,229,255,0.13),
                rgba(124,58,237,0.12)
            );
            border-left: 3px solid var(--primary);
        }

        .nav-icon {
            width: 22px;
            text-align: center;
        }

        /* ==============================
           MAIN
        ============================== */

        .main {
            margin-left: 250px;
            width: calc(100% - 250px);
            padding: 25px 30px;
        }

        /* ==============================
           TOPBAR
        ============================== */

        .topbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 28px;
        }

        .page-title h1 {
            font-size: 28px;
            margin-bottom: 5px;
        }

        .page-title p {
            color: var(--muted);
            font-size: 13px;
        }

        .profile {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .notification {
            width: 40px;
            height: 40px;
            border: 1px solid var(--border);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            background: var(--card);
            cursor: pointer;
        }

        .notification:hover {
            color: var(--primary);
            border-color: var(--primary);
        }

        .avatar {
            width: 42px;
            height: 42px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--secondary), var(--primary));
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
        }

        /* ==============================
           STAT CARDS
        ============================== */

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 18px;
            margin-bottom: 25px;
        }

        .stat-card {
            background: linear-gradient(
                145deg,
                rgba(16,24,39,0.95),
                rgba(12,20,35,0.95)
            );
            border: 1px solid var(--border);
            border-radius: 15px;
            padding: 20px;
            position: relative;
            overflow: hidden;
            transition: 0.3s;
        }

        .stat-card:hover {
            transform: translateY(-3px);
            border-color: rgba(0,229,255,0.4);
            box-shadow: 0 10px 30px rgba(0,0,0,0.25);
        }

        .stat-card::after {
            content: "";
            position: absolute;
            width: 90px;
            height: 90px;
            right: -25px;
            bottom: -35px;
            border-radius: 50%;
            background: var(--primary);
            opacity: 0.05;
        }

        .stat-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .stat-label {
            color: var(--muted);
            font-size: 13px;
        }

        .stat-icon {
            width: 40px;
            height: 40px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            background: rgba(0,229,255,0.08);
            color: var(--primary);
            font-size: 19px;
        }

        .stat-value {
            font-size: 28px;
            font-weight: 700;
            margin-top: 13px;
        }

        .stat-info {
            color: var(--muted);
            font-size: 11px;
            margin-top: 6px;
        }

        /* ==============================
           CONTENT GRID
        ============================== */

        .content-grid {
            display: grid;
            grid-template-columns: 1.8fr 1fr;
            gap: 20px;
        }

        .panel {
            background: rgba(16,24,39,0.92);
            border: 1px solid var(--border);
            border-radius: 16px;
            overflow: hidden;
        }

        .panel-header {
            padding: 20px;
            border-bottom: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 15px;
        }

        .panel-title h2 {
            font-size: 17px;
        }

        .panel-title p {
            color: var(--muted);
            font-size: 11px;
            margin-top: 5px;
        }

        /* ==============================
           FILTERS
        ============================== */

        .filters {
            padding: 15px 20px;
            display: grid;
            grid-template-columns: 1.5fr 1fr 1fr;
            gap: 10px;
            border-bottom: 1px solid var(--border);
        }

        .input-group {
            position: relative;
        }

        .input-group input,
        .input-group select {
            width: 100%;
            background: #0b1321;
            border: 1px solid var(--border);
            color: white;
            padding: 11px 12px;
            border-radius: 9px;
            outline: none;
            font-size: 12px;
        }

        .input-group input:focus,
        .input-group select:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 2px rgba(0,229,255,0.07);
        }

        select option {
            background: #101827;
        }

        /* ==============================
           TABLE
        ============================== */

        .table-container {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
        }

        th {
            text-align: left;
            padding: 13px 20px;
            color: #63748c;
            font-size: 10px;
            text-transform: uppercase;
            letter-spacing: 1px;
            white-space: nowrap;
        }

        td {
            padding: 15px 20px;
            border-top: 1px solid rgba(30,48,73,0.6);
            font-size: 12px;
            white-space: nowrap;
        }

        tbody tr {
            transition: 0.2s;
        }

        tbody tr:hover {
            background: rgba(0,229,255,0.025);
        }

        .student {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .student-avatar {
            width: 34px;
            height: 34px;
            border-radius: 9px;
            display: flex;
            align-items: center;
            justify-content: center;
            background: linear-gradient(135deg, #1d4ed8, #7c3aed);
            font-size: 11px;
            font-weight: bold;
        }

        .student-name {
            font-weight: 600;
        }

        .student-id {
            color: var(--muted);
            font-size: 10px;
            margin-top: 2px;
        }

        .batch-badge {
            color: #a5b4fc;
            background: rgba(99,102,241,0.1);
            padding: 5px 9px;
            border-radius: 20px;
            font-size: 10px;
        }

        /* ==============================
           ATTENDANCE BUTTONS
        ============================== */

        .attendance-buttons {
            display: flex;
            gap: 6px;
        }

        .attendance-btn {
            border: 1px solid var(--border);
            background: #0b1321;
            color: #718198;
            padding: 7px 10px;
            border-radius: 7px;
            font-size: 10px;
            cursor: pointer;
            transition: 0.2s;
        }

        .attendance-btn.present:hover,
        .attendance-btn.present.selected {
            background: rgba(0,230,118,0.12);
            color: var(--green);
            border-color: var(--green);
        }

        .attendance-btn.absent:hover,
        .attendance-btn.absent.selected {
            background: rgba(255,61,113,0.12);
            color: var(--red);
            border-color: var(--red);
        }

        /* ==============================
           PERCENTAGE
        ============================== */

        .percentage {
            display: flex;
            align-items: center;
            gap: 8px;
            min-width: 100px;
        }

        .progress {
            width: 55px;
            height: 5px;
            background: #1c2a3f;
            border-radius: 10px;
            overflow: hidden;
        }

        .progress-bar {
            height: 100%;
            background: linear-gradient(90deg, var(--primary), #00ffa3);
            border-radius: 10px;
        }

        /* ==============================
           RIGHT PANEL
        ============================== */

        .batch-list {
            padding: 15px 20px;
        }

        .batch-item {
            margin-bottom: 18px;
        }

        .batch-info {
            display: flex;
            justify-content: space-between;
            margin-bottom: 7px;
        }

        .batch-name {
            font-size: 12px;
            font-weight: 600;
        }

        .batch-percent {
            font-size: 11px;
            color: var(--primary);
        }

        .batch-progress {
            height: 7px;
            background: #1b283b;
            border-radius: 10px;
            overflow: hidden;
        }

        .batch-progress div {
            height: 100%;
            border-radius: 10px;
            background: linear-gradient(90deg, var(--secondary), var(--primary));
        }

        /* ==============================
           DONUT
        ============================== */

        .chart-box {
            padding: 25px 20px;
            display: flex;
            justify-content: center;
        }

        .donut {
            width: 170px;
            height: 170px;
            border-radius: 50%;
            background:
                conic-gradient(
                    var(--green) var(--present-degree),
                    var(--red) 0
                );
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            box-shadow: 0 0 35px rgba(0,229,255,0.06);
        }

        .donut::before {
            content: "";
            position: absolute;
            width: 120px;
            height: 120px;
            border-radius: 50%;
            background: var(--card);
        }

        .donut-content {
            position: relative;
            z-index: 1;
            text-align: center;
        }

        .donut-value {
            font-size: 25px;
            font-weight: 700;
        }

        .donut-label {
            color: var(--muted);
            font-size: 10px;
        }

        .legend {
            display: flex;
            justify-content: center;
            gap: 20px;
            padding-bottom: 20px;
        }

        .legend-item {
            display: flex;
            align-items: center;
            gap: 7px;
            font-size: 10px;
            color: var(--muted);
        }

        .legend-dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
        }

        .dot-green {
            background: var(--green);
        }

        .dot-red {
            background: var(--red);
        }

        /* ==============================
           BUTTON
        ============================== */

        .save-btn {
            background: linear-gradient(135deg, var(--primary), #0099ff);
            border: none;
            color: #001018;
            padding: 10px 16px;
            border-radius: 8px;
            font-weight: 700;
            font-size: 11px;
            cursor: pointer;
            transition: 0.3s;
        }

        .save-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 7px 20px rgba(0,229,255,0.25);
        }

        /* ==============================
           TOAST
        ============================== */

        .toast {
            position: fixed;
            right: 25px;
            bottom: 25px;
            background: #101c2d;
            border: 1px solid var(--green);
            color: white;
            padding: 14px 18px;
            border-radius: 10px;
            box-shadow: 0 10px 35px rgba(0,0,0,0.4);
            transform: translateY(100px);
            opacity: 0;
            transition: 0.3s;
            z-index: 999;
            font-size: 12px;
        }

        .toast.show {
            transform: translateY(0);
            opacity: 1;
        }

        /* ==============================
           MOBILE
        ============================== */

        .mobile-menu {
            display: none;
            width: 40px;
            height: 40px;
            border: 1px solid var(--border);
            border-radius: 9px;
            background: var(--card);
            color: white;
            cursor: pointer;
        }

        @media(max-width: 1100px) {
            .stats-grid {
                grid-template-columns: repeat(2, 1fr);
            }

            .content-grid {
                grid-template-columns: 1fr;
            }
        }

        @media(max-width: 800px) {
            .sidebar {
                transform: translateX(-100%);
                transition: 0.3s;
            }

            .sidebar.open {
                transform: translateX(0);
            }

            .main {
                margin-left: 0;
                width: 100%;
                padding: 20px 15px;
            }

            .mobile-menu {
                display: block;
            }

            .topbar {
                align-items: flex-start;
            }

            .topbar-left {
                display: flex;
                gap: 12px;
                align-items: flex-start;
            }

            .filters {
                grid-template-columns: 1fr;
            }
        }

        @media(max-width: 550px) {
            .stats-grid {
                grid-template-columns: 1fr;
            }

            .page-title h1 {
                font-size: 21px;
            }

            .profile .notification {
                display: none;
            }
        }
    </style>
</head>

<body>

<div class="app">

    <!-- ================= SIDEBAR ================= -->

    <aside class="sidebar" id="sidebar">

        <div class="logo">
            <div class="logo-icon">⚡</div>
            <h2>Attend<span>IQ</span></h2>
        </div>

        <div class="menu-title">Management</div>

        <div class="nav-item active">
            <div class="nav-icon">▦</div>
            Dashboard
        </div>

        <div class="nav-item">
            <div class="nav-icon">👥</div>
            Students
        </div>

        <div class="nav-item">
            <div class="nav-icon">◫</div>
            Batches
        </div>

        <div class="nav-item">
            <div class="nav-icon">✓</div>
            Attendance
        </div>

        <div class="nav-item">
            <div class="nav-icon">◴</div>
            Reports
        </div>

        <div class="menu-title">System</div>

        <div class="nav-item">
            <div class="nav-icon">⚙</div>
            Settings
        </div>

        <div class="nav-item">
            <div class="nav-icon">?</div>
            Help Center
        </div>

    </aside>


    <!-- ================= MAIN ================= -->

    <main class="main">

        <!-- TOP BAR -->

        <div class="topbar">

            <div class="topbar-left">

                <button class="mobile-menu" onclick="toggleSidebar()">
                    ☰
                </button>

                <div class="page-title">
                    <h1>Attendance Dashboard</h1>
                    <p>Monitor and manage daily student attendance</p>
                </div>

            </div>

            <div class="profile">

                <div class="notification">
                    🔔
                </div>

                <div class="avatar">
                    TM
                </div>

            </div>

        </div>


        <!-- ================= STATISTICS ================= -->

        <section class="stats-grid">

            <div class="stat-card">

                <div class="stat-top">
                    <div class="stat-label">Total Students</div>
                    <div class="stat-icon">👥</div>
                </div>

                <div class="stat-value" id="totalStudents">
                    0
                </div>

                <div class="stat-info">
                    Registered across all batches
                </div>

            </div>


            <div class="stat-card">

                <div class="stat-top">
                    <div class="stat-label">Present Today</div>
                    <div class="stat-icon">✓</div>
                </div>

                <div class="stat-value" id="presentCount">
                    0
                </div>

                <div class="stat-info">
                    Students marked present
                </div>

            </div>


            <div class="stat-card">

                <div class="stat-top">
                    <div class="stat-label">Absent Today</div>
                    <div class="stat-icon">!</div>
                </div>

                <div class="stat-value" id="absentCount">
                    0
                </div>

                <div class="stat-info">
                    Students marked absent
                </div>

            </div>


            <div class="stat-card">

                <div class="stat-top">
                    <div class="stat-label">Attendance Rate</div>
                    <div class="stat-icon">%</div>
                </div>

                <div class="stat-value" id="attendanceRate">
                    0%
                </div>

                <div class="stat-info">
                    Overall attendance today
                </div>

            </div>

        </section>


        <!-- ================= CONTENT ================= -->

        <section class="content-grid">


            <!-- ================= LEFT PANEL ================= -->

            <div class="panel">

                <div class="panel-header">

                    <div class="panel-title">
                        <h2>Daily Attendance</h2>
                        <p>Mark attendance for your students</p>
                    </div>

                    <button class="save-btn" onclick="saveAttendance()">
                        💾 Save Attendance
                    </button>

                </div>


                <!-- FILTERS -->

                <div class="filters">

                    <div class="input-group">
                        <input
                            type="text"
                            id="searchInput"
                            placeholder="🔍 Search student..."
                            oninput="renderStudents()"
                        >
                    </div>

                    <div class="input-group">
                        <select id="batchFilter" onchange="renderStudents()">
                            <option value="All">All Batches</option>
                            <option value="B01">B01 - Web Development</option>
                            <option value="B02">B02 - Data Science</option>
                            <option value="B03">B03 - UI/UX Design</option>
                        </select>
                    </div>

                    <div class="input-group">
                        <input
                            type="date"
                            id="dateFilter"
                            onchange="renderStudents()"
                        >
                    </div>

                </div>


                <!-- TABLE -->

                <div class="table-container">

                    <table>

                        <thead>
                            <tr>
                                <th>Student</th>
                                <th>Batch</th>
                                <th>Attendance</th>
                                <th>Percentage</th>
                            </tr>
                        </thead>

                        <tbody id="studentTable">
                        </tbody>

                    </table>

                </div>

            </div>


            <!-- ================= RIGHT PANEL ================= -->

            <div>

                <!-- OVERALL CHART -->

                <div class="panel">

                    <div class="panel-header">

                        <div class="panel-title">
                            <h2>Today's Overview</h2>
                            <p>Present vs absent students</p>
                        </div>

                    </div>

                    <div class="chart-box">

                        <div
                            class="donut"
                            id="donut"
                            style="--present-degree: 0deg;"
                        >

                            <div class="donut-content">

                                <div
                                    class="donut-value"
                                    id="donutValue"
                                >
                                    0%
                                </div>

                                <div class="donut-label">
                                    Attendance
                                </div>

                            </div>

                        </div>

                    </div>

                    <div class="legend">

                        <div class="legend-item">
                            <div class="legend-dot dot-green"></div>
                            Present
                        </div>

                        <div class="legend-item">
                            <div class="legend-dot dot-red"></div>
                            Absent
                        </div>

                    </div>

                </div>


                <!-- BATCH PERFORMANCE -->

                <div class="panel" style="margin-top:20px;">

                    <div class="panel-header">

                        <div class="panel-title">
                            <h2>Batch Performance</h2>
                            <p>Attendance by batch</p>
                        </div>

                    </div>

                    <div class="batch-list" id="batchList">
                    </div>

                </div>

            </div>

        </section>

    </main>

</div>


<!-- TOAST -->

<div class="toast" id="toast">
    Attendance saved successfully!
</div>


<script>

    /* ==========================================
       STUDENT DATA
    ========================================== */

    const students = [

        {
            id: "ST001",
            name: "Arun Kumar",
            batch: "B01",
            batchName: "Web Development"
        },

        {
            id: "ST002",
            name: "Priya Sharma",
            batch: "B01",
            batchName: "Web Development"
        },

        {
            id: "ST003",
            name: "Rahul Raj",
            batch: "B01",
            batchName: "Web Development"
        },

        {
            id: "ST004",
            name: "Sneha Reddy",
            batch: "B01",
            batchName: "Web Development"
        },

        {
            id: "ST005",
            name: "Vikram Singh",
            batch: "B02",
            batchName: "Data Science"
        },

        {
            id: "ST006",
            name: "Anjali Nair",
            batch: "B02",
            batchName: "Data Science"
        },

        {
            id: "ST007",
            name: "Karthik S",
            batch: "B02",
            batchName: "Data Science"
        },

        {
            id: "ST008",
            name: "Meena Devi",
            batch: "B02",
            batchName: "Data Science"
        },

        {
            id: "ST009",
            name: "Adithya Mohan",
            batch: "B03",
            batchName: "UI/UX Design"
        },

        {
            id: "ST010",
            name: "Divya Joseph",
            batch: "B03",
            batchName: "UI/UX Design"
        },

        {
            id: "ST011",
            name: "Sanjay Kumar",
            batch: "B03",
            batchName: "UI/UX Design"
        },

        {
            id: "ST012",
            name: "Keerthana P",
            batch: "B03",
            batchName: "UI/UX Design"
        }

    ];


    /* ==========================================
       INITIALIZE DATE
    ========================================== */

    const today = new Date();

    const todayString =
        today.getFullYear() +
        "-" +
        String(today.getMonth() + 1).padStart(2, "0") +
        "-" +
        String(today.getDate()).padStart(2, "0");

    document.getElementById("dateFilter").value = todayString;


    /* ==========================================
       LOAD ATTENDANCE
    ========================================== */

    let attendance =
        JSON.parse(localStorage.getItem("attendanceData")) || {};


    /* ==========================================
       GET ATTENDANCE KEY
    ========================================== */

    function getKey(studentId, date) {

        return date + "_" + studentId;

    }


    /* ==========================================
       GET STUDENT ATTENDANCE
    ========================================== */

    function getAttendance(studentId, date) {

        const key = getKey(studentId, date);

        return attendance[key] || null;

    }


    /* ==========================================
       SET ATTENDANCE
    ========================================== */

    function setAttendance(studentId, status) {

        const date =
            document.getElementById("dateFilter").value;

        const key =
            getKey(studentId, date);

        attendance[key] = status;

        localStorage.setItem(
            "attendanceData",
            JSON.stringify(attendance)
        );

        renderStudents();
        updateDashboard();

    }


    /* ==========================================
       CALCULATE STUDENT PERCENTAGE
    ========================================== */

    function calculatePercentage(studentId) {

        let present = 0;
        let total = 0;

        Object.keys(attendance).forEach(key => {

            if (key.endsWith("_" + studentId)) {

                total++;

                if (attendance[key] === "Present") {
                    present++;
                }

            }

        });

        if (total === 0) {
            return 0;
        }

        return Math.round((present / total) * 100);

    }


    /* ==========================================
       GET INITIALS
    ========================================== */

    function initials(name) {

        return name
            .split(" ")
            .map(word => word[0])
            .join("")
            .substring(0, 2)
            .toUpperCase();

    }


    /* ==========================================
       RENDER STUDENTS
    ========================================== */

    function renderStudents() {

        const search =
            document.getElementById("searchInput")
            .value
            .toLowerCase();

        const batch =
            document.getElementById("batchFilter")
            .value;

        const date =
            document.getElementById("dateFilter")
            .value;

        const table =
            document.getElementById("studentTable");

        table.innerHTML = "";


        const filteredStudents =
            students.filter(student => {

                const matchesSearch =
                    student.name
                    .toLowerCase()
                    .includes(search) ||
                    student.id
                    .toLowerCase()
                    .includes(search);

                const matchesBatch =
                    batch === "All" ||
                    student.batch === batch;

                return matchesSearch && matchesBatch;

            });


        filteredStudents.forEach(student => {

            const status =
                getAttendance(student.id, date);

            const percentage =
                calculatePercentage(student.id);

            const row =
                document.createElement("tr");


            row.innerHTML = `

                <td>

                    <div class="student">

                        <div class="student-avatar">
                            ${initials(student.name)}
                        </div>

                        <div>
                            <div class="student-name">
                                ${student.name}
                            </div>

                            <div class="student-id">
                                ${student.id}
                            </div>
                        </div>

                    </div>

                </td>


                <td>

                    <span class="batch-badge">
                        ${student.batch}
                    </span>

                </td>


                <td>

                    <div class="attendance-buttons">

                        <button
                            class="attendance-btn present
                            ${status === "Present" ? "selected" : ""}"
                            onclick="setAttendance('${student.id}', 'Present')"
                        >
                            ✓ Present
                        </button>

                        <button
                            class="attendance-btn absent
                            ${status === "Absent" ? "selected" : ""}"
                            onclick="setAttendance('${student.id}', 'Absent')"
                        >
                            ✕ Absent
                        </button>

                    </div>

                </td>


                <td>

                    <div class="percentage">

                        <div class="progress">

                            <div
                                class="progress-bar"
                                style="width:${percentage}%"
                            ></div>

                        </div>

                        <span>${percentage}%</span>

                    </div>

                </td>

            `;

            table.appendChild(row);

        });


        updateDashboard();

    }


    /* ==========================================
       UPDATE DASHBOARD
    ========================================== */

    function updateDashboard() {

        const date =
            document.getElementById("dateFilter").value;

        let present = 0;
        let absent = 0;


        students.forEach(student => {

            const status =
                getAttendance(student.id, date);

            if (status === "Present") {
                present++;
            }

            if (status === "Absent") {
                absent++;
            }

        });


        const totalMarked =
            present + absent;


        const rate =
            totalMarked === 0
                ? 0
                : Math.round((present / totalMarked) * 100);


        document.getElementById(
            "totalStudents"
        ).textContent = students.length;


        document.getElementById(
            "presentCount"
        ).textContent = present;


        document.getElementById(
            "absentCount"
        ).textContent = absent;


        document.getElementById(
            "attendanceRate"
        ).textContent = rate + "%";


        document.getElementById(
            "donutValue"
        ).textContent = rate + "%";


        const degree =
            (rate / 100) * 360;


        document.getElementById("donut")
            .style
            .setProperty(
                "--present-degree",
                degree + "deg"
            );


        updateBatchPerformance(date);

    }


    /* ==========================================
       BATCH PERFORMANCE
    ========================================== */

    function updateBatchPerformance(date) {

        const batches = {

            B01: {
                name: "Web Development",
                present: 0,
                total: 0
            },

            B02: {
                name: "Data Science",
                present: 0,
                total: 0
            },

            B03: {
                name: "UI/UX Design",
                present: 0,
                total: 0
            }

        };


        students.forEach(student => {

            const status =
                getAttendance(student.id, date);

            if (status) {

                batches[student.batch].total++;

                if (status === "Present") {
                    batches[student.batch].present++;
                }

            }

        });


        const batchList =
            document.getElementById("batchList");

        batchList.innerHTML = "";


        Object.keys(batches).forEach(batchId => {

            const batch =
                batches[batchId];

            const percentage =
                batch.total === 0
                    ? 0
                    : Math.round(
                        (batch.present /
                        batch.total) * 100
                    );


            const item =
                document.createElement("div");

            item.className = "batch-item";


            item.innerHTML = `

                <div class="batch-info">

                    <span class="batch-name">
                        ${batchId} • ${batch.name}
                    </span>

                    <span class="batch-percent">
                        ${percentage}%
                    </span>

                </div>

                <div class="batch-progress">

                    <div
                        style="width:${percentage}%"
                    ></div>

                </div>

            `;


            batchList.appendChild(item);

        });

    }


    /* ==========================================
       SAVE ATTENDANCE
    ========================================== */

    function saveAttendance() {

        localStorage.setItem(
            "attendanceData",
            JSON.stringify(attendance)
        );

        showToast(
            "✓ Attendance saved successfully!"
        );

    }


    /* ==========================================
       TOAST MESSAGE
    ========================================== */

    function showToast(message) {

        const toast =
            document.getElementById("toast");

        toast.textContent = message;

        toast.classList.add("show");

        setTimeout(() => {

            toast.classList.remove("show");

        }, 2500);

    }


    /* ==========================================
       SIDEBAR
    ========================================== */

    function toggleSidebar() {

        document
            .getElementById("sidebar")
            .classList.toggle("open");

    }


    /* ==========================================
       NAVIGATION CLICK EFFECT
    ========================================== */

    document
        .querySelectorAll(".nav-item")
        .forEach(item => {

            item.addEventListener("click", function() {

                document
                    .querySelectorAll(".nav-item")
                    .forEach(nav => {
                        nav.classList.remove("active");
                    });

                this.classList.add("active");

            });

        });


    /* ==========================================
       INITIAL LOAD
    ========================================== */

    renderStudents();
    updateDashboard();

</script>

</body>
</html>
