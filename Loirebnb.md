Welcome to the loire-bnb wiki!

# Loirebnb

Loirebnb is a Loire Valley wine-focused airbnb clone. Users can find wineries, book tastings, leave reviews, and save wineries for later. Users can also create and list their own wineries. The seeder data consists of real wineries and winemakers that exist in the Loire, favorites of the developer.

Loirebnb was built with PostgreSQL, Sequelize, Express and Javascript in the backend, and React, Redux and Javascript in the frontend with plain CSS.

live link: http://www.loirebnb.herokuapp.com

## Features

### 1. Wineries(Spots)

- Wineries is a full CRUD feature. Users can create a winery, checkout pages for each winery on the platform, update details of their winery, and delete wineries that they are the owner of. The CREATE functionality is enhanced with `Google Places API` autocomplete functionality, to speed up the form process, and there is also drag and drop image-upload ability, thanks to the `Cloudinary Upload API`. The READ functionality is enhanced with `Google Maps Javascript API`, with the `/wineries` component rendering all wineries on the platform on a google map. Users can also save wineries to their saved wineries list to keep track of wineries they might like to visit.

### 2. Tastings(Bookings)

- Tastings is a full CRUD feature. Users can book tastings with any winery on any date in the future, choosing a time from a list of available appointment times. The time list is programatically filtered to only show available times that have yet to be booked. Users can manage their tastings at `/mytastings` which can be found in the menu in the top right corner. Users can see a list of all their tastings as well as reschedule or delete scheduled tastings.

### 3. Reviews

- Reviews is a full CRUD feature. Users can create, read, update, and delete reviews for each winery on that specific winery's page.