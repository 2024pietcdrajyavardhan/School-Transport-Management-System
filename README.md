<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>School Transport Management System</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <script>
        if (localStorage.getItem('isLoggedIn') !== 'true') {
            window.location.href = 'login.html';
        }
    </script>

    <style>
        :root {
            --primary: #2c3e50;
            --secondary: #34495e;
            --accent: #3498db;
            --light-bg: #f5f7fa;
            --white: #ffffff;
            --border: #ddd;
            --success: #27ae60;
            --danger: #e74c3c;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            display: flex;
            min-height: 100vh;
            background-color: var(--light-bg);
            color: #333;
        }

        /* --- Sidebar Navigation --- */
        .sidebar {
            width: 250px;
            background-color: var(--primary);
            color: var(--white);
            position: fixed;
            height: 100%;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
        }

        .sidebar h2 {
            padding: 20px;
            text-align: center;
            border-bottom: 1px solid var(--secondary);
            font-size: 1.2rem;
        }

        .sidebar ul {
            list-style: none;
            flex: 1;
        }

        .sidebar ul li a {
            display: block;
            padding: 15px 20px;
            color: #bdc3c7;
            text-decoration: none;
            transition: 0.3s;
            border-left: 4px solid transparent;
        }

        .sidebar ul li a:hover {
            background-color: var(--secondary);
            color: var(--white);
            border-left: 4px solid var(--accent);
        }

        .sidebar ul li a i {
            margin-right: 10px;
            width: 20px;
        }

        /* Logout Button Style */
        .logout-link {
            border-top: 1px solid var(--secondary);
            margin-top: auto; /* Pushes to bottom */
            background-color: #243342;
        }
        .logout-link:hover {
            background-color: var(--danger) !important;
            border-left: 4px solid #c0392b !important;
        }

        /* --- Main Content Area --- */
        .main-content {
            margin-left: 250px;
            flex: 1;
            padding: 30px;
        }

        section {
            background: var(--white);
            padding: 25px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
            margin-bottom: 40px; /* Space between sections */
            border-top: 4px solid var(--accent);
        }

        h2.section-title {
            margin-bottom: 20px;
            color: var(--primary);
            border-bottom: 2px solid var(--light-bg);
            padding-bottom: 10px;
        }

        /* --- Dashboard Cards --- */
        .dashboard-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
        }

        .card {
            background: var(--white);
            border: 1px solid var(--border);
            padding: 20px;
            border-radius: 8px;
            text-align: center;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
        }

        .card h3 { font-size: 2.5rem; color: var(--accent); margin-bottom: 5px; }
        .card p { color: #7f8c8d; font-weight: bold; }
        .card i { font-size: 2rem; margin-bottom: 10px; color: var(--primary); }

        /* --- Tables --- */
        table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 20px;
        }

        th, td {
            padding: 12px 15px;
            text-align: left;
            border-bottom: 1px solid var(--border);
        }

        th {
            background-color: var(--light-bg);
            font-weight: 600;
            color: var(--primary);
        }

        tr:hover { background-color: #f9f9f9; }

        /* --- Buttons --- */
        .btn {
            padding: 8px 12px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 0.9rem;
            color: white;
            text-decoration: none;
            display: inline-block;
            margin-right: 5px;
        }

        .btn-add { background-color: var(--accent); margin-bottom: 15px; }
        .btn-edit { background-color: #f39c12; }
        .btn-delete { background-color: var(--danger); }
        .btn-save { background-color: var(--success); width: 100%; margin-top: 10px; padding: 10px; }

        /* --- Forms --- */
        .form-container {
            background-color: var(--light-bg);
            padding: 20px;
            border-radius: 6px;
            margin-top: 20px;
        }

        .form-group { margin-bottom: 15px; }
        
        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: 600;
            font-size: 0.9rem;
        }

        .form-group input, .form-group select {
            width: 100%;
            padding: 10px;
            border: 1px solid var(--border);
            border-radius: 4px;
        }

        /* --- Attendance Specific --- */
        .status-badge {
            padding: 4px 8px;
            border-radius: 12px;
            font-size: 0.8rem;
            font-weight: bold;
        }
        .status-yes { background-color: #d5f5e3; color: #27ae60; }
        .status-no { background-color: #fadbd8; color: #e74c3c; }

        /* --- Smooth Scrolling --- */
        html { scroll-behavior: smooth; }
    </style>
</head>
<body>

    <nav class="sidebar">
        <h2><i class="fa-solid fa-bus-simple"></i> School Bus System</h2>
        <ul>
            <li><a href="#dashboard"><i class="fa-solid fa-gauge"></i> Dashboard</a></li>
            <li><a href="#buses"><i class="fa-solid fa-bus"></i> Bus Management</a></li>
            <li><a href="#drivers"><i class="fa-solid fa-id-card"></i> Driver Mgmt</a></li>
            <li><a href="#students"><i class="fa-solid fa-graduation-cap"></i> Student Mgmt</a></li>
            <li><a href="#routes"><i class="fa-solid fa-route"></i> Route Mgmt</a></li>
            <li><a href="#attendance"><i class="fa-solid fa-clipboard-user"></i> Attendance</a></li>
            
            <li><a href="#" id="logoutBtn" class="logout-link"><i class="fa-solid fa-right-from-bracket"></i> Logout</a></li>
        </ul>
    </nav>

    <div class="main-content">
        <div class="container">
            <img src="pietlogo.png" width="1200px" alt="School Logo">
        </div>
        
        <section id="dashboard">
            <h2 class="section-title">Dashboard Overview</h2>
            <div class="dashboard-grid">
                <div class="card">
                    <i class="fa-solid fa-bus"></i>
                    <h3>12</h3>
                    <p>Total Buses</p>
                </div>
                <div class="card">
                    <i class="fa-solid fa-id-card"></i>
                    <h3>15</h3>
                    <p>Total Drivers</p>
                </div>
                <div class="card">
                    <i class="fa-solid fa-graduation-cap"></i>
                    <h3>450</h3>
                    <p>Total Students</p>
                </div>
                <div class="card">
                    <i class="fa-solid fa-route"></i>
                    <h3>12</h3>
                    <p>Active Routes</p>
                </div>
            </div>
        </section>

        <section id="buses">
            <h2 class="section-title">Bus Management</h2>
            <table>
                <thead>
                    <tr>
                        <th>Bus Number</th>
                        <th>Capacity</th>
                        <th>Assigned Driver</th>
                        <th>Actions</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>RJ-01-1234</td>
                        <td>40 Seats</td>
                        <td>Shivam</td>
                        <td>
                            <button class="btn btn-edit"><i class="fa-solid fa-pen"></i></button>
                            <button class="btn btn-delete"><i class="fa-solid fa-trash"></i></button>
                        </td>
                    </tr>
                    <tr>
                        <td>RJ-16-5678</td>
                        <td>32 Seats</td>
                        <td>Ankit</td>
                        <td>
                            <button class="btn btn-edit"><i class="fa-solid fa-pen"></i></button>
                            <button class="btn btn-delete"><i class="fa-solid fa-trash"></i></button>
                        </td>
                    </tr>
                </tbody>
            </table>

            <div class="form-container">
                <h3>Add / Edit Bus</h3>
                <div class="form-group">
                    <label>Bus Number</label>
                    <input type="text" placeholder="e.g. DL-01-XXXX">
                </div>
                <div class="form-group">
                    <label>Capacity</label>
                    <input type="number" placeholder="e.g. 40">
                </div>
                <div class="form-group">
                    <label>Assign Driver</label>
                    <select>
                        <option>Select Driver...</option>
                        <option>Shivam</option>
                        <option>Ankit</option>
                    </select>
                </div>
                <button class="btn btn-save">Save Bus Details</button>
            </div>
        </section>

        <section id="drivers">
            <h2 class="section-title">Driver Management</h2>
            <table>
                <thead>
                    <tr>
                        <th>Driver Name</th>
                        <th>Phone</th>
                        <th>Assigned Bus</th>
                        <th>Actions</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>Ankit</td>
                        <td>+91 98765xxxxx</td>
                        <td>RJ-01-1234</td>
                        <td>
                            <button class="btn btn-edit"><i class="fa-solid fa-pen"></i></button>
                            <button class="btn btn-delete"><i class="fa-solid fa-trash"></i></button>
                        </td>
                    </tr>
                </tbody>
            </table>
            
            <div class="form-container">
                <h3>Add New Driver</h3>
                <div class="form-group">
                    <label>Full Name</label>
                    <input type="text" placeholder="Driver Name">
                </div>
                <div class="form-group">
                    <label>Phone Number</label>
                    <input type="tel" placeholder="Mobile Number">
                </div>
                <button class="btn btn-save">Add Driver</button>
            </div>
        </section>

        <section id="students">
            <h2 class="section-title">Student Management</h2>
            <table>
                <thead>
                    <tr>
                        <th>Student Name</th>
                        <th>Class</th>
                        <th>Pickup Point</th>
                        <th>Bus</th>
                        <th>Actions</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>Rajyavardhan</td>
                        <td>12th A</td>
                        <td>Sector 10</td>
                        <td>RJ-01-1234</td>
                        <td>
                            <button class="btn btn-edit"><i class="fa-solid fa-pen"></i></button>
                            <button class="btn btn-delete"><i class="fa-solid fa-trash"></i></button>
                        </td>
                    </tr>
                </tbody>
            </table>

             <div class="form-container">
                <h3>Add Student</h3>
                <div class="form-group">
                    <label>Student Name</label>
                    <input type="text">
                </div>
                <div class="form-group">
                    <label>Pickup Point</label>
                    <input type="text">
                </div>
                <button class="btn btn-save">Register Student</button>
            </div>
        </section>

        <section id="routes">
            <h2 class="section-title">Route Management</h2>
            <table>
                <thead>
                    <tr>
                        <th>Route Name</th>
                        <th>Assigned Bus</th>
                        <th>Stops</th>
                        <th>Actions</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>Morning Route A</td>
                        <td>RJ-01-1234</td>
                        <td>Kumbha Marg -> Sector 10 -> School</td>
                        <td>
                            <button class="btn btn-edit"><i class="fa-solid fa-pen"></i></button>
                            <button class="btn btn-delete"><i class="fa-solid fa-trash"></i></button>
                        </td>
                    </tr>
                </tbody>
            </table>

            <div class="form-container">
                <h3>Create Route</h3>
                <div class="form-group">
                    <label>Route Name</label>
                    <input type="text" placeholder="e.g. Route A">
                </div>
                <div class="form-group">
                    <label>Stops (Comma Separated)</label>
                    <input type="text" placeholder="e.g. Stop 1, Stop 2, Stop 3">
                </div>
                <button class="btn btn-save">Create Route</button>
            </div>
        </section>

        <section id="attendance">
            <h2 class="section-title">Daily Attendance</h2>
            
            <div style="margin-bottom: 20px;">
                <label style="font-weight: bold;">Select Bus Route:</label>
                <select style="padding: 8px; border-radius: 4px; border: 1px solid #ddd;">
                    <option>Select a bus...</option>
                    <option>RJ-01-1234 (Morning Route A)</option>
                    <option>RJ-16-5678 (Evening Route B)</option>
                </select>
                <button class="btn btn-add" style="margin-left: 10px;">Load List</button>
            </div>

            <table>
                <thead>
                    <tr>
                        <th>Student Name</th>
                        <th>Pickup Status</th>
                        <th>Drop Status</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>Rajyavardhan</td>
                        <td><input type="checkbox" checked> <span class="status-badge status-yes">Yes</span></td>
                        <td><input type="checkbox"> <span class="status-badge status-no">No</span></td>
                    </tr>
                    <tr>
                        <td>Kartik M.</td>
                        <td><input type="checkbox" checked> <span class="status-badge status-yes">Yes</span></td>
                        <td><input type="checkbox" checked> <span class="status-badge status-yes">Yes</span></td>
                    </tr>
                </tbody>
            </table>
            <button class="btn btn-save">Submit Attendance</button>
        </section>
        
        <div style="margin-top: 50px; border-top: 1px solid #ddd; padding-top: 20px;">
            <h2>Developed by Rajyavardhan Singh</h2>
            <div>Managed by Ankit Choudhary and Shivam Sharma</div>
        </div>
    </div>
    
    <script>
        document.getElementById('logoutBtn').addEventListener('click', function(e) {
            e.preventDefault(); // Stop the link from jumping
            
            // 1. Clear the login flag
            localStorage.removeItem('isLoggedIn');
            localStorage.removeItem('user');

            // 2. Redirect back to login page
            window.location.href = 'login.html';
        });
    </script>

</body>
</html>
