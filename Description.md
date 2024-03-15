# Header
Header allows to navigate between Login and Home if not logged in and Profile and Home if logged in. Header is displayed on every page.

# Homepage
## Movie cards
On homepage it is possible to see all the movies that are available. Every movie has name, genres, age limit, start lime, run time, language, price for one ticket, picture and description.
Movies also have rating that comes from api request and recommendation percentage, that is calculated based on the users wathched movies (bookings). If user is not logged in or does not gave any bookings, the recommendation percentage is 0. Else, it is calculated based on watched genres. 
All movies are sorted by rating and recommendation percentage in descending order, so it will be comfortable for user to search for something to watch.

## Search filter
Homepage has four criteria by what the movies can be searched:
- **Age limit:** every movie have age limit, 3 in total - Child for 12, Teen for 15 and Adult for 18. Only one age limit can be chosen at once. Search also works if there is no chosen age limit.
If age limit is chosen, shown movies can have same or smaller age limit than desired. Thought behind it is that teen (age 15) is already allowed to watch 12 rated movies and so on.
- **Language:** movie theatre has 2 available languages, estonian and english. User can select one or none languages to search for.
- **Start time:** there are three possible options: Morning - 9am. Afternoon - 12am and Evening - 6pm. Can be chosen one or none. Shows movies that start at or past chosen time.
- **Genre:** 8 genres that are available in movie theatre, user can chose none, one or multiple genres to search by.
**User can choose none, one or multiple filters, in case of none, all the movies are shown.**

When the movie is chosen user clicks anywhere on the movie card to book seats.

# Seats
When clicking on movie, the movie info, such as name, genres, age limit, language, start time, run time and description is displayed. There are price that varies depending on quantity of chosen seats.
Seats are displayed in rows, ten seats per row. available seats are green and already booked ones red.
User must input desired number of seats and click select seats. The best recommended seats will be displayed with yellow. Best meaning next to each other (if multiple), in the centre vertically and horizontally.
Only when seats where recommended, user can unselect them and chose its own ones. It is not possible to select more seats than asked for and it is not possible to select already booked ones.

When user is satisfied with seats, Buy button must be pressed. If user is logged in, the website navigates to the confirm page, else, to the login page.

# Confirm page
Accessible only if logged in.
Confirm page displays all the booking data such as all movie information plus price for the amount of tickets and chosen seats.
It is possible to confirm reservation by pressing Confirm tickets button or cancel the process by clicking Cancel button, which navigates back to the certain movie. 

When the confirm button is pressed, the tickets are bought which means that chosen seats are no loner available for other users and booking is saved.

# Profile
Profile displays user information such as name and email address (username). 
If user has booking they are also displayed (image, genre, age limit, start time, run time, language, price for the booking, booked seats, description).
It is possible to log out by clicking logout button, which navigates to the login page.

# Login
If user has an account, it is possible to log in using email address as username and password. If not, it is possible to navigate to register page by clicking Sign up.

# Register
Page that allows user to create an account. User must enter name, email address and password, which must be also repeated. 
If user already has an account it is possible to click Sign in to navigate to login page, or choose it from the header.


