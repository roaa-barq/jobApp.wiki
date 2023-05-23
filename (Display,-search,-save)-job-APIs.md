# Description Get (display all jobs):
  Job listings will be displayed on the platform and made available for search by job seekers.
  Get http://localhost:3001/jobs
  
![Screenshot (704)](https://github.com/roaa-barq/jobApp/assets/93736802/08e9ce61-78df-4935-9a90-b18d145036da)

# Description Get(Job Search Functionality):
  Job seekers will be able to search for jobs using filters such as job title, location, and salary range. for salary range, the job model has property of salary, and they will also be able to save job searches  future reference.
which means that any search has been done it is stored in jsavedJobs collection
  http://localhost:3001/jobs?jobTitle=engineer&minSalary=50000&maxSalary=100000
we use find() as JobModel.find() to return the list of all jobs, then it applies the filter upon parameters of search query one by one
using filter() method which Returns the elements of an array that meet the condition specified.
   the API has request parameters of minSalary and maxSalary and if the salary is larger than minSalary and lower than maxSalary then its added to the filteredJobs.
 ![Screenshot (722)](https://github.com/roaa-barq/jobApp/assets/93736802/846a892d-071b-439f-a64f-c24276cef381)

# Description Get(SavedJobs):
  to be able to save job searches for future reference jobs searches are stored in saved Jobs Collection.
  router.get('/getSavedJobs',UserController.getSavedJobs); . http://localhost:3001/getSavedJobs

  ![Screenshot (707)](https://github.com/roaa-barq/jobApp/assets/93736802/6984a5a5-c05e-40de-9786-24e8cf92e04b)



