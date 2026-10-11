<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Guard App (Mobile)</h1>
<p>A mobile app for security staff at the theatre entrance. Scan the customer's QR ticket and instantly see whether to let them in.</p>
<p>Repo: <code>https://github.com/Code-Cool-2006/Movie_scan</code></p>
<h2>Features</h2>
<h3>Scan tickets</h3>
<ul>
<li>Full-screen camera with a QR guide frame</li>
<li>Instant result after each scan</li>
<li>Vibration feedback for success and failure</li>
<li>Scan the next ticket with one tap</li>
</ul>
<h3>Clear result screen</h3>
<ul>
<li><strong>Green ADMIT:</strong> movie, show time, screen, seat numbers and number of people</li>
<li><strong>Red REJECT:</strong> with the exact reason:
<ul>
<li>Ticket already used (and when)</li>
<li>Wrong show</li>
<li>Wrong theatre</li>
<li>Booking cancelled</li>
<li>Invalid ticket</li>
<li>Outside the entry window</li>
</ul>
</li>
</ul>
<h3>One ticket, one entry</h3>
<ul>
<li>A ticket can be used only once, even if two guards scan it at the same time</li>
<li>The second scan shows "Already used" with the time of first entry</li>
</ul>
<h3>Today's shows</h3>
<ul>
<li>List of today's shows at the guard's theatre</li>
<li>Entered vs booked count for each show</li>
<li>Pull down to refresh</li>
</ul>
<h3>Manual entry</h3>
<ul>
<li>Type the booking code when a QR code is damaged or the screen is cracked</li>
</ul>
<h3>Guard login</h3>
<ul>
<li>Secure login for staff accounts only</li>
<li>Each guard only sees the theatre they are assigned to</li>
<li>Only the details needed at the door are shown, never customer contact or payment info</li>
</ul>
<h2>Screens</h2>

Screen | Purpose
-- | --
Login | Guard sign-in
Scanner | Camera and QR scanning
Result | ADMIT or REJECT card
Today's shows | Entry counts per show
Manual entry | Type a ticket code


<h2>Built with</h2>
<p>React Native, Expo</p>
<p>Back to [[Home]]</p></body></html><!--EndFragment-->
</body>
</html>