# Praktikum 6: Twitter Bootstrap

## Tujuan 
1. Mahasiswa mampu memahami konsep CSS Framework.
2. Mahasiswa mampu memahami apa itu Twitter Bootstrap dan kegunaannya.
3. Mahasiswa mampu menyertakan library Bootstrap ke dalam halaman web.
4. Mahasiswa mampu memahami dan mengimplementasikan Bootstrap Grid System untuk
membuat layout yang responsive.
5. Mahasiswa mampu menggunakan komponen-komponen dasar Bootstrap (seperti Button,
Navbar, Card, dan Form).
6. Mahasiswa mampu membuat layout web sederhana dengan cepat menggunakan Bootstrap.

## Pertanyaan dan Tugas
1. Refactor Layout Praktikum 4
Ambil layout web sederhana dari Praktikum 4. Buat ulang layout tersebut menggunakan
Bootstrap Grid System.
○ Gunakan <nav> Bootstrap untuk bagian navigasi
○ Gunakan class .row dan .col-md-8 untuk main content dan .col-md-4 untuk sidebar
○ Gunakan komponen .card Bootstrap untuk menggantikan .widget-box
○ Gunakan komponen .card untuk menggantikan .box (bagian "Heading" yang berisi 3
kolom)
○ Anda tidak diperbolehkan menggunakan CSS float atau clear manual.

