# Welcome to the Movie Booking System Wiki!
managing movie bookings. Users can add movies, list them and update or delete. The application also allows users to save and load movie data from a JSON file.

## Features:
- Add, list, update, delete, and archive movies.
- Book movies for customers.
- Manage bookings.
- Supports multiple file formats for storing movie data (e.g., JSON, XML).

## Table of Contents:
- [Usage](Usage)
- [Features](#features)
- [API Reference](API Reference)

### Usage
Once the application is running, you will see a menu with the following options:

- 1. Add a movie
- 2. List all movies
- 3. Update a movie
- 4. Delete a movie
- 5. Search movies
- 6. Book a movie
- 7.Search Movie
- 8. List all bookings
- 9. Cancel a booking
- 10. Save movies
- 11. Load movies
- 11. Exit

### Features
- Add a movie
- List all movies
- Update a movie
- Delete a movie
- Search for movies
- Book a movie
- List all bookings
- Cancel a booking
- Save and load movies from a JSON file

# Api Reference
## Classes
### Movie
- **data class Movie (var name: String, var showTime: String, var isMovieArchived: Boolean)**data class Movie (var name: String, var showTime: String, var isMovieArchived: Boolean)
- **
    data class Booking(val customerName: String, val movie: Movie)
**

## Controllers


### MoviesApi

- **fun addMovie(movie: Movie): List<Movie>**
- **fun listMovies(): String**
- **fun deleteMovie(indexToDelete: Int): Movie?**
- **fun updateMovie(indexToUpdate: Int, movies: Movie?): Boolean**
- **fun searchByMovie(searchString: String): String**
- **fun numberOfOrders(): Int**
- **fun bookMovie(customerName: String, movieIndex: Int): Boolean**
- **fun listBookings(): String**
- **fun deleteBooking(customerName: String): Boolean**
- **@Throws(Exception::class) fun load()**
- **@Throws(Exception::class) fun store()**








