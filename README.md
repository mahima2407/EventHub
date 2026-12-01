@{
    ViewData["Title"] = "Home";
}

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />

    <title>Event Management System</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          rel="stylesheet" />

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f8f9fa;
            margin: 0;
        }

        /* Navbar */
        .navbar {
            background-color: #172554;
        }

        .navbar-brand {
            color: white;
            font-weight: bold;
            font-size: 24px;
        }

        .navbar-brand:hover {
            color: #93c5fd;
        }

        .nav-link {
            color: white;
            margin-left: 15px;
        }

        .nav-link:hover {
            color: #93c5fd;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(
                135deg,
                #1e3a8a,
                #2563eb
            );
            color: white;
            padding: 100px 20px;
            text-align: center;
        }

        .hero h1 {
            font-size: 48px;
            font-weight: bold;
        }

        .hero p {
            font-size: 18px;
            margin-top: 20px;
        }

        .hero-btn {
            background-color: #facc15;
            color: #172554;
            padding: 12px 30px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: bold;
            display: inline-block;
            margin-top: 20px;
        }

        .hero-btn:hover {
            background-color: #eab308;
        }

        /* Events Section */
        .events-section {
            padding: 60px 20px;
        }

        .event-card {
            border: none;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s;
            height: 100%;
        }

        .event-card:hover {
            transform: translateY(-8px);
        }

        .event-image {
            height: 180px;
            background-color: #dbeafe;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 55px;
        }

        .event-date {
            color: #2563eb;
            font-weight: bold;
        }

        .register-btn {
            background-color: #2563eb;
            color: white;
            border-radius: 6px;
        }

        .register-btn:hover {
            background-color: #1d4ed8;
            color: white;
        }

        /* Footer */
        footer {
            background-color: #172554;
            color: white;
            padding: 25px;
            text-align: center;
        }
    </style>
</head>

<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-expand-lg">
        <div class="container">

            <a class="navbar-brand" href="/">
                EventHub
            </a>

            <button class="navbar-toggler bg-light"
                    type="button"
                    data-bs-toggle="collapse"
                    data-bs-target="#navbarMenu">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse"
                 id="navbarMenu">

                <ul class="navbar-nav ms-auto">

                    <li class="nav-item">
                        <a class="nav-link" href="/">Home</a>
                    </li>

                    <li class="nav-item">
                        <a class="nav-link" href="#events">Events</a>
                    </li>

                    <li class="nav-item">
                        <a class="nav-link" href="#about">About</a>
                    </li>

                    <li class="nav-item">
                        <a class="nav-link" href="/Account/Login">
                            Login
                        </a>
                    </li>

                    <li class="nav-item">
                        <a class="nav-link" href="/Account/Register">
                            Register
                        </a>
                    </li>

                </ul>
            </div>
        </div>
    </nav>


    <!-- Hero Section -->
    <section class="hero">

        <div class="container">

            <h1>Welcome to EventHub</h1>

            <p>
                Discover amazing events, register online,
                and manage your bookings easily.
            </p>

            <a href="#events" class="hero-btn">
                Explore Events
            </a>

        </div>

    </section>


    <!-- Events Section -->
    <section class="events-section" id="events">

        <div class="container">

            <h2 class="text-center mb-5">
                Upcoming Events
            </h2>

            <div class="row g-4">

                <!-- Event 1 -->
                <div class="col-md-4">

                    <div class="card event-card">

                        <div class="event-image">
                            💻
                        </div>

                        <div class="card-body">

                            <h5 class="card-title">
                                Python Workshop
                            </h5>

                            <p class="event-date">
                                10 December 2026
                            </p>

                            <p class="card-text">
                                Learn Python programming
                                from basic to advanced concepts.
                            </p>

                            <p>
                                <strong>Venue:</strong>
                                College Auditorium
                            </p>

                            <a href="/Events"
                               class="btn register-btn">
                                View Event
                            </a>

                        </div>
                    </div>
                </div>


                <!-- Event 2 -->
                <div class="col-md-4">

                    <div class="card event-card">

                        <div class="event-image">
                            🤖
                        </div>

                        <div class="card-body">

                            <h5 class="card-title">
                                AI & ML Seminar
                            </h5>

                            <p class="event-date">
                                15 December 2026
                            </p>

                            <p class="card-text">
                                Explore Artificial Intelligence
                                and Machine Learning.
                            </p>

                            <p>
                                <strong>Venue:</strong>
                                Seminar Hall
                            </p>

                            <a href="/Events"
                               class="btn register-btn">
                                View Event
                            </a>

                        </div>
                    </div>
                </div>


                <!-- Event 3 -->
                <div class="col-md-4">

                    <div class="card event-card">

                        <div class="event-image">
                            🎤
                        </div>

                        <div class="card-body">

                            <h5 class="card-title">
                                Tech Fest 2026
                            </h5>

                            <p class="event-date">
                                20 December 2026
                            </p>

                            <p class="card-text">
                                Participate in exciting
                                technology and innovation events.
                            </p>

                            <p>
                                <strong>Venue:</strong>
                                Main Campus
                            </p>

                            <a href="/Events"
                               class="btn register-btn">
                                View Event
                            </a>

                        </div>
                    </div>
                </div>

            </div>
        </div>

    </section>


    <!-- About Section -->
    <section class="py-5 bg-white" id="about">

        <div class="container text-center">

            <h2>About EventHub</h2>

            <p class="mt-3">
                EventHub is an online Event Management System
                designed to simplify event creation,
                registration, booking, and participant management.
            </p>

        </div>

    </section>


    <!-- Footer -->
    <footer>

        <p class="mb-0">
            © 2026 EventHub | Event Management System
        </p>

        <p class="mb-0">
            Developed for XYZ Events Pvt Ltd
        </p>

    </footer>


    <!-- Bootstrap JavaScript -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js">
    </script>

</body>
</html>
