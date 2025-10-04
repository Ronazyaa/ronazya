<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Portofolio Mahasiswa</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&family=Dancing+Script:wght@600&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Poppins', sans-serif;
      margin: 0;
      padding: 0;
      background: linear-gradient(135deg, #fff0f5, #ffe4ec);
      color: #333;
    }
    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 20px 50px;
      background: linear-gradient(90deg, #ff69b4, #ffb6c1);
      color: white;
      box-shadow: 0 4px 15px rgba(0,0,0,0.1);
    }
    header h2 {
      margin: 0;
      font-weight: 600;
      font-family: 'Dancing Script', cursive;
      font-size: 32px;
    }
    .socials a {
      margin-left: 15px;
      text-decoration: none;
      color: white;
      font-weight: 500;
      padding: 6px 14px;
      border-radius: 12px;
      transition: all 0.3s ease;
    }
    .socials a:hover {
      background: white;
      color: #ff1493;
      transform: scale(1.05);
    }
    .container {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 50px;
      background: white;
      border-radius: 25px;
      max-width: 1000px;
      margin: 50px auto;
      box-shadow: 0px 5px 25px rgba(255,105,180,0.25);
      animation: fadeIn 1.2s ease;
    }
    .text {
      flex: 1;
      padding-right: 40px;
    }
    .text h1 {
      font-size: 36px;
      margin-bottom: 15px;
      color: #ff1493;
      font-family: 'Dancing Script', cursive;
    }
    .text p {
      line-height: 1.8;
      text-align: justify;
      font-size: 15px;
    }
    .foto img {
      width: 260px;
      height: 260px;
      border-radius: 50%;
      border: 6px solid #ffb6c1;
      object-fit: cover;
      box-shadow: 0px 6px 20px rgba(0,0,0,0.15);
      transition: 0.3s ease;
    }
    .foto img:hover {
      transform: scale(1.05);
    }
    /* Biodata Section */
    .biodata {
      max-width: 1000px;
      margin: 40px auto;
      background: white;
      padding: 30px;
      border-radius: 25px;
      box-shadow: 0px 6px 25px rgba(255,105,180,0.25);
      animation: fadeIn 1.5s ease;
    }
    .biodata h2 {
      text-align: center;
      color: #ff1493;
      margin-bottom: 20px;
      font-weight: 700;
      font-size: 28px;
      font-family: 'Dancing Script', cursive;
    }
    table {
      width: 100%;
      border-collapse: collapse;
    }
    th, td {
      padding: 14px;
      text-align: left;
      border: 1px solid #ffb6c1;
      font-size: 15px;
    }
    th {
      background: linear-gradient(90deg, #ff69b4, #ff85c1);
      color: white;
      width: 30%;
    }
    tr:nth-child(even) {
      background: #fff0f5;
    }
    footer {
      text-align: center;
      padding: 20px;
      margin-top: 40px;
      background: linear-gradient(90deg, #ff69b4, #ffb6c1);
      color: white;
      font-weight: 500;
      letter-spacing: 1px;
    }
    /* Animasi */
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>

  <header>
    <h2>Biodataku</h2>
    <div class="socials">
      <a href="https://github.com/Ronazyaa">Github</a>
      <a href="https://www.instagram.com/ronazyaaa_?igsh=c3F5M25qZHk1d2Ru&utm_source=qr">Instagram</a>
      <a href="mailto:ronaziya19@gmail.com">Email</a>
    </div>
  </header>

  <div class="container">
    <div class="text">
      <h1>Annyeong, naneun Rona Ziyadatun Nabila ibnida👋</h1>
      <p>
        Saya berdomisili di Kabupaten Blitar, tepatnya di Kademangan. 
        Dulu saya seorang siswa SMKN 1 Blitar jurusan Teknik Komputer dan Jaringan. 
        Saat ini saya berkuliah di Universitas Islam Balitar Fakultas Teknik dan Informatika. 
        Yuk kenalan lebih lanjut lewat biodata saya!
      </p>
    </div>
    <div class="foto">
      <img src="Ronaziya.jpg" alt="Foto Mahasiswa">
    </div>
  </div>

  <div class="biodata">
    <h2>Biodata</h2>
    <table>
      <tr>
        <th>Nama</th>
        <td>Rona Ziyadatun Nabila</td>
      </tr>
      <tr>
        <th>NIM</th>
        <td>24104410038</td>
      </tr>
      <tr>
        <th>Tempat, Tanggal Lahir</th>
        <td>Blitar, 19 Juni 2005</td>
      </tr>
      <tr>
        <th>Program Studi</th>
        <td>Teknik Informatika</td>
      </tr>
      <tr>
        <th>Kelas</th>
        <td>TI-3C</td>
      </tr>
      <tr>
        <th>Email</th>
        <td>ronaziya19@gmail.com</td>
      </tr>
      <tr>
        <th>No. HP</th>
        <td>085655959203</td>
      </tr>
      <tr>
        <th>Alamat</th>
        <td>Dusun Precet, RT 002/RW 002, Desa Plumpungrejo, Kec. Kademangan, Kab. Blitar</td>
      </tr>
      <tr>
        <th>Hobi</th>
        <td>Checkout Shopee, Badminton, Berenang</td>
      </tr>
      <tr>
        <th>Cita-cita</th>
        <td>Peternak Sapi</td>
      </tr>
    </table>
  </div>

  <footer>
    © 2025 Rona Ziyadatun Nabila
  </footer>

</body>
</html>

