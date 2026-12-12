I tested my application by adding updating deleting and searching contacts. I also checked if the sorting button was working and if contacts was getting saved after closing the application.

I used pytest for automated testing. I made 26 tests to check different functions in my application. I also tested empty names duplicate phone numbers and searching for contacts that does not exist.

For performance testing I generated 100 1000 and 5000 contacts and checked how much time each algorithm takes.

From my results I found that dictionary lookup was faster when finding contacts by phone number. Merge sort was also much faster than bubble sort when there was more contacts.

With 5000 contacts bubble sort took around 3155 milliseconds and merge sort took around 23 milliseconds. This helped me understand why choosing the right algorithm is important when working with large amount of data.