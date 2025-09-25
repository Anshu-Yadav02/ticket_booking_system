# ticket_booking_system
Title
Concurrent Ticket Booking System with Seat Locking and Confirmation

Objective
Learn how to implement a ticket booking system in Node.js that handles concurrent seat reservation requests safely using a seat locking mechanism. This task helps you understand how to manage in-memory state, handle concurrent access, and design a system that prevents race conditions during booking.

Task Description
Create a Node.js and Express.js application that simulates a ticket booking system for events or movie theaters. Implement endpoints to view available seats, temporarily lock a seat for a user, and confirm the booking. Design a seat locking mechanism so that when a seat is locked, it cannot be locked or booked by other users until it is either confirmed or the lock expires automatically (for example, after 1 minute). Store seat states in an in-memory data structure for simplicity. Include clear success and error messages for different scenarios, such as trying to lock an already locked or booked seat, or confirming a seat without a lock. Test your API by simulating concurrent requests to demonstrate that the locking logic correctly prevents double booking and ensures reliable seat allocation.
