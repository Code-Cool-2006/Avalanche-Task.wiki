<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Client (Customer Website)</h1>
<p>The website moviegoers use to find a movie, pick seats and get a QR ticket.</p>
<p>Repo: <code>https://avalanche-task.vercel.app/</code></p>
<h2>Features</h2>
<h3>Discover movies</h3>
<ul>
<li>Movie listing with posters, ratings and genres</li>
<li>Filters for city, language, genre and date</li>
<li>Search by movie name</li>
<li>Movie details page with poster, description, cast info and trailer</li>
<li>Show times grouped by theatre</li>
</ul>
<h3>3D seat selection</h3>
<ul>
<li>Interactive 3D cinema hall built with Three.js</li>
<li>Click seats to select them, with colours for available, selected, booked and held-by-others</li>
<li>Seat tooltip showing row, number and price</li>
<li><strong>View from your seat:</strong> the camera moves to your seat and shows how the screen looks from there</li>
<li>Rotate and zoom the hall</li>
<li>Simple 2D seat grid as a fallback on small screens</li>
</ul>
<h3>Live seat updates</h3>
<ul>
<li>Seats picked by other people turn amber instantly</li>
<li>Booked seats turn red without refreshing the page</li>
<li>A "seat just taken" message if someone gets there first</li>
</ul>
<h3>Booking</h3>
<ul>
<li>Seats are held for 5 minutes with a visible countdown</li>
<li>Booking summary with seat list and total price</li>
<li>Payment step (demo payment)</li>
<li>Confirmation page with a <strong>QR code ticket</strong></li>
</ul>
<h3>Account</h3>
<ul>
<li>Sign up and log in</li>
<li><strong>My Bookings</strong> with all past and upcoming tickets</li>
<li>Cancel a booking and free the seats</li>
</ul>
<h3>Design</h3>
<ul>
<li>Dark, movie-themed interface</li>
<li>Fully responsive, works on phones</li>
<li>Loading skeletons, empty states and clear error messages</li>
</ul>
<h2>Pages</h2>

Page | What it shows
-- | --
Home | Now showing movies, filters and search
Movie details | Movie info, trailer, dates and show times
Seat selection | 3D seat map and booking summary
Payment | Demo payment screen
Ticket | Booking confirmation with QR code
My Bookings | Ticket history
Login / Signup | Account pages


<h2>Built with</h2>
<p>React 19, Vite, Three.js</p>
<p>Back to [[Home]]</p></body></html><!--EndFragment-->
</body>
</html>