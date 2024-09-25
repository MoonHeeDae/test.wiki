Welcome to the test wiki!
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>웹페이지 예시</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
        }
        .navbar {
            background-color: #333;
            overflow: hidden;
        }
        .navbar a {
            float: left;
            display: block;
            color: #f2f2f2;
            text-align: center;
            padding: 14px 16px;
            text-decoration: none;
        }
        .navbar a:hover {
            background-color: #ddd;
            color: black;
        }
        .banner {
            background-color: #f4f4f4;
            padding: 60px;
            text-align: center;
        }
        .section {
            padding: 20px;
        }
        .section img {
            width: 100px;
            height: 100px;
        }
    </style>
</head>
<body>
    <div class="navbar">
        <a href="#home">Home</a>
        <a href="#services">Services</a>
        <a href="#contact">Contact</a>
    </div>
    <div class="banner">
        <h1>Welcome to Our Website</h1>
        <p>Providing the best services for you</p>
    </div>
    <div class="section">
        <h2>Our Services</h2>
        <div>
            <img src="service1.png" alt="Service 1">
            <p>Service 1 Description</p>
        </div>
        <div>
            <img src="service2.png" alt="Service 2">
            <p>Service 2 Description</p>
        </div>
    </div>
</body>
</html>