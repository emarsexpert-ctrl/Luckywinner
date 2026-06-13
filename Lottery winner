<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lottery Winner Portal</title>
    <style>
        :root {
            --primary: #112233;
            --secondary: #1f3a60;
            --accent: #ffcc00;
            --dark: #1a1a1a;
            --light: #f7f9fc;
            --success: #2e7d32;
            --danger: #c62828;
            --gray: #627d98;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--light);
            color: var(--dark);
            padding-bottom: 60px;
        }

        header {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            padding: 30px 20px;
            text-align: center;
            box-shadow: 0 4px 10px rgba(0,0,0,0.15);
            border-bottom: 4px solid var(--accent);
        }

        header h1 {
            font-weight: bold;
            font-size: 2.2rem;
            margin-bottom: 5px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        header p {
            font-size: 1.1rem;
            font-weight: normal;
            opacity: 0.95;
        }

        .container {
            width: 92%;
            max-width: 500px;
            margin: 25px auto;
        }

        .card {
            background: white;
            border-radius: 16px;
            padding: 24px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.05);
            margin-bottom: 20px;
            border: 1px solid #eaeaea;
        }

        h2 {
            margin-bottom: 18px;
            color: var(--primary);
            font-size: 1.3rem;
            font-weight: 700;
            border-bottom: 2px solid #f0f4f8;
            padding-bottom: 8px;
        }

        h3 {
            font-size: 1rem;
            color: var(--secondary);
            margin-bottom: 10px;
            font-weight: 600;
        }

        /* Forms */
        .input-group {
            margin-bottom: 16px;
        }

        label {
            display: block;
            margin-bottom: 6px;
            font-weight: 600;
            font-size: 0.85rem;
            color: #444;
        }

        input, textarea {
            width: 100%;
            padding: 12px 14px;
            border: 1px solid #dcdcdc;
            border-radius: 8px;
            font-size: 0.95rem;
            outline: none;
            background-color: #fafafa;
            transition: all 0.2s;
        }

        textarea {
            resize: none;
            height: 70px;
        }

        input:focus, textarea:focus {
            border-color: var(--secondary);
            background-color: #fff;
            box-shadow: 0 0 0 3px rgba(31, 58, 96, 0.1);
        }

        button {
            width: 100%;
            padding: 14px;
            background: linear-gradient(135deg, var(--secondary), var(--primary));
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 700;
            cursor: pointer;
            box-shadow: 0 4px 12px rgba(31, 58, 96, 0.2);
        }

        button:active {
            transform: scale(0.98);
        }

        .switch-link {
            text-align: center;
            margin-top: 18px;
            font-size: 0.9rem;
            color: #666;
        }

        .switch-link span {
            color: var(--secondary);
            font-weight: 600;
            cursor: pointer;
            text-decoration: underline;
        }

        /* Dashboard Wallet */
        .balance-box {
            background: linear-gradient(135deg, #f0f4f8, #e1e8f0);
            padding: 20px;
            border-radius: 12px;
            text-align: center;
            margin-bottom: 20px;
            border: 1px solid #d2ddeb;
        }

        .balance-label {
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: var(--gray);
            font-weight: 700;
        }

        .balance-amount {
            font-size: 2.4rem;
            font-weight: 800;
            color: var(--success);
            margin: 5px 0 15px 0;
            letter-spacing: -0.5px;
        }

        .withdraw-btn {
            background: linear-gradient(135deg, #2c3e50, #3498db);
            box-shadow: 0 4px 12px rgba(52, 152, 219, 0.2);
        }

        /* Info Grid / Table Data */
        .info-table {
            width: 100%;
            margin-bottom: 15px;
            border-collapse: collapse;
        }

        .info-table td {
            padding: 8px 0;
            font-size: 0.9rem;
            border-bottom: 1px dashed #eee;
        }

        .info-table td.label {
            color: #666;
            font-weight: 500;
            width: 40%;
        }

        .info-table td.value {
            color: var(--dark);
            font-weight: 600;
            text-align: right;
        }

        /* Progress Bar Component */
        .progress-container {
            background-color: #eee;
            border-radius: 10px;
            margin: 10px 0 5px 0;
            overflow: hidden;
            width: 100%;
        }

        .progress-bar {
            background: linear-gradient(90deg, var(--accent), var(--success));
            height: 12px;
            width: 65%;
            border-radius: 10px;
        }

        /* Checklist Component */
        .checklist-item {
            display: flex;
            align-items: center;
            margin-bottom: 10px;
            font-size: 0.9rem;
        }

        .badge {
            display: inline-block;
            padding: 3px 8px;
            font-size: 0.75rem;
            font-weight: bold;
            border-radius: 4px;
            margin-right: 10px;
        }

        .badge.done { background-color: #e8f5e9; color: var(--success); }
        .badge.pending { background-color: #fff3e0; color: #ef6c00; }

        .hidden { display: none !important; }

        .logout-btn {
            background: transparent;
            color: #777;
            border: 1px solid #ccc;
            margin-top: 20px;
            box-shadow: none;
            font-weight: 500;
            padding: 10px;
        }
    </style>
</head>
<body>

    <header>
        <h1><b>Lottery Winner</b></h1>
        <p>You are our lucky winner 🏆</p>
    </header>

    <div class="container">
        
        <!-- AUTHENTICATION SECTION -->
        <div id="auth-section" class="card">
            <!-- Login Form -->
            <div id="login-form">
                <h2>Secure Member Login</h2>
                <div class="input-group">
                    <label>Account Username</label>
                    <input type="text" id="login-username" placeholder="Username">
                </div>
                <div class="input-group">
                    <label>Password</label>
                    <input type="password" id="login-password" placeholder="••••••••">
                </div>
                <button onclick="login()">Sign In to Dashboard</button>
                <p class="switch-link">New to the network? <span onclick="toggleAuth(false)">Open an Account</span></p>
            </div>

            <!-- Register Form -->
            <div id="register-form" class="hidden">
                <h2>Open Secure Account</h2>
                <div class="input-group">
                    <label>Create Username</label>
                    <input type="text" id="reg-username" placeholder="e.g. JohnDoe1">
                </div>
                <div class="input-group">
                    <label>Secure Password</label>
                    <input type="password" id="reg-password" placeholder="Password">
                </div>
                <div class="input-group">
                    <label>Email Address</label>
                    <input type="email" id="reg-email" placeholder="name@example.com">
                </div>
                <div class="input-group">
                    <label>Phone Number</label>
                    <input type="tel" id="reg-phone" placeholder="e.g. +1 234 567 8900">
                </div>
                <div class="input-group">
                    <label>Residential Address</label>
                    <textarea id="reg-address" placeholder="Street, City, State/Province, Country"></textarea>
                </div>
                <button onclick="register()">Activate Account & Claim Payout</button>
                <p class="switch-link">Already registered? <span onclick="toggleAuth(true)">Sign In</span></p>
            </div>
        </div>

        <!-- MAIN DASHBOARD -->
        <div id="dashboard-section" class="card hidden">
            <h2>Winner Terminal: <span id="user-display" style="color: var(--secondary);">Player</span></h2>
            
            <!-- Wallet Section -->
            <div class="balance-box">
                <div class="balance-label">Available Wallet Balance</div>
                <div class="balance-amount" id="balance-display">$50,000.00</div>
                <button class="withdraw-btn" onclick="triggerWithdrawal()">Withdraw Funds</button>
            </div>

            <!-- Winner Profile Information -->
            <div style="margin-top: 20px;">
                <h3>Official Prize Details</h3>
                <table class="info-table">
                    <tr>
                        <td class="label">Registered Email:</td>
                        <td class="value" id="dash-email">Loading...</td>
                    </tr>
                    <tr>
                        <td class="label">Phone Record:</td>
                        <td class="value" id="dash-phone">Loading...</td>
                    </tr>
                    <tr>
                        <td class="label">Delivery Address:</td>
                        <td class="value" id="dash-address">Loading...</td>
                    </tr>
                    <tr>
                        <td class="label">Ticket Status:</td>
                        <td class="value" style="color: var(--success);">Validated & Confirmed</td>
                    </tr>
                </table>
            </div>

            <!-- Verification Progress Tracking -->
            <div style="margin-top: 20px; background: #fafafa; padding: 15px; border-radius: 8px; border: 1px solid #eee;">
                <h3>Security Clearance Progress</h3>
                <div class="progress-container">
                    <div class="progress-bar"></div>
                </div>
                <div style="display: flex; justify-content: space-between; font-size: 0.8rem; color: #666; margin-top: 5px;">
                    <span>Stage 2: Escrow Review</span>
                    <span>65% Complete</span>
                </div>
            </div>

            <!-- Claims Manager Checklist -->
            <div style="margin-top: 25px;">
                <h3>Claims Manager Checklist</h3>
                
                <div class="checklist-item">
                    <span class="badge done">✓ Done</span>
                    <span style="color: #555;">Initial Draw Matching & Identification</span>
                </div>
                <div class="checklist-item">
                    <span class="badge done">✓ Done</span>
                    <span style="color: #555;">Winner Profile Registration Details</span>
                </div>
                <div class="checklist-item">
                    <span class="badge pending">⧗ Pending</span>
                    <span style="color: #555;">Tax Clearance Certificate Approval</span>
                </div>
                <div class="checklist-item">
                    <span class="badge pending">⧗ Pending</span>
                    <span style="color: #555;">Final Disbursement Sign-off</span>
                </div>
            </div>

            <button class="logout-btn" onclick="logout()">Secure Log Out</button>
        </div>

    </div>

    <script>
        let currentUser = null;

        function toggleAuth(showLogin) {
            if (showLogin) {
                document.getElementById('login-form').classList.remove('hidden');
                document.getElementById('register-form').classList.add('hidden');
            } else {
                document.getElementById('login-form').classList.add('hidden');
                document.getElementById('register-form').classList.remove('hidden');
            }
        }

        function register() {
            const user = document.getElementById('reg-username').value.trim();
            const pass = document.getElementById('reg-password').value.trim();
            const email = document.getElementById('reg-email').value.trim();
            const phone = document.getElementById('reg-phone').value.trim();
            const address = document.getElementById('reg-address').value.trim();

            if (!user || !pass || !email || !phone || !address) {
                alert("All registration fields are required to verify your prize identity.");
                return;
            }

            if (localStorage.getItem(user)) {
                alert("This username is already registered inside our network.");
                return;
            }

            // Save the comprehensive payload to localStorage
            const userData = {
                password: pass,
                balance: 50000,
                email: email,
                phone: phone,
                address: address
            };

            localStorage.setItem(user, JSON.stringify(userData));
            alert("Account data submitted successfully! Syncing winner profile...");
            setupSession(user, userData);
        }

        function login() {
            const user = document.getElementById('login-username').value.trim();
            const pass = document.getElementById('login-password').value.trim();

            if (!user || !pass) {
                alert("Please fill in both login fields.");
                return;
            }

            const storedData = localStorage.getItem(user);
            if (!storedData) {
                alert("Account credentials not found.");
                return;
            }

            const userData = JSON.parse(storedData);
            if (userData.password !== pass) {
                alert("Invalid security password provided.");
                return;
            }

            setupSession(user, userData);
        }

        function setupSession(username, userData) {
            currentUser = username;
            document.getElementById('user-display').textContent = username;
            updateBalanceDisplay(userData.balance);

            // Populate dashboard table with user variables
            document.getElementById('dash-email').textContent = userData.email || 'N/A';
            document.getElementById('dash-phone').textContent = userData.phone || 'N/A';
            document.getElementById('dash-address').textContent = userData.address || 'N/A';

            document.getElementById('auth-section').classList.add('hidden');
            document.getElementById('dashboard-section').classList.remove('hidden');
            
            // Clear inputs
            document.getElementById('login-username').value = "";
            document.getElementById('login-password').value = "";
            document.getElementById('reg-username').value = "";
            document.getElementById('reg-password').value = "";
            document.getElementById('reg-email').value = "";
            document.getElementById('reg-phone').value = "";
            document.getElementById('reg-address').value = "";
        }

        function updateBalanceDisplay(amount) {
            document.getElementById('balance-display').textContent = "$" + amount.toLocaleString('en-US', { minimumFractionDigits: 2 });
        }

        function triggerWithdrawal() {
            const button = document.querySelector('.withdraw-btn');
            const originalText = button.textContent;
            
            button.textContent = "Connecting to Secure Gateway...";
            button.style.opacity = "0.7";
            button.disabled = true;

            setTimeout(() => {
                button.textContent = "Verifying Account Status...";
                
                setTimeout(() => {
                    alert("Security Notice:\nYour account profile is currently undergoing standard Stage 2 introductory clearance. Fast-track wallet withdrawals will be unlocked after your Tax Clearance Certificate Approval finishes. Please review the checklist below.");
                    button.textContent = originalText;
                    button.style.opacity = "1";
                    button.disabled = false;
                }, 1500);

            }, 1200);
        }

        function logout() {
            currentUser = null;
            document.getElementById('dashboard-section').classList.add('hidden');
            document.getElementById('auth-section').classList.remove('hidden');
            toggleAuth(true);
        }
    </script>
</body>
</html>
