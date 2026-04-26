
<!-- TABLE OF CONTENTS -->
## Table Of Content

- [About the project](#about-the-project)
    - [Features](#features)
    - [Work in Progress](#work-in-progress)
    - [Technologies Used](#technologies-used)
    - [Users](#users)
- [Getting Started](#getting-started)
    - [Installation](#installation)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## About The Project

TrackMyJobs is a comprehensive full-stack web application designed to streamline and organize the job application process. With TrackMyJob, users can easily track their job applications and monitor the progress of their job search.



## Technologies Used
  TrackMyJob is built using the following technologies:

### Front-end:

- React.js for building the user interface
- Redux for state management
- Axios for API communication

### Back-end:

- Node.js for server-side development
- Express.js for building the RESTful API
- MongoDB for the database

### Other tools and libraries:

- Styled Components for UI components
- Moment.js for date and time manipulation
- Bcrypt for password hashing
- JSON Web Tokens (JWT) for secure authentication


<!-- GETTING STARTED -->

## Getting Started


### Installation

#### Installing Locally

1. Clone the repository:

   ```sh
   git clone https://github.com/samarthshete/job-app-mern   ```

2. go to project folder

   ```sh
   cd job-app-mern
   ```

3. install dependencies

   ```bash
   npm run install
   ```

4. Environmental Variables Set up

   - Here are the environmental variables that needs to be set in the `.env` file in the **server directory**.
   - These are the default setting that I used for development, but you can change it to what works for you.

   ```
     PORT=5000
     MONGO_URL=<Your mongodb url>
     JWT_LIFETIME=1d
     JWT_SECRET=<any secret value of your choice>
   ```

5. Run development server

   ```sh
   npm start
   ```

 

# TrackMyJob
