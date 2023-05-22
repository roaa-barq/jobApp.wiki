CRUD operations:

in our application, we implemented some of the CRUD operations which are the basic operations a software application should be able to perform (Create, Read, Update, Delete)

for creation, we used this API "/addJob” to create a new job using the POST method. this API should accept this body object: 

{

jobTitle: String,

description: String,

requirements: String,

salary: Number

}

And returns this object: 

{

status: boolean,

success: String

}

![WhatsApp Image 2023-05-21 at 9 08 21 PM](https://github.com/roaa-barq/jobApp/assets/52343442/8077f7e7-5391-4316-b401-4487283c088e)


for updating, we used this API “/jobs/:id” to update a specific item using the unique ID passed as a parameter to the API. This API should have a body object of the updated data and returns status 200 ‘OK’ with the new item data.

for deleting, we used this API “router.delete('/jobs/:id',UserController.deleteJob); //delete” to delete a specific  item using the unique ID. This API has no body but it returns 200 response status and an object contains a message: 

{

message: “Job deleted successfully”

}
