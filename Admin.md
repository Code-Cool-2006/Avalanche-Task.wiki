# Admin Panel

The control room for theatre admins to manage movies, shows, bookings and guards.

Repo: `https://github.com/VedMuchandikar/MovieBooking`

## Features

### Dashboard
- Summary cards: today's bookings, today's revenue, total users, active shows
- Revenue chart for the last 7 and 30 days
- Top movies by tickets sold
- Occupancy for each show
- Live entry counter showing how many ticket holders have entered

### Movies
- Add, edit and archive movies
- Poster, trailer, genre, language, duration and rating
- Status: Now Showing, Upcoming or Archived
- Search and filters

### Theatres, screens and seats
- Add theatres and their screens
- Seat layout generator: choose rows and seats per row
- Seat tiers (regular, premium, recliner) with different prices
- Aisle gaps and disabled seats

### Shows
- Create shows with movie, screen, time and prices per tier
- Warning when two shows overlap on the same screen
- Bulk create the same movie across several time slots and dates
- Edit or cancel a show

### Bookings
- Search all bookings by booking ID, customer or movie
- Filter by status, date, show or theatre
- Booking detail view with seats, amount and entry status
- Cancel a booking on a customer's behalf
- Export bookings to CSV

### Guards
- Create guard accounts and assign them to a theatre
- Deactivate a guard or reset their password

### Entry logs
- Every ticket scan with time, guard and result (admitted or rejected, with reason)
- Filter by show, guard or result
- Booked vs entered report for each show

### Users
- List of customers with their booking history
- Enable or disable accounts

### Reports
- Revenue by movie, theatre and date range
- Occupancy per theatre

## Safety

- Only admin accounts can sign in
- Movies and shows that already have bookings are archived instead of deleted
- Confirmation prompts before cancelling, deleting or deactivating
- Admins cannot disable their own account

## Built with

React, Vite

Back to [[Home]]