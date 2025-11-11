<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Belajar Bangun Ruang - SMP Islam Ibadurrahman Temas</title>
    <style>
        :root {
            --primary: #3498db;
            --secondary: #2ecc71;
            --accent: #e74c3c;
            --light: #f9f9f9;
            --dark: #2c3e50;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5f7fa;
            color: var(--dark);
            line-height: 1.6;
        }
        
        header {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            padding: 1.5rem;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }
        
        .logo-container {
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 1rem;
        }
        
        .logo {
            width: 60px;
            height: 60px;
            background-color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 15px;
            font-weight: bold;
            color: var(--primary);
            font-size: 1.5rem;
        }
        
        nav {
            background-color: var(--dark);
            padding: 0.8rem;
        }
        
        nav ul {
            display: flex;
            justify-content: center;
            list-style: none;
        }
        
        nav li {
            margin: 0 1rem;
        }
        
        nav a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            transition: background-color 0.3s;
        }
        
        nav a:hover, nav a.active {
            background-color: var(--primary);
        }
        
        .container {
            max-width: 1200px;
            margin: 2rem auto;
            padding: 0 1.5rem;
        }
        
        .section {
            background-color: white;
            border-radius: 8px;
            padding: 2rem;
            margin-bottom: 2rem;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
        }
        
        h2 {
            color: var(--primary);
            margin-bottom: 1.5rem;
            padding-bottom: 0.5rem;
            border-bottom: 2px solid var(--light);
        }
        
        h3 {
            color: var(--secondary);
            margin: 1.5rem 0 1rem;
        }
        
        .bangun-card {
            display: flex;
            flex-wrap: wrap;
            gap: 1.5rem;
            margin-top: 1.5rem;
        }
        
        .card {
            flex: 1 1 300px;
            background-color: var(--light);
            border-radius: 8px;
            padding: 1.5rem;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s;
        }
        
        .card:hover {
            transform: translateY(-5px);
        }
        
        .card h4 {
            color: var(--dark);
            margin-bottom: 1rem;
        }
        
        .card img {
            width: 100%;
            height: 150px;
            object-fit: contain;
            margin-bottom: 1rem;
        }
        
        .rumus {
            background-color: #e8f4fc;
            padding: 1rem;
            border-radius: 6px;
            margin: 1rem 0;
            font-family: monospace;
        }
        
        .game-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 1.5rem;
        }
        
        .game-board {
            width: 100%;
            max-width: 600px;
            background-color: var(--light);
            border-radius: 8px;
            padding: 2rem;
            text-align: center;
        }
        
        .question {
            font-size: 1.2rem;
            margin-bottom: 1.5rem;
        }
        
        .options {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
            margin-bottom: 1.5rem;
        }
        
        .option {
            padding: 1rem;
            background-color: white;
            border: 2px solid var(--primary);
            border-radius: 6px;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .option:hover {
            background-color: #e8f4fc;
        }
        
        .option.correct {
            background-color: #d4edda;
            border-color: var(--secondary);
        }
        
        .option.wrong {
            background-color: #f8d7da;
            border-color: var(--accent);
        }
        
        button {
            background-color: var(--primary);
            color: white;
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 6px;
            cursor: pointer;
            font-weight: 500;
            transition: background-color 0.3s;
        }
        
        button:hover {
            background-color: #2980b9;
        }
        
        .score {
            font-size: 1.2rem;
            font-weight: bold;
            color: var(--primary);
        }
        
        .hidden {
            display: none;
        }
        
        footer {
            background-color: var(--dark);
            color: white;
            text-align: center;
            padding: 1.5rem;
            margin-top: 2rem;
        }
        
        @media (max-width: 768px) {
            .options {
                grid-template-columns: 1fr;
            }
            
            nav ul {
                flex-direction: column;
                align-items: center;
            }
            
            nav li {
                margin: 0.3rem 0;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="logo-container">
            <div class="logo">SMP</div>
            <div>
                <h1>Belajar Bangun Ruang</h1>
                <p>SMP Islam Ibadurrahman Temas - Kelas 9</p>
            </div>
        </div>
    </header>
    
    <nav>
        <ul>
            <li><a href="#" class="nav-link active" data-target="materi">Materi</a></li>
            <li><a href="#" class="nav-link" data-target="game">Game Interaktif</a></li>
            <li><a href="#" class="nav-link" data-target="tentang">Tentang</a></li>
        </ul>
    </nav>
    
    <div class="container">
        <!-- Bagian Materi -->
        <section id="materi" class="section">
            <h2>Materi Bangun Ruang</h2>
            <p>Selamat datang di pembelajaran bangun ruang! Di sini kita akan mempelajari berbagai jenis bangun ruang beserta sifat-sifat, rumus volume, dan luas permukaannya.</p>
            
            <div class="bangun-card">
                <div class="card">
                    <h4>Kubus</h4>
                    <img src="https://via.placeholder.com/300x150?text=Kubus" alt="Kubus">
                    <p><strong>Sifat-sifat:</strong></p>
                    <ul>
                        <li>Memiliki 6 sisi berbentuk persegi</li>
                        <li>Memiliki 12 rusuk yang sama panjang</li>
                        <li>Memiliki 8 titik sudut</li>
                    </ul>
                    <div class="rumus">
                        <p><strong>Rumus:</strong></p>
                        <p>Volume = s × s × s</p>
                        <p>Luas Permukaan = 6 × s × s</p>
                    </div>
                </div>
                
                <div class="card">
                    <h4>Balok</h4>
                    <img src="https://via.placeholder.com/300x150?text=Balok" alt="Balok">
                    <p><strong>Sifat-sifat:</strong></p>
                    <ul>
                        <li>Memiliki 6 sisi (persegi panjang)</li>
                        <li>Memiliki 12 rusuk</li>
                        <li>Memiliki 8 titik sudut</li>
                    </ul>
                    <div class="rumus">
                        <p><strong>Rumus:</strong></p>
                        <p>Volume = p × l × t</p>
                        <p>Luas Permukaan = 2(pl + pt + lt)</p>
                    </div>
                </div>
                
                <div class="card">
                    <h4>Tabung</h4>
                    <img src="https://via.placeholder.com/300x150?text=Tabung" alt="Tabung">
                    <p><strong>Sifat-sifat:</strong></p>
                    <ul>
                        <li>Memiliki 3 sisi (2 lingkaran, 1 selimut)</li>
                        <li>Tidak memiliki titik sudut</li>
                        <li>Memiliki 2 rusuk lengkung</li>
                    </ul>
                    <div class="rumus">
                        <p><strong>Rumus:</strong></p>
                        <p>Volume = π × r² × t</p>
                        <p>Luas Permukaan = 2πr(r + t)</p>
                    </div>
                </div>
                
                <div class="card">
                    <h4>Kerucut</h4>
                    <img src="https://via.placeholder.com/300x150?text=Kerucut" alt="Kerucut">
                    <p><strong>Sifat-sifat:</strong></p>
                    <ul>
                        <li>Memiliki 2 sisi (1 lingkaran, 1 selimut)</li>
                        <li>Memiliki 1 rusuk lengkung</li>
                        <li>Memiliki 1 titik sudut (puncak)</li>
                    </ul>
                    <div class="rumus">
                        <p><strong>Rumus:</strong></p>
                        <p>Volume = ⅓ × π × r² × t</p>
                        <p>Luas Permukaan = πr(r + s)</p>
                    </div>
                </div>
                
                <div class="card">
                    <h4>Bola</h4>
                    <img src="https://via.placeholder.com/300x150?text=Bola" alt="Bola">
                    <p><strong>Sifat-sifat:</strong></p>
                    <ul>
                        <li>Hanya memiliki 1 sisi lengkung</li>
                        <li>Tidak memiliki rusuk dan titik sudut</li>
                        <li>Semua titik permukaan berjarak sama dari pusat</li>
                    </ul>
                    <div class="rumus">
                        <p><strong>Rumus:</strong></p>
                        <p>Volume = 4/3 × π × r³</p>
                        <p>Luas Permukaan = 4 × π × r²</p>
                    </div>
                </div>
                
                <div class="card">
                    <h4>Prisma Segitiga</h4>
                    <img src="https://via.placeholder.com/300x150?text=Prisma+Segitiga" alt="Prisma Segitiga">
                    <p><strong>Sifat-sifat:</strong></p>
                    <ul>
                        <li>Memiliki 5 sisi (2 segitiga, 3 persegi panjang)</li>
                        <li>Memiliki 9 rusuk</li>
                        <li>Memiliki 6 titik sudut</li>
                    </ul>
                    <div class="rumus">
                        <p><strong>Rumus:</strong></p>
                        <p>Volume = Luas Alas × Tinggi</p>
                        <p>Luas Permukaan = (2 × Luas Alas) + (Keliling Alas × Tinggi)</p>
                    </div>
                </div>
            </div>
        </section>
        
        <!-- Bagian Game -->
        <section id="game" class="section hidden">
            <h2>Game Interaktif Bangun Ruang</h2>
            <p>Uji pemahamanmu tentang bangun ruang dengan game kuis interaktif ini!</p>
            
            <div class="game-container">
                <div class="game-board">
                    <div class="question" id="question">Pertanyaan akan muncul di sini</div>
                    <div class="options" id="options">
                        <!-- Opsi jawaban akan diisi oleh JavaScript -->
                    </div>
                    <button id="next-btn">Pertanyaan Berikutnya</button>
                    <div class="score">Skor: <span id="score">0</span></div>
                </div>
            </div>
        </section>
        
        <!-- Bagian Tentang -->
        <section id="tentang" class="section hidden">
            <h2>Tentang</h2>
            <p>Website pembelajaran ini dibuat khusus untuk siswa kelas 9 SMP Islam Ibadurrahman Temas dalam mempelajari materi bangun ruang.</p>
            
            <h3>Guru Pembimbing</h3>
            <p><strong>Surahman, S.Pd</strong></p>
            <p>Guru Matematika SMP Islam Ibadurrahman Temas</p>
            
            <h3>Tujuan Pembelajaran</h3>
            <ul>
                <li>Memahami sifat-sifat bangun ruang</li>
                <li>Menguasai rumus volume dan luas permukaan bangun ruang</li>
                <li>Mampu menyelesaikan masalah terkait bangun ruang</li>
                <li>Meningkatkan minat belajar matematika melalui pendekatan interaktif</li>
            </ul>
        </section>
    </div>
    
    <footer>
        <p>&copy; 2023 SMP Islam Ibadurrahman Temas - Pembelajaran Bangun Ruang</p>
    </footer>

    <script>
        // Data untuk kuis
        const quizData = [
            {
                question: "Bangun ruang yang memiliki 6 sisi berbentuk persegi adalah...",
                options: ["Balok", "Kubus", "Prisma", "Tabung"],
                correct: 1
            },
            {
                question: "Rumus volume tabung adalah...",
                options: ["π × r² × t", "⅓ × π × r² × t", "p × l × t", "s × s × s"],
                correct: 0
            },
            {
                question: "Bangun ruang yang tidak memiliki titik sudut adalah...",
                options: ["Kubus", "Balok", "Bola", "Kerucut"],
                correct: 2
            },
            {
                question: "Luas permukaan kubus dengan panjang rusuk 5 cm adalah...",
                options: ["125 cm²", "150 cm²", "100 cm²", "200 cm²"],
                correct: 1
            },
            {
                question: "Volume balok dengan panjang 8 cm, lebar 5 cm, dan tinggi 4 cm adalah...",
                options: ["160 cm³", "180 cm³", "200 cm³", "120 cm³"],
                correct: 0
            },
            {
                question: "Bangun ruang yang memiliki 1 titik sudut adalah...",
                options: ["Kubus", "Balok", "Kerucut", "Tabung"],
                correct: 2
            },
            {
                question: "Rumus luas permukaan bola adalah...",
                options: ["4 × π × r²", "2 × π × r²", "π × r²", "⅓ × π × r²"],
                correct: 0
            },
            {
                question: "Jumlah rusuk pada prisma segitiga adalah...",
                options: ["9", "12", "6", "8"],
                correct: 0
            }
        ];

        // Variabel untuk game
        let currentQuestion = 0;
        let score = 0;
        let selectedOption = null;

        // Elemen DOM
        const questionElement = document.getElementById('question');
        const optionsElement = document.getElementById('options');
        const scoreElement = document.getElementById('score');
        const nextButton = document.getElementById('next-btn');
        const navLinks = document.querySelectorAll('.nav-link');
        const sections = document.querySelectorAll('.section');

        // Fungsi untuk menampilkan pertanyaan
        function showQuestion() {
            const currentQuiz = quizData[currentQuestion];
            questionElement.textContent = currentQuiz.question;
            
            optionsElement.innerHTML = '';
            currentQuiz.options.forEach((option, index) => {
                const optionElement = document.createElement('div');
                optionElement.classList.add('option');
                optionElement.textContent = option;
                optionElement.dataset.index = index;
                optionElement.addEventListener('click', selectOption);
                optionsElement.appendChild(optionElement);
            });
            
            nextButton.disabled = true;
            selectedOption = null;
        }

        // Fungsi untuk memilih opsi
        function selectOption(e) {
            if (selectedOption !== null) return;
            
            const selectedIndex = parseInt(e.target.dataset.index);
            selectedOption = selectedIndex;
            
            // Tampilkan jawaban yang benar dan salah
            const options = document.querySelectorAll('.option');
            options.forEach((option, index) => {
                option.classList.remove('correct', 'wrong');
                if (index === quizData[currentQuestion].correct) {
                    option.classList.add('correct');
                } else if (index === selectedIndex && index !== quizData[currentQuestion].correct) {
                    option.classList.add('wrong');
                }
            });
            
            // Perbarui skor jika jawaban benar
            if (selectedIndex === quizData[currentQuestion].correct) {
                score++;
                scoreElement.textContent = score;
            }
            
            nextButton.disabled = false;
        }

        // Fungsi untuk pindah ke pertanyaan berikutnya
        function nextQuestion() {
            currentQuestion++;
            if (currentQuestion < quizData.length) {
                showQuestion();
            } else {
                // Kuis selesai
                questionElement.textContent = `Kuis selesai! Skor akhir Anda: ${score} dari ${quizData.length}`;
                optionsElement.innerHTML = '';
                nextButton.textContent = 'Mulai Ulang';
                nextButton.removeEventListener('click', nextQuestion);
                nextButton.addEventListener('click', restartQuiz);
            }
        }

        // Fungsi untuk memulai ulang kuis
        function restartQuiz() {
            currentQuestion = 0;
            score = 0;
            scoreElement.textContent = score;
            nextButton.textContent = 'Pertanyaan Berikutnya';
            nextButton.removeEventListener('click', restartQuiz);
            nextButton.addEventListener('click', nextQuestion);
            showQuestion();
        }

        // Fungsi untuk navigasi antar bagian
        function navigate(e) {
            e.preventDefault();
            const target = e.target.dataset.target;
            
            // Perbarui tautan aktif
            navLinks.forEach(link => {
                link.classList.remove('active');
            });
            e.target.classList.add('active');
            
            // Tampilkan bagian yang sesuai
            sections.forEach(section => {
                section.classList.add('hidden');
            });
            document.getElementById(target).classList.remove('hidden');
        }

        // Event listeners
        navLinks.forEach(link => {
            link.addEventListener('click', navigate);
        });

        nextButton.addEventListener('click', nextQuestion);

        // Inisialisasi
        showQuestion();
    </script>
</body>
</html>
