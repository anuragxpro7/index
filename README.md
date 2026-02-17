<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Driving Licence Details - Madhya Pradesh</title>

<style>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    background-color: #f5f7fa; /* Clean light background */
}

/* HEADER */
.header {
    background: white;
    padding: 10px 15px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 2px solid #01579b;
}

.header-right {
    text-align: right;
    font-size: 12px;
    font-weight: bold;
    color: #333;
}

.state-btn {
    background: #4caf50;
    color: white;
    padding: 4px 10px;
    border-radius: 4px;
    display: inline-block;
    margin-top: 5px;
    font-size: 11px;
}

/* BARS */
.blue-bar {
    background: #01579b;
    color: white;
    text-align: center;
    padding: 12px;
    font-weight: bold;
    font-size: 14px;
}

.cyan-bar {
    background: #00bcd4;
    color: white;
    text-align: center;
    padding: 8px;
    font-size: 12px;
    font-weight: bold;
}

/* CARD */
.card {
    margin: 15px;
    background: white;
    border-radius: 6px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    overflow: hidden;
}

.card-title {
    background: #01579b;
    color: white;
    padding: 12px;
    text-align: center;
    font-weight: bold;
    font-size: 15px;
}

.row {
    display: flex;
    border-bottom: 1px solid #eee;
    padding: 12px 15px;
    font-size: 14px;
}

.label {
    width: 45%;
    color: #666;
    font-weight: bold;
}

.value {
    width: 55%;
    color: #000;
    font-weight: bold;
}

.status-active {
    color: #2e7d32;
}

/* FOOTER */
footer {
    background: #03a9f4;
    color: white;
    padding: 15px;
    margin-top: 20px;
}

.footer-branding {
    display: flex;
    align-items: center;
    gap: 10px;
}

.nic-logo-text {
    background: white;
    color: #01579b;
    padding: 3px 6px;
    font-weight: bold;
    border-radius: 3px;
}
</style>
</head>

<body>

<div class="header">
    <div>
        <strong style="color:#01579b; font-size:18px;">Sarthi</strong><br>
        <small>Parivahan Sewa</small>
    </div>

    <div class="header-right">
        DATE: <span id="liveDate"></span><br>
        TIME: <span id="liveTime"></span><br>
        <span class="state-btn">Madhya Pradesh</span>
    </div>
</div>

<div class="blue-bar">TRANSPORT DEPARTMENT, GOVERNMENT OF MADHYA PRADESH</div>
<div class="cyan-bar">DRIVING LICENCE INFORMATION</div>

<div class="card">
    <div class="card-title">CURRENT DL STATUS</div>

    <div class="row">
        <div class="label">Licence No:</div>
        <div class="value">MH40 20080016058</div>
    </div>

    <div class="row">
        <div class="label">Holder Name:</div>
        <div class="value">DEVANAND NETAM</div>
    </div>

    <div class="row">
        <div class="label">Father's Name:</div>
        <div class="value">BAHADAR SINGH NETAM</div>
    </div>

    <div class="row">
        <div class="label">Date of Birth:</div>
        <div class="value">24-OCT-1976</div>
    </div>

    <div class="row">
        <div class="label">Date of Issue:</div>
        <div class="value">15-JUL-1999</div>
    </div>

    <div class="row">
        <div class="label">Validity (NT):</div>
        <div class="value">18-DEC-2035</div>
    </div>

    <div class="row">
        <div class="label">Validity (TR):</div>
        <div class="value">18-DEC-2030</div>
    </div>

    <div class="row" style="border-bottom:none;">
        <div class="label">Licence Status:</div>
        <div class="value status-active">ACTIVE / OPERATIONAL</div>
    </div>
</div>

<footer>
    <div class="footer-branding">
        <div class="nic-logo-text">NIC</div>
        <div><strong>Digital India</strong></div>
    </div>
</footer>

<script>
function updateDateTime() {
    const now = new Date();

    document.getElementById("liveDate").innerText =
        now.toLocaleDateString('en-GB');

    document.getElementById("liveTime").innerText =
        now.toLocaleTimeString('en-IN', { hour12: true });
}

updateDateTime();
setInterval(updateDateTime, 1000);
</script>

</body>
</html>
