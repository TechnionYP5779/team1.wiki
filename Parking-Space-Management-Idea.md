User stories: 
- 1. As a user, I would like to offer my parking spot to an unlimited/limited time, so that other users will be able to order.
- 2. As a user, I would like to be able to see a list of my offered parking spots and edit if needed. ( make sure to notify users whose orders are pending )
- 3. As a user, I would like to order a parking from the available parking orders list. (limit: 15 m , max: 24 h)
- 5. As a user I would like to see the list of all available orders.**
- 6. As a user, I would like to sort the parking spots based on location.
- 7. As a user, I would like to update the price of my parking spot.
- 8. As a user, I would like to filter the list of available parking spots, based on price.
- 9. As a user, I would like to review other sellers and the parking spots
- 10. As a user, I would like to have a list of favorites locations ( Home, Work, etc.. )
- 11. As a user, I would like to add pictures of the parking spot
- 12. As a user, I would like to be able to see pictures of the parking spot
- 13. As a user, I would like to see that the parking spot is suitable for my car
- 14. As a person, I would like to be able to subscribe to the system
- 15. As a user, I would like to be able to log in to the system
- 16. As a person, I would like to be able to unsubscribe to the system
- 17. As a person, I would like to be able to chat with the owner/seller.
- 18. As a user, I would like to filter the list of available parking spots, based on parking spot conditions - shadow and soil.
- 19. As a seller, I would like to get the money for the orders based on PayPal ( or some other interface for paying )
- 20. As a user, I would like to know how much time it will take me to get to the parking
- 21. As a user, I would like to search for parking spots based on location**
- 22. User's comments on this parking
- 23. As a user, I would like to be able to see a list of my orders and edit if needed**
- 24. As a user, I would like to get recommended parking spots based on favorite locations
----------------------------------------------------------------
Let's classify the issues to upcoming sprints on sprints :
- 4. Offer parking spots - make a time limit. 
- 5. As a user, I would like to order a parking from the available parking orders list. (limit: 15 m , max: 24 h)
- 6. As a user I would like to be able to see a list of my orders, and edit if needed
- 7. . As a user, I would like to be able to see a list of my offered parking spots and edit if needed. ( make sure to notify users whose orders are pending )
- 8. As a user I would like to filter the list of available parking spots, based on parking spot conditions - shadow and soil.
- 9. As a user I would like to filter the list of available parking spots, based on price
- 10. As a user I would like to search parking spots based on location
-----------------------------------------------------
Sprint 12/12: sprint moto - this is buying & selling of parking spots
- 1. As a person, I would like to be able to subscribe to the system
- 2. As a user, I would like to be able to log in to the system
- 3. As a user I would like to see the list of all available parking spots. 
working on a local DB
- 4. As a user I would like to offer my parking, so that other users will be able to order.
NICE TO HAVE - 
- 11. As a user, I would like to update the price of my parking spot
-----------------------------------------------------
Team :
Yoav & Yarin are working on this project for the upcoming 12/12 sprint

-----------------------------------------------------
Tables:
- Transactions with 5 columns:
    - Transaction id which is the key of this table
    - Seller username which is a foreign key from the table Users
    - Buyer username which is also a foreign key from Users
    - Starting time
    - Ending time
- Users with 3 columns:
    - Username which is the key of this table
    - The email which is unique and cannot be null
    - Password
- Parking Spots with 4 columns:
    - Parking id which is the key of this table
    - Owner username which is a foreign key from the table Users
    - The location which cannot be null
    - Asking price which is a positive number

More columns may be added in the future to Parking Spots in order to support more features such as different size parking spots.