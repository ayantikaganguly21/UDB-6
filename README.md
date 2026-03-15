# UDB-6
Q1. Display employee name and salary only.
db.employees.find({}, {name:1, salary:1, _id:0})

Q2. Find employees working in HR department.
db.employees.find({department:"HR"})

Q3. Find employees whose salary is between 50,000 and 80,000.
db.employees.find({salary:{$gte:50000,$lte:80000}})

Q4. Display employees from Kolkata city.
db.employees.find({city:"Kolkata"})

Q5. Sort employees by experience in ascending order.
db.employees.find().sort({experience:1})

Q6. Display top 5 most experienced employees.
db.employees.find().sort({experience:-1}).limit(5)

Q7. Update salary of employee with emp_id 102 to 48,000.
db.employees.updateOne(
 {emp_id:102},
 {$set:{salary:48000}}
)

Q8. Increase salary of all IT employees by 10,000.
db.employees.updateMany(
 {department:"IT"},
 {$inc:{salary:10000}}
)

Q9. Update designation to "Senior Developer" for IT employees having experience more than 5 years.
db.employees.updateMany(
 {department:"IT", experience:{$gt:5}},
 {$set:{designation:"Senior Developer"}}
)

Q10. Delete employees whose experience is less than 2 years.
db.employees.deleteMany({experience:{$lt:2}})

Q11. Display employees who are not from Delhi.
db.employees.find({city:{$ne:"Delhi"}})

Q12. Find employees whose designation is Developer and salary greater than 60,000.
db.employees.find({designation:"Developer", salary:{$gt:60000}})

Q13. Display employees working in IT or Finance department.
db.employees.find({department:{$in:["IT","Finance"]}})

Q14. Display employees sorted by department and then by salary.
db.employees.find().sort({department:1, salary:1})

Q15. Count total number of employees in the company.
db.employees.countDocuments()

Q16. Display employees whose salary is not equal to 50,000.
db.employees.find({salary:{$ne:50000}})