Buat folder baru dengan nama labo6, lalu buat file dengan nama layout.html di dalam folder tersebut
Masukan code html sebagai berikut:
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Simple Bootstrap Layout</title>
    <link
      href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
      rel="stylesheet"
    />
    <style>
      body {
        padding-top: 70px; /* untuk memberi ruang pada navbar fixed-top */
      }
      .hero-section {
        background: linear-gradient(to right, #007bff, #6610f2);
        color: white;
        padding: 5rem 2rem;
        border-radius: 1rem;
      }
      .hero-section .btn-light:hover {
        background-color: #f8f9fa;
        color: #0d6efd;
      }
      .card img {
        width: 100%;
        border-radius: 1rem 1rem 0 0;
      }
    </style>
  </head>
  <body>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark fixed-top shadow-sm">
      <div class="container">
        <a class="navbar-brand fw-bold" href="#">MyLayout</a>
        <button
          class="navbar-toggler"
          type="button"
          data-bs-toggle="collapse"
          data-bs-target="#navbarMenu"
        >
          <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarMenu">
          <ul class="navbar-nav ms-auto">
            <li class="nav-item">
              <a href="home.html" class="nav-link active">Home</a>
            </li>
            <li class="nav-item">
              <a href="artikel.html" class="nav-link">Artikel</a>
            </li>
            <li class="nav-item">
              <a href="portofolio.html" class="nav-link">About</a>
            </li>
            <li class="nav-item">
              <a href="kontak.html" class="nav-link">Kontak</a>
            </li>
          </ul>
        </div>
      </div>
    </nav>

    <!-- HERO -->
    <section class="hero-section text-center">
      <div class="container">
        <h1 class="display-5 fw-bold mb-3">Welcome to My Bootstrap Page</h1>
        <p class="lead mb-4">
          A clean and simple responsive layout built entirely with Bootstrap.
        </p>
        <a href="#" class="btn btn-light btn-lg px-4">Get Started</a>
      </div>
    </section>

    <!-- MAIN CONTENT -->
    <main class="container my-5">
      <div class="row g-4">
        <!-- MAIN AREA -->
        <div class="col-md-8">
          <!-- Feature Cards -->
          <div class="row g-3 mb-4">
            <div class="col-md-4">
              <div class="card border-0 shadow-sm h-100">
                <img
                  src="https://dummyimage.com/300/db7d25/fff.png"
                  alt=""
                />
                <div class="card-body text-center">
                  <h5 class="card-title">Feature One</h5>
                  <p class="card-text small text-muted">
                    Quick and easy layout setup using Bootstrap components.
                  </p>
                  <a href="#" class="btn btn-outline-primary btn-sm">Explore</a>
                </div>
              </div>
            </div>
            <div class="col-md-4">
              <div class="card border-0 shadow-sm h-100">
                <img
                  src="https://dummyimage.com/300/3e73e6/fff.png"
                  alt=""
                />
                <div class="card-body text-center">
                  <h5 class="card-title">Feature Two</h5>
                  <p class="card-text small text-muted">
                    Built-in grid system ensures perfect alignment on any device.
                  </p>
                  <a href="#" class="btn btn-outline-primary btn-sm">Explore</a>
                </div>
              </div>
            </div>
            <div class="col-md-4">
              <div class="card border-0 shadow-sm h-100">
                <img
                  src="https://dummyimage.com/300/71e6d4/fff.png"
                  alt=""
                />
                <div class="card-body text-center">
                  <h5 class="card-title">Feature Three</h5>
                  <p class="card-text small text-muted">
                    Modern and lightweight design using Bootstrap utilities.
                  </p>
                  <a href="#" class="btn btn-outline-primary btn-sm">Explore</a>
                </div>
              </div>
            </div>
          </div>

          <!-- Articles -->
          <article class="mb-4">
            <h3 class="fw-semibold mb-3">First Highlight Section</h3>
            <div class="row align-items-center">
              <div class="col-md-4">
                <img
                  src="https://dummyimage.com/400/7b8a70/fff.png"
                  alt=""
                  class="img-fluid rounded"
                />
              </div>
              <div class="col-md-8">
                <p>
                  Bootstrap provides a flexible grid system that helps you
                  structure layouts quickly. Combine it with built-in components
                  to make your site responsive and visually appealing.
                </p>
              </div>
            </div>
          </article>

          <article>
            <h3 class="fw-semibold mb-3">Second Highlight Section</h3>
            <div class="row align-items-center flex-md-row-reverse">
              <div class="col-md-4">
                <img
                  src="https://dummyimage.com/400/7b8a70/fff.png"
                  alt=""
                  class="img-fluid rounded"
                />
              </div>
              <div class="col-md-8">
                <p>
                  Use Bootstrap cards, buttons, and utilities to create rich,
                  accessible web layouts — without writing custom CSS floats or
                  positioning manually.
                </p>
              </div>
            </div>
          </article>
        </div>

        <!-- SIDEBAR -->
        <aside class="col-md-4">
          <div class="card mb-3 shadow-sm">
            <div class="card-header bg-primary text-white fw-semibold">
              Quick Links
            </div>
            <ul class="list-group list-group-flush">
              <li class="list-group-item"><a href="#">Documentation</a></li>
              <li class="list-group-item"><a href="#">Bootstrap Examples</a></li>
              <li class="list-group-item"><a href="#">Tutorial Videos</a></li>
              <li class="list-group-item"><a href="#">Community Forum</a></li>
            </ul>
          </div>

          <div class="card shadow-sm">
            <div class="card-header bg-secondary text-white fw-semibold">
              About This Site
            </div>
            <div class="card-body">
              <p class="card-text">
                This layout was built entirely with Twitter Bootstrap 5,
                showcasing responsive design, clean grid usage, and modular
                components.
              </p>
            </div>
          </div>
        </aside>
      </div>
    </main>

    <!-- FOOTER -->
    <footer class="bg-dark text-white text-center py-3 mt-5">
      <p class="mb-0">&copy; 2025 My Simple Bootstrap Layout</p>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
  </body>
</html>
```
Setelah itu buat file baru dengan nama kontak.html lalu masukan code sebagai berikut:
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Kontak - Layout Sederhana</title>
  <link
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
    rel="stylesheet"
  />
</head>
<body>
  <div class="container py-5">
    <header class="mb-4 text-center">
      <h1>Kontak</h1>
    </header>

    <nav class="mb-4 text-center">
      <a href="layout.html" class="btn btn-outline-primary mx-1">Home</a>
      <a href="artikel.html" class="btn btn-outline-primary mx-1">Artikel</a>
      <a href="portofolio.html" class="btn btn-outline-primary mx-1">About</a>
      <a href="kontak.html" class="btn btn-primary mx-1">Kontak</a>
    </nav>

    <section class="contact-section mb-5">
      <h2 class="mb-3">Hubungi Kami</h2>
      <p class="mb-4">Silakan isi form di bawah ini untuk menghubungi kami.</p>

      <form class="contact-form">
        <div class="mb-3">
          <label for="nama" class="form-label">Nama:</label>
          <input type="text" class="form-control" id="nama" name="nama" placeholder="Nama lengkap" required>
        </div>

        <div class="mb-3">
          <label for="email" class="form-label">Email:</label>
          <input type="email" class="form-control" id="email" name="email" placeholder="Alamat email" required>
        </div>

        <div class="mb-3">
          <label for="pesan" class="form-label">Pesan:</label>
          <textarea class="form-control" id="pesan" name="pesan" rows="5" placeholder="Tulis pesan Anda..." required></textarea>
        </div>

        <div class="text-center">
          <button type="submit" class="btn btn-success">Kirim Pesan</button>
        </div>
      </form>
    </section>

    <footer class="text-center mt-5">
      <p>&copy; 2025 - Universitas Pelita Bangsa</p>
    </footer>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```
Buat file baru lagi dengan nama portofolio dan masukan code html berikut:
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>About - Layout Sederhana (Bootstrap)</title>
    <link
      href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
      rel="stylesheet"
    />
  </head>
  <body>
    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
      <div class="container">
        <a class="navbar-brand" href="#">MyPortfolio</a>
        <button
          class="navbar-toggler"
          type="button"
          data-bs-toggle="collapse"
          data-bs-target="#navbarNav"
        >
          <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
          <ul class="navbar-nav ms-auto">
            <li class="nav-item">
              <a class="nav-link" href="layout.html">Home</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="artikel.html">Artikel</a>
            </li>
            <li class="nav-item">
              <a class="nav-link active" href="about.html">About</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="kontak.html">Kontak</a>
            </li>
          </ul>
        </div>
      </div>
    </nav>

    <!-- Tentang Saya Section -->
    <section class="py-5">
      <div class="container">
        <h2 class="text-center mb-5">Tentang Saya</h2>
        <div class="row align-items-center">
          <!-- Kolom Kiri (Foto) -->
          <div class="col-md-4 text-center">
            <img
              src="profil.jpg"
              alt="Foto Saya"
              class="img-fluid rounded-circle shadow"
            />
          </div>

          <!-- Kolom Kanan (Deskripsi) -->
          <div class="col-md-8">
            <h3 class="fw-bold">Diva Zahrotunnisa</h3>
            <p class="lead">
              Saya adalah seorang web developer yang berfokus pada pembuatan
              website sederhana dan responsif. Saya memiliki ketertarikan pada
              desain UI/UX dan pengembangan aplikasi web modern menggunakan
              teknologi terbaru seperti Bootstrap, React, dan Node.js.
            </p>
            <p>
              Saya percaya bahwa desain yang baik dan kode yang bersih adalah
              kunci untuk menciptakan pengalaman pengguna yang luar biasa.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Portfolio Section -->
    <section class="py-5 bg-light">
      <div class="container">
        <h2 class="text-center mb-5">Portfolio Saya</h2>
        <div class="row">
          <!-- Card 1 -->
          <div class="col-md-4 mb-4">
            <div class="card h-100 shadow-sm">
              <img
                src="Bootstrap.png"
                class="card-img-top"
                alt="Project 1"
              />
              <div class="card-body">
                <h5 class="card-title">Project 1</h5>
                <p class="card-text">
                  Website company profile sederhana menggunakan HTML, CSS, dan
                  Bootstrap.
                </p>
              </div>
            </div>
          </div>

          <!-- Card 2 -->
          <div class="col-md-4 mb-4">
            <div class="card h-100 shadow-sm">
              <img
                src="todolist.png"
                class="card-img-top"
                alt="Project 2"
              />
              <div class="card-body">
                <h5 class="card-title">Project 2</h5>
                <p class="card-text">
                  Aplikasi todo list interaktif menggunakan JavaScript dan
                  localStorage.
                </p>
              </div>
            </div>
          </div>

          <!-- Card 3 -->
          <div class="col-md-4 mb-4">
            <div class="card h-100 shadow-sm">
              <img
                src="project3.png"
                class="card-img-top"
                alt="Project 3"
              />
              <div class="card-body">
                <h5 class="card-title">Project 3</h5>
                <p class="card-text">
                  Landing page produk modern dengan desain responsif dan animasi
                  ringan.
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center py-3 mt-5">
      <p class="mb-0">&copy; 2025 - Universitas Pelita Bangsa</p>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
  </body>
</html>
```

## Hasil Projek
Buka website untuk melihat hasil

<img src="/Bootstrap.png" width="400">

Pada halaman home atau layout terdapat beberapa kolom, jika Anda klik pada kolom about maka akan keluar halaman portofolio

<img src="/portofolio.png" width="400">

Halaman portofolio berisikan "Tentang Saya" yang mendeskripsikan diri Anda
Lalu jika Anda klik pada kolom "Kontak" maka akan membuka halaman kontak

<img src="/kontak.png" width="400">

Pada halaman kontak terdapat form input untuk mengisi Nama, Email, Dan pesan untuk menghubungi kami
Jika Anka klik kolom home maka akan kembai lagi ke halaman awal atau layout