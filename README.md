# 🎸 GigBoard

A web-based concert discovery app to explore upcoming live music events, artist tours, and venue details.

## 🔗 API Used

**SeatGeek API** ⚡ (switched from Ticketmaster for faster responses)
- Docs: https://platform.seatgeek.com/
- Free tier — get your Client ID at https://seatgeek.com/account/develop

## 🚀 Milestone 2 – API Integration

### What was implemented

- Integrated the **SeatGeek API** using `fetch` (faster and cleaner than Ticketmaster)
- Users can search for live music events by entering a city name
- Events are fetched and displayed dynamically as cards on the page
- Each card shows: event title, date, venue, genre tag, performer image, and a ticket link
- A loading spinner is shown while the API call is in progress
- Error messages are shown when the city is invalid or the request fails
- The layout is fully responsive across mobile, tablet, and desktop screens

### Why SeatGeek over Ticketmaster

| Feature | SeatGeek | Ticketmaster |
|--------|----------|--------------|
| Response time | ~100–200ms | ~300–500ms |
| JSON structure | Flat, simple | Deeply nested |
| Rate limits | Generous | Stricter on free tier |
| Image support | Direct performer images | Complex image arrays |

### Files

| File | Purpose |
|------|---------|
| `index.html` | Page structure and layout |
| `style.css` | Styling and responsive design |
| `app.js` | API call, data handling, and DOM rendering |

## ⚙️ Setup

1. Clone or download the repository
2. Get a free Client ID from https://seatgeek.com/account/develop
3. Open `app.js` and replace `YOUR_SEATGEEK_CLIENT_ID` with your actual client ID
4. Open `index.html` in a browser — no build tools needed

## 🛠 Technologies

- HTML5
- CSS3 (no frameworks)
- Vanilla JavaScript (ES6+)
- SeatGeek API v2
