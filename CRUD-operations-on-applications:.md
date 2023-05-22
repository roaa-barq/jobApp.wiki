# Description post(applay for a job):
  Job seekers will be able to apply for jobs by submitting their
  resumes and cover letters through the platform.
  applying and adding pdf resumes using multer, and its stored as binary data =buffer.
  Through this api, an apply will be created containing a special id ,name, email ,phone, cover letter and resume
  and the response of it will be a message that tell you if the operation succeeded or not.
  http://localhost:3001/apply.
![Screenshot (708)](https://github.com/roaa-barq/jobApp/assets/93736802/7268c059-8bc5-4bfb-95f7-9823f674a3d5)


# Description get(retrieve all job applications):
 Employers will be able to view applications through the platform.
 http://localhost:3001/applicaions/64675c45748f32db9b42bd5b.
![Screenshot (713)](https://github.com/roaa-barq/jobApp/assets/93736802/6aa77a8f-c5ac-4498-af69-4d48a51d6db3)


# Description Put(update application):
  Job seekers can change their application such as name, email , phone and cover letter.
 http://localhost:3001/applicaions/64675c45748f32db9b42bd5b
 
![Screenshot (711)](https://github.com/roaa-barq/jobApp/assets/93736802/4cbe7341-77bb-4356-9199-d806fda5abb3)

# Description Delete(delete application):
  Job seekers can delet thier application and the response will be a failed or succsecful message
  http://localhost:3001/applicaions/64675c45748f32db9b42bd5b.

![Screenshot (713)](https://github.com/roaa-barq/jobApp/assets/93736802/24054fac-c8c8-4ee3-b662-a3481c6d3e41)

# Description get(display all applications):
  router.get('/applications',UserController.getAllApplications);.

![Screenshot (721)](https://github.com/roaa-barq/jobApp/assets/93736802/54dd215c-6ca8-4d86-b418-5ceb355432c5)

# Description get(to download a resume of specific application as pdf file):by its id
  router.get('/applications/:id/resume',UserController.getResumeOfSpecificApplication ).
![Screenshot (715)](https://github.com/roaa-barq/jobApp/assets/93736802/909bca14-044d-49eb-a2d3-c1ed90dff005)

# Description get( retrieve all its applications, by user email since email is defined unique):
  router.get('/applications/:email',UserController.getMyApplicationsByEmail);

![Screenshot (717)](https://github.com/roaa-barq/jobApp/assets/93736802/efe2fbb1-8cdd-4655-b0a1-c79c435962ee)










