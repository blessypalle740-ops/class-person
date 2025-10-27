# class-person
class Person:
    def Person_info(self,name,age):
        print('Inside Person class')
        print('Name:', name, 'Age:', age)

# Parent class 2
class Company:
    def Company_info(self, company_name, location):
        print('Inside Company class')
        print('Name:', company_name, 'location:', location)

# Child class
class Employee(Person, Company):
    def Employee_info(self, salary, skill):
        print('Inside Employee Class')
        print('Salary:', salary, 'Skill:', skill)

# Create object of Employee
emp = Employee()
# access data
emp.Person_info('Jessa', 28)
emp.Company_info('Google', 'Atlanta')
emp.Employee_info(12000, 'Machine Learning')
        
