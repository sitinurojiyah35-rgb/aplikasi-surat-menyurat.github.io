# aplikasi-surat-menyurat.github.io
Surat Rahasia
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistem Pensuratan Sekolah</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .container {
            background: white;
            border-radius: 15px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            overflow: hidden;
            width: 90%;
            max-width: 1000px;
            min-height: 600px;
        }

        .login-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 60px;
            background: white;
            min-height: 600px;
        }

        .login-form {
            background: #f8f9fa;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            width: 400px;
            max-width: 100%;
        }

        .login-form h2 {
            text-align: center;
            color: #333;
            margin-bottom: 30px;
            font-size: 24px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: #555;
            font-weight: 500;
        }

        .form-group input {
            width: 100%;
            padding: 12px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 16px;
            transition: border-color 0.3s;
        }

        .form-group input:focus {
            outline: none;
            border-color: #667eea;
        }

        .btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 12px 30px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            cursor: pointer;
            width: 100%;
            transition: transform 0.2s;
        }

        .btn:hover {
            transform: translateY(-2px);
        }

        .dashboard {
            display: none;
            padding: 30px;
        }

        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            text-align: center;
            margin: -30px -30px 30px -30px;
            border-radius: 15px 15px 0 0;
            position: relative;
        }

        .welcome-message {
            font-size: 18px;
            margin-bottom: 10px;
        }

        .logout-btn {
            position: absolute;
            top: 20px;
            right: 20px;
            background: rgba(255,255,255,0.2);
            color: white;
            padding: 8px 16px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .menu-card {
            background: #f8f9fa;
            border: 2px solid #e9ecef;
            border-radius: 10px;
            padding: 25px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .menu-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            border-color: #667eea;
        }

        .menu-card h3 {
            color: #333;
            margin-bottom: 15px;
            font-size: 20px;
        }

        .menu-card p {
            color: #666;
            line-height: 1.6;
        }

        .form-section {
            display: none;
            background: #f8f9fa;
            padding: 30px;
            border-radius: 10px;
            margin-top: 20px;
        }

        .form-section h3 {
            color: #333;
            margin-bottom: 20px;
            border-bottom: 2px solid #667eea;
            padding-bottom: 10px;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-bottom: 20px;
        }

        .form-row.full-width {
            grid-template-columns: 1fr;
        }

        .form-group textarea {
            width: 100%;
            padding: 12px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 16px;
            min-height: 100px;
            resize: vertical;
        }

        .file-input {
            position: relative;
            display: inline-block;
            cursor: pointer;
            width: 100%;
        }

        .file-input input[type="file"] {
            position: absolute;
            left: -9999px;
        }

        .file-input-label {
            display: block;
            padding: 12px;
            border: 2px dashed #ddd;
            border-radius: 8px;
            text-align: center;
            color: #666;
            transition: all 0.3s;
        }

        .file-input-label:hover {
            border-color: #667eea;
            color: #667eea;
        }

        .back-btn {
            background: #6c757d;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            margin-right: 10px;
        }

        .submit-btn {
            background: #28a745;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        .wa-link {
            display: inline-block;
            background: #25d366;
            color: white;
            padding: 8px 15px;
            text-decoration: none;
            border-radius: 5px;
            margin-top: 10px;
        }

        .error-message {
            color: #dc3545;
            font-size: 14px;
            margin-top: 5px;
        }

        .success-message {
            color: #28a745;
            font-size: 14px;
            margin-top: 5px;
        }

        @media (max-width: 768px) {
            .form-row {
                grid-template-columns: 1fr;
            }
            
            .login-form {
                padding: 30px 20px;
            }
            
            .login-container {
                padding: 30px 20px;
            }
            
            .dashboard {
                padding: 20px 15px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Login Form -->
        <div class="login-container" id="loginContainer">
            <div class="login-form">
                <h2>🏫 SISTEM PENSURATAN SEKOLAH</h2>
                <form id="loginForm">
                    <div class="form-group">
                        <label for="username">Username:</label>
                        <input type="text" id="username" name="username" required placeholder="Masukkan username">
                    </div>
                    <div class="form-group">
                        <label for="password">Password:</label>
                        <input type="password" id="password" name="password" required placeholder="Masukkan password">
                    </div>
                    <button type="submit" class="btn">LOGIN</button>
                    <div id="errorMessage" class="error-message"></div>
                </form>
            </div>
        </div>

        <!-- Dashboard -->
        <div class="dashboard" id="dashboard">
            <div class="header">
                <button class="logout-btn" onclick="logout()">Logout</button>
                <div class="welcome-message" id="welcomeMessage"></div>
                <h1>SISTEM PENSURATAN/DOKUMEN SEKOLAH</h1>
                <p>PENTING DAN RAHASIA</p>
            </div>

            <!-- Menu untuk Admin 1 & 2 -->
            <div id="adminMenu" class="menu-grid">
                <div class="menu-card" onclick="showSuratInput()">
                    <h3>📝 SURAT INPUT</h3>
                    <p>Input surat baru dengan nomor surat, keterangan, tujuan, dan upload dokumen (PDF, Excel, Word)</p>
                </div>
                <div class="menu-card" onclick="showSuratLembaga()">
                    <h3>📄 SURAT DARI LEMBAGA LAIN</h3>
                    <p>Kelola surat masuk dari lembaga lain dengan nomor surat, keterangan, tujuan, dan upload dokumen</p>
                </div>
                <div class="menu-card" onclick="showPengusulan()">
                    <h3>📋 PENGUSULAN DOKUMEN</h3>
                    <p>Lihat pengusulan dokumen/surat dari Admin 3 & Admin 4 dengan keterangan keperluan dan deadline</p>
                </div>
            </div>

            <!-- Menu untuk Admin 3 & 4 -->
            <div id="userMenu" class="menu-grid" style="display:none;">
                <div class="menu-card" onclick="showUsulanForm()">
                    <h3>📋 BUAT USULAN DOKUMEN</h3>
                    <p>Buat usulan dokumen/surat baru dengan keterangan keperluan dan deadline</p>
                </div>
                <div class="menu-card" onclick="showDownloadArea()">
                    <h3>📥 DOWNLOAD & SIMPAN FILE</h3>
                    <p>Download file dokumen dan surat yang telah disetujui serta simpan file baru</p>
                </div>
            </div>

            <!-- Form Surat Input -->
            <div id="suratInputForm" class="form-section">
                <h3>📝 FORM SURAT INPUT</h3>
                <form id="suratInputFormElement">
                    <div class="form-row">
                        <div class="form-group">
                            <label>Nomor Surat:</label>
                            <input type="text" id="nomorSuratInput" required>
                        </div>
                        <div class="form-group">
                            <label>Tujuan Surat:</label>
                            <input type="text" id="tujuanSuratInput" required>
                        </div>
                    </div>
                    <div class="form-row full-width">
                        <div class="form-group">
                            <label>Keterangan Surat:</label>
                            <textarea id="keteranganSuratInput" placeholder="Masukkan keterangan lengkap surat..." required></textarea>
                        </div>
                    </div>
                    <div class="form-row full-width">
                        <div class="form-group">
                            <label>Upload Surat (PDF, Excel, Word):</label>
                            <div class="file-input">
                                <input type="file" id="fileInput1" accept=".pdf,.doc,.docx,.xls,.xlsx" required>
                                <label for="fileInput1" class="file-input-label" id="fileInput1Label">
                                    📎 Klik untuk upload file atau drag & drop
                                </label>
                            </div>
                        </div>
                    </div>
                    <button type="button" class="back-btn" onclick="showMenu()">Kembali</button>
                    <button type="submit" class="submit-btn">Simpan Surat</button>
                    <div id="suratInputMessage" class="success-message"></div>
                </form>
            </div>

            <!-- Form Surat Lembaga -->
            <div id="suratLembagaForm" class="form-section">
                <h3>📄 FORM SURAT DARI LEMBAGA LAIN</h3>
                <form id="suratLembagaFormElement">
                    <div class="form-row">
                        <div class="form-group">
                            <label>Nomor Surat:</label>
                            <input type="text" id="nomorSuratLembaga" required>
                        </div>
                        <div class="form-group">
                            <label>Tujuan:</label>
                            <input type="text" id="tujuanSuratLembaga" required>
                        </div>
                    </div>
                    <div class="form-row full-width">
                        <div class="form-group">
                            <label>Keterangan Surat:</label>
                            <textarea id="keteranganSuratLembaga" placeholder="Masukkan keterangan surat dari lembaga lain..." required></textarea>
                        </div>
                    </div>
                    <div class="form-row full-width">
                        <div class="form-group">
                            <label>Upload Surat:</label>
                            <div class="file-input">
                                <input type="file" id="fileInput2" accept=".pdf,.doc,.docx,.xls,.xlsx" required>
                                <label for="fileInput2" class="file-input-label" id="fileInput2Label">
                                    📎 Klik untuk upload file atau drag & drop
                                </label>
                            </div>
                        </div>
                    </div>
                    <button type="button" class="back-btn" onclick="showMenu()">Kembali</button>
                    <button type="submit" class="submit-btn">Simpan Surat</button>
                    <div id="suratLembagaMessage" class="success-message"></div>
                </form>
            </div>

            <!-- Form Pengusulan (View untuk Admin 1&2) -->
            <div id="pengUsulanView" class="form-section">
                <h3>📋 DAFTAR PENGUSULAN DOKUMEN</h3>
                <div id="daftarPengusulan">
                    <div style="background: white; padding: 20px; border-radius: 8px; margin-bottom: 15px;">
                        <h4>Usulan #001 - Admin 3</h4>
                        <p><strong>Keterangan Keperluan:</strong> Surat izin kegiatan ekstrakurikuler</p>
                        <p><strong>Deadline:</strong> 25 September 2025</p>
                        <p><strong>Status:</strong> <span style="color: orange;">Menunggu Persetujuan</span></p>
                        <a href="https://wa.me/628123456789?text=Halo Admin 3, mengenai usulan surat izin kegiatan..." class="wa-link" target="_blank">💬 Hubungi via WhatsApp</a>
                    </div>
                    <div style="background: white; padding: 20px; border-radius: 8px; margin-bottom: 15px;">
                        <h4>Usulan #002 - Admin 4</h4>
                        <p><strong>Keterangan Keperluan:</strong> Dokumen laporan keuangan bulanan</p>
                        <p><strong>Deadline:</strong> 30 September 2025</p>
                        <p><strong>Status:</strong> <span style="color: red;">Urgent</span></p>
                        <a href="https://wa.me/628123456788?text=Halo Admin 4, mengenai usulan dokumen laporan keuangan..." class="wa-link" target="_blank">💬 Hubungi via WhatsApp</a>
                    </div>
                </div>
                <button type="button" class="back-btn" onclick="showMenu()">Kembali</button>
            </div>

            <!-- Form Usulan (untuk Admin 3&4) -->
            <div id="usulanForm" class="form-section">
                <h3>📋 FORM USULAN DOKUMEN/SURAT</h3>
                <form id="usulanFormElement">
                    <div class="form-row full-width">
                        <div class="form-group">
                            <label>Keterangan Keperluan:</label>
                            <textarea id="keteranganUsulan" placeholder="Jelaskan keperluan dokumen/surat yang diusulkan..." required></textarea>
                        </div>
                    </div>
                    <div class="form-row">
                        <div class="form-group">
                            <label>Deadline Dokumen:</label>
                            <input type="date" id="deadlineUsulan" required>
                        </div>
                        <div class="form-group">
                            <label>Prioritas:</label>
                            <select id="prioritasUsulan" style="width: 100%; padding: 12px; border: 2px solid #ddd; border-radius: 8px;">
                                <option value="normal">Normal</option>
                                <option value="urgent">Urgent</option>
                                <option value="sangat-urgent">Sangat Urgent</option>
                            </select>
                        </div>
                    </div>
                    <div style="background: #e7f3ff; padding: 15px; border-radius: 8px; margin: 20px 0;">
                        <p><strong>Kontak Admin untuk komunikasi lebih lanjut:</strong></p>
                        <a href="https://wa.me/628123456787?text=Halo Admin, saya ingin mengirim usulan dokumen..." class="wa-link" target="_blank">💬 Hubungi Admin 1</a>
                        <a href="https://wa.me/628123456786?text=Halo Admin, saya ingin mengirim usulan dokumen..." class="wa-link" target="_blank">💬 Hubungi Admin 2</a>
                    </div>
                    <button type="button" class="back-btn" onclick="showUserMenu()">Kembali</button>
                    <button type="submit" class="submit-btn">Kirim Usulan</button>
                    <div id="usulanMessage" class="success-message"></div>
                </form>
            </div>

            <!-- Area Download & Simpan File (untuk Admin 3&4) -->
            <div id="downloadArea" class="form-section">
                <h3>📥 DOWNLOAD & SIMPAN FILE</h3>
                
                <!-- Area Download File yang Tersedia -->
                <div style="background: white; padding: 20px; border-radius: 8px; margin-bottom: 20px;">
                    <h4>📂 File Tersedia untuk Didownload</h4>
                    <div id="downloadList">
                        <div style="border-bottom: 1px solid #eee; padding: 10px 0;">
                            <div style="display: flex; justify-content: space-between; align-items: center;">
                                <div>
                                    <strong>📄 Surat Izin Kegiatan.pdf</strong><br>
                                    <small>Ukuran: 245 KB | Tanggal: 15 Sep 2025</small>
                                </div>
                                <button onclick="downloadFile('surat-izin-kegiatan.pdf')" style="background: #007bff; color: white; border: none; padding: 8px 15px; border-radius: 5px; cursor: pointer; margin-left: 10px;">⬇️ Download</button>
                            </div>
                        </div>
                        <div style="border-bottom: 1px solid #eee; padding: 10px 0;">
                            <div style="display: flex; justify-content: space-between; align-items: center;">
                                <div>
                                    <strong>📊 Template Laporan Bulanan.xlsx</strong><br>
                                    <small>Ukuran: 89 KB | Tanggal: 12 Sep 2025</small>
                                </div>
                                <button onclick="downloadFile('template-laporan.xlsx')" style="background: #007bff; color: white; border: none; padding: 8px 15px; border-radius: 5px; cursor: pointer;">⬇️ Download</button>
                            </div>
                        </div>
                        <div style="padding: 10px 0;">
                            <div style="display: flex; justify-content: space-between; align-items: center;">
                                <div>
                                    <strong>📝 Formulir Pengajuan.docx</strong><br>
                                    <small>Ukuran: 156 KB | Tanggal: 10 Sep 2025</small>
                                </div>
                                <button onclick="downloadFile('formulir-pengajuan.docx')" style="background: #007bff; color: white; border: none; padding: 8px 15px; border-radius: 5px; cursor: pointer;">⬇️ Download</button>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Area Upload File Baru -->
                <div style="background: #f8f9fa; padding: 20px; border-radius: 8px; border: 2px dashed #dee2e6;">
                    <h4>📤 Simpan File Baru</h4>
                    <form id="saveFileForm">
                        <div class="form-row">
                            <div class="form-group">
                                <label>Nama File:</label>
                                <input type="text" id="namaFile" placeholder="Masukkan nama file..." required>
                            </div>
                            <div class="form-group">
                                <label>Kategori:</label>
                                <select id="kategoriFile" style="width: 100%; padding: 12px; border: 2px solid #ddd; border-radius: 8px;">
                                    <option value="surat">Surat</option>
                                    <option value="laporan">Laporan</option>
                                    <option value="formulir">Formulir</option>
                                    <option value="lainnya">Lainnya</option>
                                </select>
                            </div>
                        </div>
                        <div class="form-row full-width">
                            <div class="form-group">
                                <label>Deskripsi File:</label>
                                <textarea id="deskripsiFile" placeholder="Jelaskan isi atau kegunaan file..."></textarea>
                            </div>
                        </div>
                        <div class="form-row full-width">
                            <div class="form-group">
                                <label>Upload File:</label>
                                <div class="file-input">
                                    <input type="file" id="fileInputSave" accept=".pdf,.doc,.docx,.xls,.xlsx,.jpg,.jpeg,.png" required>
                                    <label for="fileInputSave" class="file-input-label" id="fileInputSaveLabel">
                                        📎 Klik untuk upload file atau drag & drop
                                    </label>
                                </div>
                            </div>
                        </div>
                        <button type="submit" class="submit-btn" style="margin-right: 10px;">💾 Simpan File</button>
                        <div id="saveFileMessage" class="success-message"></div>
                    </form>
                </div>

                <!-- File yang Sudah Disimpan -->
                <div style="background: white; padding: 20px; border-radius: 8px; margin-top: 20px;">
                    <h4>📁 File yang Sudah Anda Simpan</h4>
                    <div id="savedFilesList">
                        <p style="color: #666; font-style: italic;">Belum ada file yang disimpan</p>
                    </div>
                </div>

                <button type="button" class="back-btn" onclick="showUserMenu()">Kembali</button>
            </div>
        </div>
    </div>

    <script>
        // Data login
        const users = {
            'ADMIN 1': { password: '123456', role: 'admin' },
            'ADMIN 2': { password: '123456', role: 'admin' },
            'ADMIN 3': { password: '123456', role: 'user' },
            'ADMIN 4': { password: '123456', role: 'user' }
        };

        let currentUser = null;
        let uploadedFiles = {}; // Storage untuk file yang diupload

        // Login form handler
        document.getElementById('loginForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const username = document.getElementById('username').value.trim();
            const password = document.getElementById('password').value;
            const errorDiv = document.getElementById('errorMessage');
            
            // Cek berbagai format username
            const userKey = Object.keys(users).find(key => 
                key.toLowerCase() === username.toLowerCase() ||
                key === username ||
                key === username.toUpperCase()
            );
            
            if (userKey && users[userKey].password === password) {
                currentUser = { username: userKey, role: users[userKey].role };
                showDashboard();
                errorDiv.textContent = '';
            } else {
                errorDiv.textContent = 'Username atau password salah!';
            }
        });

        function showDashboard() {
            document.getElementById('loginContainer').style.display = 'none';
            document.getElementById('dashboard').style.display = 'block';
            
            const welcomeMsg = document.getElementById('welcomeMessage');
            welcomeMsg.textContent = `SELAMAT DATANG DI SISTEM PENSURATAN/DOKUMEN SEKOLAH PENTING DAN RAHASIA - ${currentUser.username}`;
            
            // Show appropriate menu
            if (currentUser.role === 'admin') {
                document.getElementById('adminMenu').style.display = 'grid';
                document.getElementById('userMenu').style.display = 'none';
            } else {
                document.getElementById('adminMenu').style.display = 'none';
                document.getElementById('userMenu').style.display = 'grid';
            }
            
            hideAllForms();
            
            // Update saved files list if user is admin 3 or 4
            if (currentUser.role === 'user') {
                setTimeout(updateSavedFilesList, 100);
            }
        }

        function logout() {
            currentUser = null;
            document.getElementById('loginContainer').style.display = 'flex';
            document.getElementById('dashboard').style.display = 'none';
            document.getElementById('username').value = '';
            document.getElementById('password').value = '';
            hideAllForms();
        }

        function hideAllForms() {
            const forms = document.querySelectorAll('.form-section');
            forms.forEach(form => form.style.display = 'none');
        }

        function showMenu() {
            hideAllForms();
            if (currentUser.role === 'admin') {
                document.getElementById('adminMenu').style.display = 'grid';
            }
        }

        function showUserMenu() {
            hideAllForms();
            if (currentUser.role === 'user') {
                document.getElementById('userMenu').style.display = 'grid';
            }
        }

        function showSuratInput() {
            document.getElementById('adminMenu').style.display = 'none';
            document.getElementById('suratInputForm').style.display = 'block';
        }

        function showSuratLembaga() {
            document.getElementById('adminMenu').style.display = 'none';
            document.getElementById('suratLembagaForm').style.display = 'block';
        }

        function showPengusulan() {
            document.getElementById('adminMenu').style.display = 'none';
            document.getElementById('pengUsulanView').style.display = 'block';
        }

        function showUsulanForm() {
            document.getElementById('userMenu').style.display = 'none';
            document.getElementById('usulanForm').style.display = 'block';
        }

        function showDownloadArea() {
            document.getElementById('userMenu').style.display = 'none';
            document.getElementById('downloadArea').style.display = 'block';
        }

        // Function untuk download file
        function downloadFile(filename) {
            // Simulasi download file
            alert(`File "${filename}" sedang didownload...`);
            console.log(`File downloaded: ${filename} by ${currentUser.username}`);
        }

        // Handle form submissions
        document.getElementById('suratInputFormElement').addEventListener('submit', function(e) {
            e.preventDefault();
            document.getElementById('suratInputMessage').textContent = 'Surat berhasil disimpan!';
            setTimeout(() => {
                document.getElementById('suratInputMessage').textContent = '';
                this.reset();
                document.getElementById('fileInput1Label').textContent = '📎 Klik untuk upload file atau drag & drop';
                document.getElementById('fileInput1Label').style.color = '#666';
                document.getElementById('fileInput1Label').style.borderColor = '#ddd';
                showMenu();
            }, 1500);
        });

        document.getElementById('suratLembagaFormElement').addEventListener('submit', function(e) {
            e.preventDefault();
            document.getElementById('suratLembagaMessage').textContent = 'Surat dari lembaga berhasil disimpan!';
            setTimeout(() => {
                document.getElementById('suratLembagaMessage').textContent = '';
                this.reset();
                document.getElementById('fileInput2Label').textContent = '📎 Klik untuk upload file atau drag & drop';
                document.getElementById('fileInput2Label').style.color = '#666';
                document.getElementById('fileInput2Label').style.borderColor = '#ddd';
                showMenu();
            }, 1500);
        });

        document.getElementById('usulanFormElement').addEventListener('submit', function(e) {
            e.preventDefault();
            document.getElementById('usulanMessage').textContent = 'Usulan dokumen berhasil dikirim!';
            setTimeout(() => {
                document.getElementById('usulanMessage').textContent = '';
                this.reset();
                showUserMenu();
            }, 1500);
        });

        document.getElementById('saveFileForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const fileName = document.getElementById('namaFile').value;
            const category = document.getElementById('kategoriFile').value;
            const description = document.getElementById('deskripsiFile').value;
            const fileInput = document.getElementById('fileInputSave');
            
            if (fileName && fileInput.files.length > 0) {
                const file = fileInput.files[0];
                
                // Simpan info file ke storage
                const fileInfo = {
                    name: fileName,
                    originalName: file.name,
                    category: category,
                    description: description,
                    size: file.size,
                    date: new Date().toLocaleDateString('id-ID'),
                    uploadedBy: currentUser.username
                };
                
                // Add to saved files list
                if (!uploadedFiles[currentUser.username]) {
                    uploadedFiles[currentUser.username] = [];
                }
                uploadedFiles[currentUser.username].push(fileInfo);
                
                // Update display
                updateSavedFilesList();
                
                document.getElementById('saveFileMessage').textContent = `File "${fileName}" berhasil disimpan!`;
                this.reset();
                
                // Reset file input label
                document.getElementById('fileInputSaveLabel').textContent = '📎 Klik untuk upload file atau drag & drop';
                document.getElementById('fileInputSaveLabel').style.color = '#666';
                document.getElementById('fileInputSaveLabel').style.borderColor = '#ddd';
                
                setTimeout(() => {
                    document.getElementById('saveFileMessage').textContent = '';
                }, 2000);
            } else {
                document.getElementById('saveFileMessage').textContent = 'Mohon lengkapi nama file dan pilih file yang akan disimpan!';
                document.getElementById('saveFileMessage').className = 'error-message';
                setTimeout(() => {
                    document.getElementById('saveFileMessage').textContent = '';
                    document.getElementById('saveFileMessage').className = 'success-message';
                }, 2000);
            }
        });

        // Update saved files list
        function updateSavedFilesList() {
            const savedFilesList = document.getElementById('savedFilesList');
            if (!savedFilesList) return;
            
            const userFiles = uploadedFiles[currentUser.username] || [];
            
            if (userFiles.length === 0) {
                savedFilesList.innerHTML = '<p style="color: #666; font-style: italic;">Belum ada file yang disimpan</p>';
                return;
            }
            
            let html = '';
            userFiles.forEach((file, index) => {
                html += `
                    <div style="border-bottom: 1px solid #eee; padding: 10px 0; display: flex; justify-content: space-between; align-items: center;">
                        <div>
                            <strong>📄 ${file.name}</strong> <span style="color: #666;">(${file.originalName})</span><br>
                            <small>Kategori: ${file.category} | Ukuran: ${Math.round(file.size/1024)} KB | Tanggal: ${file.date}</small><br>
                            <small style="color: #666;">${file.description}</small>
                        </div>
                        <button onclick="deleteSavedFile(${index})" style="background: #dc3545; color: white; border: none; padding: 5px 10px; border-radius: 3px; cursor: pointer; font-size: 12px;">🗑️ Hapus</button>
                    </div>
                `;
            });
            
            savedFilesList.innerHTML = html;
        }

        // Delete saved file
        function deleteSavedFile(index) {
            if (confirm('Apakah Anda yakin ingin menghapus file ini?')) {
                uploadedFiles[currentUser.username].splice(index, 1);
                updateSavedFilesList();
                alert('File berhasil dihapus!');
            }
        }

        // File input handlers
        document.querySelectorAll('input[type="file"]').forEach(input => {
            input.addEventListener('change', function(e) {
                const id = this.id;
                const label = document.getElementById(id + 'Label');
                if (this.files.length > 0) {
                    label.textContent = `📎 File terpilih: ${this.files[0].name}`;
                    label.style.color = '#28a745';
                    label.style.borderColor = '#28a745';
                } else {
                    label.textContent = '📎 Klik untuk upload file atau drag & drop';
                    label.style.color = '#666';
                    label.style.borderColor = '#ddd';
                }
            });
        });

        // Initialize date input with current date as min value
        document.addEventListener('DOMContentLoaded', function() {
            const today = new Date().toISOString().split('T')[0];
            document.getElementById('deadlineUsulan').min = today;
        });
    </script>
</body>
</html>
