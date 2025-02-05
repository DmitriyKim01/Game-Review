# Game Review


Project Subject: Analysing the correlation between a game's review and its sales in multiple continents.


[Demo](https://five20-project-do-kim-banh.onrender.com)

![GameReviewUI](./screenshots/welcome.png)

Description: The app will initially display a welcome screen and allows users to search for a specific Game's details and reviews. It will be accompanied with a chart displaying their sales. The Reviews of the game will be shown below as it will be lazy loaded. 


## Missing Files

Unfortunately, due to academic integrity reasons, I am not allowed to show the source code of the project until 2026.

## Features React Application

- Navigation:
    - Start Screen
    - Game details screen

- Combination of 2 datasets: Video Game Sales + MetaCritics
- Searching for a game
- Filtering games by (title, developer, genre, platform, page limit)
- Custom made pagination component
- Validating for the XSS injection 
- Displaying details of the game
- Displaying Reviews of a specific game (lazy loaded)
- Displaying the average score/rating of the game as a Star Chart.

## Features Express Server

- Connect Node and MongoDB server
- Create a seeding script that can populate database from json file
- Cache the text and static files requests
- Test REST api using mocha, chai and supertest
- Fetch data using extensive query system: page, limit, skip, genre, etc.
- Create a dedicated router for every collection


## Features REST-API

### Games Sales

Returns the total sales of a specified game

```http
  GET /api/sales/:game
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `game` | `string` | Game Name (Minecraft, Dota, Sims)|

### Specific Game Info

Returns the details of a game to a specific console 

```http
  GET /api/games/:game/:platform
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `game` | `string` | Game Name (Minecraft, Dota, Sims) |
| `platform` | `string` | Platform Name (PC, PS4, X360) |

### Reviews Info

Returns the reviews of a specific game with the information of their review description and score

```http
  GET /api/reviews/:game
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `game` | `string` | Game Name (Minecraft, Dota, Sims) |

## Structure

There are two directories in the __root__ of the project.

* The Express server is in `server/`
* The React app is in `client/`
* The server responsd to API calls and serves the __built__ React app.

There are 3 package.json files -- see what `scripts` they define.


## Setup

To install all the dependencies and build the React app run:

```
npm run build
```

## To run the app

### Just the client

If `game-review/package.json` has a `proxy` line, remove it. 

```
cd client
npm run dev
```

### Just the server

```
cd server
nodemon ./bin/www
```

### Client and Server

```
cd client
npm run build
nodemon ./bin/www
```


## Preview

### Home page

![GameReviewUI](./screenshots/welcome.png)

### Games Collection

![GameReviewUI](./screenshots/games.png)

### Specific Game Chart 

![GameReviewUI](./screenshots/charts.png)

### Specific Game Reviews

![GameReviewUI](./screenshots/reviews.png)

## Dependencies/Attributions

We considered using the following libraries:
| Bar Chart                                 | Star rating Chart                   | Pie Chart                                   |
|-------------------------------------------|-------------------------------------|---------------------------------------------|
| [Bar Chart Link](https://www.chartjs.org/docs/latest/) | [Star rating Chart Link](https://www.npmjs.com/package/react-star-ratings) |  [Pie Chart Link](https://recharts.org/en-US/)  | 

## Licenses

- [MIT](https://www.mit.edu/\~amini/LICENSE.md)
- [OpenDataCommons.org](https://opendatacommons.org/licenses/by/1-0/index.html)
- [uiverse, gsperandio](https://uiverse.io/gsperandio/shaggy-kangaroo-12)
- [uiverse, csemszepp](https://uiverse.io/csemszepp/tiny-firefox-14)
- [uiverse, vinodjangi](https://uiverse.io/vinodjangid07/afraid-falcon-17)
- [Software Developer Diaries](https://www.youtube.com/watch?v=CT-72lTXdPg)
- [w3schools](https://www.w3schools.com/jsref/met_element_scrollintoview.asp)

## Credits (Datasets)

- [Sunil Pateel](https://www.kaggle.com/sunilpateel)
- [Asaniczka](https://www.kaggle.com/asaniczka)
- [Video Game Sales](https://www.kaggle.com/datasets/asaniczka/video-game-sales-2024)
- [MetaCritics Dataset](https://www.kaggle.com/datasets/sunilpateel/metacritic-game-reviews)

## Authors

- [@DmitriyKim01](https://gitlab.com/DmitriyKim01)
- [@TonyDo11](https://gitlab.com/TonyDo11)
- [@Uyen Dinh Michelle Banh](https://gitlab.com/DiscordMod)

