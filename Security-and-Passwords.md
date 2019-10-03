# Hashing Function
Cannot go backwards from the hash to figure out what the password is. 

When a user puts their credentials in the database, it's saved in the database as a hash. You just re-run the user's input and rerun it through the hashing function to check if the output is the same as what's stored. 

If you send a word through the hashing function, it will come out the same every time. Like, Xvwzaflz0. 

The downside is that as a user, if you use the same password every single time, the hacker can analyze the most common hashes and learn the hashes. 

So, we combine hashing function + salt.

## Hashing + Salt
salt is a randomly generated piece of text that occurs when you sign up for a site. When it first hashes the pashword, it sticks the salt on the front of the password and then hashes the entire thing. 

## bcrypt
Making sure the hashing function is good, and that the salt is good, is hard and not a good idea. Bcrypt is what we use b/c it's tested and open source. 