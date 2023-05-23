To register a user you send email and password as body
using server_URL/register API
auth_controller will handle the request and check if email is duplicate by calling AuthServices.getUserByEmail(email) which uses findOne() property that returns true if it already exists (duplicate). if not ,it register them.
also it encrypt the password using bcrypt package.
![Screenshot (278)](https://github.com/roaa-barq/jobApp/assets/93089580/15790405-373c-4726-9fbb-eb71d099e4ed)
_______________________________________________________________________________________________________________
to login a user, the same way authController handle the request, by hanfling email and password from body and check if the user exists, then uses comparePassword property that decrypt the password and compare it with one in database
![Screenshot (279)](https://github.com/roaa-barq/jobApp/assets/93089580/42861784-dc45-40db-ae68-e8bd42ad0012)
