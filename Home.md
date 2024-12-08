# Movie Booking System Wiki

Welcome to the **Movie Booking System** Wiki! This system allows users to manage movie bookings, including adding, listing, updating, deleting, and archiving movies. The system also supports booking movies for customers and managing the booking process, as well as saving and loading movie data from a JSON file.

---

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Usage](#usage)
- [API Reference](#api-reference)
- [Classes](#classes)
- [Controllers](#controllers)
- [Persistence](#persistence)

---

## Overview
The **Movie Booking System** is a Kotlin-based application designed for managing movie bookings. It allows users to:
- Add and manage movies.
- Book movies for customers.
- Manage bookings (list, delete, or cancel).
- Persist movie and booking data in JSON format.

---

## Features
- **Add, List, Update, Delete, Archive Movies**: Users can manage the movie catalog.
- **Book Movies for Customers**: Book movies for users by associating customer names with specific movie indexes.
- **Manage Bookings**: Users can view, cancel, or delete bookings.
- **Supports JSON Persistence**: Movie and booking data are stored in a JSON file for easy persistence.

---

## Usage
Once the application is running, users will be presented with a menu offering the following options:

1. **Add a Movie**: Add a new movie to the system.
2. **List all Movies**: View all movies in the system.
3. **Update a Movie**: Modify the details of an existing movie.
4. **Delete a Movie**: Remove a movie from the system.
5. **Search for Movies**: Search for movies based on the title.
6. **Book a Movie**: Book a movie for a customer.
7. **List all Bookings**: View all existing bookings.
8. **Cancel a Booking**: Remove an existing booking.
9. **Save Movies**: Save the current movie and booking data to a JSON file.
10. **Load Movies**: Load movie and booking data from a JSON file.
11. **Exit**: Exit the application.

---

## API Reference

### Classes

#### Movie
- **Movie(name: String, showTime: String, isMovieArchived: Boolean)**
  - Represents a movie in the system. Contains:
    - `name`: The name of the movie.
    - `showTime`: The time when the movie is showing.
    - `isMovieArchived`: A flag indicating whether the movie is archived.

#### Booking
- **Booking(customerName: String, movie: Movie)**
  - Represents a booking made by a customer for a specific movie.

---

## Controllers

### MoviesApi
The `MoviesApi` class manages movie-related actions like adding, updating, deleting, and listing movies. It also manages bookings and persists data to a file using a serializer.

- **fun addMovie(movie: Movie): List<Movie>**
  - Adds a new movie to the system.
  
- **fun listMovies(): String**
  - Lists all movies in the system.
  
- **fun deleteMovie(indexToDelete: Int): Movie?**
  - Deletes a movie by its index in the list.
  
- **fun updateMovie(indexToUpdate: Int, movie: Movie?): Boolean**
  - Updates an existing movie with new details.
  
- **fun searchByMovie(searchString: String): String**
  - Searches for movies by name.

- **fun bookMovie(customerName: String, movieIndex: Int): Boolean**
  - Books a movie for a customer.

- **fun listBookings(): String**
  - Lists all bookings.

- **fun deleteBooking(customerName: String): Boolean**
  - Deletes a booking by customer name.

- **@Throws(Exception::class) fun load()**
  - Loads movie and booking data from a file.

- **@Throws(Exception::class) fun store()**
  - Saves movie and booking data to a file.

---

## Persistence

### JSONSerializer
The `JSONSerializer` is responsible for reading and writing movie and booking data from and to a JSON file.

- **fun read(): Any?**
  - Reads and deserializes data from a JSON file.
  
- **fun write(obj: Any?)**
  - Serializes and writes data to a JSON file.

---
