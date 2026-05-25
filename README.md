‎<!DOCTYPE html>
‎<html lang="en">
‎<head>
‎    <meta charset="UTF-8">
‎    <meta name="viewport" content="width=device-width, initial-scale=1.0">
‎    <title>Institute of Medical & Technical Sciences</title>
‎    <style>
‎        :root {
‎            --primary: #0056b3;
‎            --secondary: #28a745;
‎            --dark: #1a252f;
‎            --light: #f8f9fa;
‎            --gray: #6c757d;
‎        }
‎
‎        * {
‎            box-sizing: border-box;
‎            margin: 0;
‎            padding: 0;
‎            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
‎        }
‎
‎        body {
‎            background-color: var(--light);
‎            color: var(--dark);
‎            line-height: 1.6;
‎        }
‎
‎        /* Navigation */
‎        header {
‎            background: white;
‎            padding: 1rem 2rem;
‎            position: sticky;
‎            top: 0;
‎            z-index: 1000;
‎            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
‎            display: flex;
‎            justify-content: space-between;
‎            align-items: center;
‎        }
‎
‎        .logo {
‎            font-weight: bold;
‎            font-size: 1.5rem;
‎            color: var(--primary);
‎        }
‎
‎        nav a {
‎            color: var(--dark);
‎            text-decoration: none;
‎            margin-left: 1.5rem;
‎            font-weight: 500;
‎            transition: color 0.3s;
‎        }
‎
‎        nav a:hover, nav a.active {
‎            color: var(--primary);
‎        }
‎
‎        /* Hero Section */
‎        .hero {
‎            background: linear-gradient(rgba(0,86,179,0.8), rgba(26,37,47,0.9)), url('https://unsplash.com') no-repeat center center/cover;
‎            color: white;
‎            padding: 8rem 2rem;
‎            text-align: center;
‎        }
‎
‎        .hero h1 {
‎            font-size: 3rem;
‎            margin-bottom: 1rem;
‎        }
‎
‎        .hero p {
‎            font-size: 1.2rem;
‎            max-width: 800px;
‎            margin: 0 auto 2rem;
‎        }
‎
‎        .btn {
‎            display: inline-block;
‎            background: var(--secondary);
‎            color: white;
‎            padding: 0.75rem 2rem;
‎            border-radius: 5px;
‎            text-decoration: none;
‎            font-weight: bold;
‎            transition: background 0.3s;
‎            border: none;
‎            cursor: pointer;
‎        }
‎
‎        .btn:hover {
‎            background: #218838;
‎        }
‎
‎        /* Main Container */
‎        .container {
‎            max-width: 1200px;
‎            margin: 4rem auto;
‎            padding: 0 2rem;
‎        }
‎
‎        .section-title {
‎            text-align: center;
‎            margin-bottom: 3rem;
‎            font-size: 2.2rem;
‎            color: var(--primary);
‎        }
‎
‎        /* Programs Grid */
‎        .grid {
‎            display: grid;
‎            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
‎            gap: 2rem;
‎        }
‎
‎        .card {
‎            background: white;
‎            border-radius: 8px;
‎            overflow: hidden;
‎            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
‎            transition: transform 0.3s;
‎        }
‎
‎        .card:hover {
‎            transform: translateY(-5px);
‎        }
‎
‎        .card-img {
‎            height: 200px;
‎            background-size: cover;
‎            background-position: center;
‎        }
‎
‎        .card-content {
‎            padding: 1.5rem;
‎        }
‎
‎        .card-content h3 {
‎            margin-bottom: 0.5rem;
‎            color: var(--primary);
‎        }
‎
‎        /* Contact Form & Info */
‎        .contact-wrapper {
‎            display: grid;
‎            grid-template-columns: 1fr 1fr;
‎            gap: 4rem;
‎        }
‎
‎        @media (max-width: 768px) {
‎            .contact-wrapper { grid-template-columns: 1fr; }
‎            header { flex-direction: column; gap: 1rem; }
‎            nav a { margin: 0 0.5rem; }
‎        }
‎
‎        form {
‎            background: white;
‎            padding: 2rem;
‎            border-radius: 8px;
‎            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
‎        }
‎
‎        .form-group {
‎            margin-bottom: 1.5rem;
‎        }
‎
‎        .form-group label {
‎            display: block;
‎            margin-bottom: 0.5rem;
‎            font-weight: 500;
‎        }
‎
‎        .form-group input, .form-group textarea {
‎            width: 100%;
‎            padding: 0.75rem;
‎            border: 1px solid #ddd;
‎            border-radius: 4px;
‎            font-size: 1rem;
‎        }
‎
‎        /* Footer */
‎        footer {
‎            background: var(--dark);
‎            color: white;
‎            text-align: center;
‎            padding: 2rem;
‎            margin-top: 4rem;
‎        }
‎    </style>
‎</head>
‎<body>
‎
‎    <!-- Header Navigation -->
‎    <header>
‎        <div class="logo">🔬 IMTS</div>
‎        <nav>
‎            <a href="#home" class="active">Home</a>
‎ 
