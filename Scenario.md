The average response times for a system have been steadily increasing. The flow of the system is thus:
1. The user clicks on an ad
2. The user is redirected to a web handler with the id of the ad in the query string
3. The web handler checks to make sure the ad id is in the query string then looks up the destination url form the database
4. The click is recorded in the database with the ad id, the user’s ip, useragent and timestamp
5. The user is redirected to the destination page
6. Why do you think the system’s response time is slowing down? (Identify the bottlenecks of the system)
7. Which of the bottlenecks would you address first? Why?
8. What would you do to address these bottlenecks? 
----------------------------------------------------------------------------------------------------------------------------
So here are the bottlenecks that may cause the response time to increase.
1. The important bottle neck is that if each and every time we are storing the data in the Data Base and if there is indexing on the table then as the time goes on the responsiveness become slow as the data need to be stored in the Data Base and then to create the index for the record inserted. For a table having huge amount of records inserted and having the table indexed then that slows down the response time over the time. So, to overcome this make use of auto increment id on the table rather than using index on the table.
2. The other bottleneck is a when ever the application tries to insert data into the data base it need to establish a connection to the data base which reduces the performance and to over come this make use of Connection Polling allows us to reuse connections rather than create a new one every time when application tries to connect to Data Base.
3. Making use of query string is prone to Ethical Hacking so we can go ahead and use of sessions rather than using query string.
4.The one thing is that if we can check the id in client side rather than going to database reduces the response time of the application.