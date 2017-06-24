# TokuCinema Application Architecture
![Application Architecture Diagram](https://9ff8qa.by3301.livefilestore.com/y4mqru9Q4pPf7q-KHC0dXUf1eEuTTlRGdJza8fXuChBQOxeDecnYfI8NcwCGks5Thq4bbjvLtHjgXA37ttlLIhES2SC9FPrX1RyKQ4AedRcrpIV2HnudC-tWqfz6k2AkMfuAOxQO1PyWDfTqRuUBJG2a8gd-Q_K6BJ36S7JUQp910zwqrrKqv8dN9K4r4rSQg_rw69FETocvxZs9wtLyVav7Q?width=492&height=689&cropmode=none)

## Summary
The application currently exists as an Angular based single page app (SPA) that is hosted on Azure.  The Angular app, which is made up of entirely front-end code, communicates with a Firebase database for asynchronous data storage.  Firebase stores references to files (mostly images) that are hosted elsewhere on the web; these files are downloaded by the front-end as needed.

### Highlights Breakdown
- Front-end: Angular Framework based SPA
  - Front-end hosting: Microsoft Azure
- Back-end: Firebase
  - Back-end hosting: Google Cloud Services
- File Storage: Internet (Long term solution TBD)