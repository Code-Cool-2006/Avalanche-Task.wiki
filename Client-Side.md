<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Client (Customer Website)</h1>
<p>React 19 + Vite + Three.js. Customers browse movies, pick seats on a 3D map, pay and get a QR ticket.</p>
<p>Repo: <code>&lt;link-to-client-repo&gt;</code></p>
<h2>Features</h2>
<ul>
<li>Movie listing with filters (city, language, genre, date) and search</li>
<li>Movie details with poster, trailer and show times grouped by theatre</li>
<li>3D seat map (Three.js) with "View from your seat" and a 2D fallback</li>
<li>Seat lock with a 5-minute countdown</li>
<li>Live seat updates from other users (Socket.io)</li>
<li>Signup / login, My Bookings, cancel booking</li>
<li>Mock payment and QR code ticket</li>
</ul>
<h2>Routes</h2>

Path | Page | Auth
-- | -- | --
/ | Home | no
/movie/:id | Movie details | no
/show/:showId/seats | Seat selection | yes
/payment/:bookingId | Payment (mock) | yes
/booking/:bookingId | Ticket + QR | yes
/my-bookings | My bookings | yes


<h2>Setup</h2>
<pre><code class="language-bash">cd client
npm install
cp .env.example .env     # set VITE_API_URL
npm run dev              # http://localhost:5173
</code></pre>
<p><code>.env</code>:</p>
<pre><code>VITE_API_URL=http://localhost:4000/api
</code></pre>
<h2>Seat selection flow</h2>
<ol>
<li>Load <code>GET /shows/:id/seats</code> and join the socket room <code>show:{id}</code></li>
<li>Click a seat, then <code>POST /shows/:id/lock</code>. A 409 means "seat just taken".</li>
<li>Socket events <code>seat:locked</code>, <code>seat:released</code> and <code>seat:booked</code> recolour the map</li>
<li>Proceed to <code>POST /bookings</code>, pay, then see the QR ticket</li>
</ol>
<h2>Three.js seat map</h2>
<p><code>three/SeatMap3D.js</code> is a plain class that React only calls methods on:</p>
<pre><code class="language-js">const map = new SeatMap3D(container, { seats, booked, onToggle });
map.setBooked(ids);
map.setSelected(ids);
map.viewFromSeat(seatId);
map.dispose();
</code></pre>
<p>Seats are drawn as one <code>InstancedMesh</code>, with raycasting for hover and click. If WebGL fails or the screen is small, <code>SeatMap2D</code> is shown instead.</p>
<h2>Folder structure</h2>
<pre><code>src/
  api/  context/  hooks/  pages/  components/  three/  styles/
</code></pre>
<p>Back to [[Home]]</p></body></html><!--EndFragment-->
</body>
</html>