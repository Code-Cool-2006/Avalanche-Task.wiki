<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Admin Panel</h1>
<p>React + Vite. Used by theatre admins to manage the catalogue, shows, bookings and guards.</p>
<p>Repo: <code>&lt;link-to-admin-repo&gt;</code></p>
<h2>Features</h2>
<p><strong>Dashboard</strong></p>
<ul>
<li>KPI cards: today's bookings, revenue, users, active shows</li>
<li>Revenue chart (7 / 30 days), top movies, occupancy per show</li>
<li>Live entry counter (entered / booked)</li>
</ul>
<p><strong>Management</strong></p>
<ul>
<li>Movies: add, edit, archive (Now Showing / Upcoming / Archived)</li>
<li>Theatres, screens and seat layout generator (rows, seats per row, tiers)</li>
<li>Shows: create with tier prices, overlap prevention, bulk create, cancel</li>
<li>Bookings: search, filters, detail view, admin cancel, CSV export</li>
<li>Guards: create account, assign theatre, deactivate, reset password</li>
<li>Entry logs: every scan with guard, result and time</li>
<li>Users: list, booking history, enable / disable</li>
<li>Reports: revenue by movie, theatre and date range</li>
</ul>
<h2>Pages</h2>
<pre><code>/            Dashboard
/movies      Movies
/theatres    Theatres, screens, seat layout
/shows       Shows
/bookings    Bookings
/staff       Guards
/scan-logs   Entry logs
/users       Users
/reports     Reports
</code></pre>
<h2>Access</h2>
<p>Only users with <code>role = 'admin'</code> can log in. Every admin API route also checks the role on the server.</p>
<h2>Setup</h2>
<pre><code class="language-bash">cd admin
npm install
cp .env.example .env     # set VITE_API_URL
npm run dev              # http://localhost:5174
</code></pre>
<h2>Admin API</h2>

Method | Path | Purpose
-- | -- | --
CRUD | /api/admin/movies, /theatres, /screens, /shows | Catalogue
POST | /api/admin/shows/bulk | Bulk show creation
GET | /api/admin/bookings | List / search
POST | /api/admin/bookings/:id/cancel | Admin cancel
POST | /api/admin/staff | Create guard and assign theatre
PATCH | /api/admin/staff/:id | Deactivate / reassign
GET | /api/admin/stats | Dashboard numbers
GET | /api/admin/scan-logs | Entry logs
GET | /api/admin/reports/revenue | Revenue reports


<h2>Safety rules</h2>
<ul>
<li>Movies, theatres and shows with bookings are archived, not deleted</li>
<li>Confirm dialogs on cancel, delete and deactivate</li>
<li>An admin cannot disable their own account</li>
</ul>
<p>Back to [[Home]]</p></body></html><!--EndFragment-->
</body>
</html>