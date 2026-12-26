# Venue Marketplace (VenueHub)

A static venue marketplace website for browsing and discovering event venues, built with HTML, CSS, and JavaScript. The site is branded "VenueHub" in the interface and lets visitors explore popular venues, search by city or event type, view venue details, save favorites, and submit a new venue listing through an add-venue form.

## Features

- **Home page** with a hero section and popular venue cards showing an image, location, rating, guest capacity, and price per day.
- **Venue search** (`pages/search.html`) that filters venue cards by city or event type (such as weddings, birthdays, corporate events, and parties).
- **Venue details page** (`pages/venue.html`) with a photo gallery, amenities (Wi-Fi, parking, AC, catering, and sound system), capacity, rating, price, and a booking form for selecting a date and number of guests.
- **Favorites / wishlist** (`pages/favorites.html`) — venues saved with the heart button are stored in the browser's `localStorage` and can be removed from the favorites page.
- **Add a venue** (`pages/add-venue.html`) form to submit a venue name, city, price per day, capacity, and image URL; submissions are saved to Cloud Firestore.
- **Login and sign-up pages** (`pages/login.html`, `pages/signup.html`) using Firebase Authentication with email and password.

## Tech Stack

- **HTML5** — page structure
- **CSS3** — styling in `css/style.css`
- **Vanilla JavaScript** — search filtering, favorites, and form handling (inline scripts plus `js/firebase.js`)
- **Firebase** — Authentication and Cloud Firestore, loaded from the Firebase CDN
- **`localStorage`** — persisting favorite venues in the browser

## Project Structure

```text
venue-marketplace/
|-- index.html            # Home page with popular venues
|-- css/
|   `-- style.css         # Site-wide styles
|-- js/
|   `-- firebase.js       # Firebase app, Auth, and Firestore setup
|-- pages/
|   |-- search.html       # Search venues by city or event type
|   |-- venue.html        # Venue details and booking form
|   |-- favorites.html    # Saved favorite venues
|   |-- add-venue.html    # Submit a new venue
|   |-- login.html        # Log in with Firebase Auth
|   `-- signup.html       # Create an account with Firebase Auth
`-- images/               # Venue images
```

## Running Locally

No build step or package installation is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/diyanshi-1/venue-marketplace.git
   cd venue-marketplace
   ```

2. Open `index.html` directly in a browser, or serve the folder with a local static server (recommended, since the pages use JavaScript modules):

   ```bash
   python -m http.server 8000
   ```

   Then visit `http://localhost:8000` in your browser.

Note: the login, sign-up, and add-venue features connect to Firebase, so they require an internet connection and a configured Firebase project.

## Related Project

- [VenueHub](https://github.com/diyanshi-1/venueHub) — a related venue booking platform by the same author.

## Author

Built by [Diyanshi Uniyal](https://github.com/diyanshi-1).
