# CinemaMax - Your Ticket to the Magic

A desktop cinema booking application built with **Python** and **CustomTkinter** as a Data Structures and Algorithms (DSA) course project. Users can browse movies, series and dramas, watch a trailer, pick a showtime, choose seats on an interactive seat map and get a ticket. All prices are in **Pakistani Rupees (PKR)**.

> **Note:** Payment is simulated (method selection only). No real money is processed.

## Features

- Animated intro screen, sign up and sign in (with input validation and hashed passwords)
- Home page with a rotating featured banner and rows for Movies, Series and Dramas
- Search across title, genre, year and language
- Details page with tagline, genre, duration, year, language, **Watch Now**, **Trailer** and a favourite (heart) button
- **My List** to save favourite titles
- 3-step booking flow: choose date and showtime, choose seats, get ticket
- Interactive seat map with a curved screen (available, booked and selected seats)
- Pricing in PKR: Standard Rs 800, Gold Rs 1,200, Platinum Rs 1,800 per seat plus a Rs 100 convenience fee
- Ticket with booking ID and barcode
- Movie feedback (star rating and comment) after booking, and app feedback from Settings
- Light and dark theme, saved between runs
- Responsive layout that adapts when the window is resized, and a Back button

## Data Structures Used

| Data structure | Where it is used |
|---|---|
| 2D Array | Seat grid of every show (booked / free), O(1) seat check |
| Array (list) | Movies and shows |
| Singly Linked List | Booking, user and feedback records |
| Hash Table (chaining) | Booking ID lookup, user lookup by email |
| Stack | Back-button history, undo of the last booking |
| Queue | Waiting list for full shows |
| Linear Search | Title / genre / year / language search |

All of these are implemented from scratch in `data_structures/` (no built-in shortcuts for the structure itself).

## Project Structure

```
cinema_booking/
├── main.py                 # entry point
├── config.py               # settings, prices, paths
├── prepare_assets.py       # builds poster and logo images
├── requirements.txt
├── data/                   # CSV storage (movies, bookings, users, feedback, favorites)
├── assets/posters/         # poster images
├── data_structures/        # linked list, hash table, stack, queue
├── models/                 # Movie, Show, Booking, User
├── services/               # booking, auth, feedback, favorites logic
└── gui/                    # screens and reusable components
```

The GUI only displays things; all logic lives in `services/` and the data structures in `data_structures/`.

## How to Run

1. Install Python 3.10 or newer.
2. Install the libraries:
   ```
   pip install -r requirements.txt
   ```
3. Put your poster images in `assets/posters/` (file names must match the `poster` column in `data/movies.csv`) and your logo as `logo.png`.
4. Start the app:
   ```
   python main.py
   ```
   The first run converts the images to the app size, later runs are fast.

## Adding Movies, Series and Dramas

Open `data/movies.csv` and add a row:

```
movie_id,title,category,year,genre,duration,language,tagline,synopsis,poster
D1,My Drama,drama,2025,Romance Drama,40min,Urdu,A short tagline.,A short story summary.,my_drama.jpg
```

`category` can be `movie`, `series` or `drama`. Showtimes are generated automatically for the next two days.

## Screenshots

| Home | Details |
|---|---|
| ![Home](<img width="1365" height="702" alt="image" src="https://github.com/user-attachments/assets/7808cb32-8d89-4aa8-8faa-49e9c766d6ad" />
) | ![Details](<img width="1365" height="712" alt="Screenshot 2026-12-28 155631" src="https://github.com/user-attachments/assets/2ca00626-aeb4-4f92-be10-36e23771b74a" />
) |

| Admin | Movies |
|---|---|
| ![Dashboard](<img width="1359" height="692" alt="Screenshot 2027-01-02 153758" src="https://github.com/user-attachments/assets/a5626f1c-e018-4e9c-9704-52e50f808043" />
) | ![Movies](<img width="1364" height="696" alt="Screenshot 2027-01-02 153932" src="https://github.com/user-attachments/assets/cbe57f58-929d-4e99-a846-f6b9c5c519eb" />
) |

## Future Work

- My Bookings screen with search, cancel and undo
- BST / AVL tree index of bookings, Min Heap for the next show
- Sorting algorithms (Bubble, Merge, Quick...) with a performance comparison
- Database instead of CSV, real payment gateway (JazzCash / Easypaisa)

## Author

**Laiba Maqbool**
Course: Data Structures and Algorithms
University: (write your university name here)

## Disclaimer

This is an educational project. Movie posters and titles belong to their respective owners.
