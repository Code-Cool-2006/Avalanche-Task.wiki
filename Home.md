<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Movie Booking Platform</h1>
<p>A BookMyShow-inspired movie ticket booking system made of three apps that share one backend and one PostgreSQL database.</p>

App | Stack | Page
-- | -- | --
Customer website | React 19, Vite, Three.js | [[Client]]
Admin panel | React, Vite | [[Admin]]
Guard mobile app | React Native (Expo) | [[Guard-App]]


<h2>Highlights</h2>
<ul>
<li>3D seat map (Three.js) with "View from your seat" preview</li>
<li>Seat locking for 5 minutes, no double booking (database primary key)</li>
<li>Real-time seat updates with Socket.io</li>
<li>QR code tickets, scanned at the theatre door by the guard app</li>
<li>Admin dashboard with revenue, occupancy and entry logs</li>
</ul>
<h2>Architecture</h2>
<pre><code>Client Web ──┐
Admin Panel ─┼── REST + Socket.io ──► Express API ──► PostgreSQL
Guard App  ──┘
</code></pre>
<p>Roles: <code>user</code>, <code>admin</code>, <code>staff</code> (guard, limited to an assigned theatre).</p>
<h2>Demo flow</h2>
<ol>
<li>Browse movies and pick a show</li>
<li>Open two tabs and select the same seat: the second tab sees it locked</li>
<li>Preview the view from the seat in 3D</li>
<li>Pay (mock) and receive the QR ticket</li>
<li>Scan the QR in the guard app: green ADMIT</li>
<li>Scan again: red "Already used"</li>
<li>Check the admin dashboard for revenue, occupancy and entry logs</li>
</ol>
<h2>Tech stack</h2>
<p>React 19, Vite, Three.js, React Native (Expo), Node.js, Express, Socket.io, PostgreSQL, JWT, Docker, GitHub Actions</p></body></html><!--EndFragment-->
</body>
</html>