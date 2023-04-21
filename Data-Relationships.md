## Data Models
![uml](https://user-images.githubusercontent.com/56360563/233702337-b00db4f0-44be-4d91-aa1f-3e5aa465a1c3.png)

Pictured above is a UML diagram displaying how data objects are represented and stored in this project.

Users are represented by the User model. There are two types of users, ADMINs and USERs. Each user has unique data pertaining to them. This includes:
- username - their username
- email - their email
- password - their password
- role - the user's role
- coins - the amount of coins they own
- tradesSent - a one to many relationship with the `Trade` table
- tradesReceived - a one to many relationship with the `Trade` table
- followers - a one to many relationship with the `Follows` table
- following - a one to many relationship with the `Follows` table

The `Follows` table is a one to many relationship. When a user follows another user it creates a new row in `Follows`. This structure helps keep all information organized. 

The `Card` table represents all the cards. Every time a user opens a Pack a new Card is created. Given that cards are generated based on a random GIF from GIPHY, there exists a near infinite number of cards. Every card has an `ownerId` and `owner` which represent the owner of the card. Additionally, we track the `Pack` that a card was opened from. 