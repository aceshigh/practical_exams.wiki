using System;
using System.Linq;
using System.Collections.Generic;

namespace LinqWithClasses
{
    class Employee
    {
        public string Name { get; set; }
        public int Id { get; set; }
        public decimal Salary { get; set; }
        public Department Department { get; set; }
        public Role Role { get; set; }
    }

    class Department
    {
        public string Name { get; set; }
        public int Id { get; set; }
    }

    class Role
    {
        public string Name { get; set; }
        public int Id { get; set; }
    }

    class Program
    {
        static void Main(string[] args)
        {
            var employees = new List<Employee>()
            {
                new Employee { Name = "John Smith", Id = 1, Salary = 50000, Department = new Department { Name = "IT", Id = 1 }, Role = new Role { Name = "Developer", Id = 1 } },
                new Employee { Name = "Jane Doe", Id = 2, Salary = 60000, Department = new Department { Name = "HR", Id = 2 }, Role = new Role { Name = "Manager", Id = 2 } },
                new Employee { Name = "Bob Johnson", Id = 3, Salary = 55000, Department = new Department { Name = "IT", Id = 1 }, Role = new Role { Name = "Developer", Id = 1 } },
                new Employee { Name = "Samantha Smith", Id = 4, Salary = 70000, Department = new Department { Name = "IT", Id = 1 }, Role = new Role { Name = "Manager", Id = 2 } },
                new Employee { Name = "Mike Jones", Id = 5, Salary = 65000, Department = new Department { Name = "HR", Id = 2 }, Role = new Role { Name = "Developer", Id = 1 } },
            };

            var specificRole = from e in employees
                              where e.Role.Name == "Developer"
                              select e;

            Console.WriteLine("Employees with specific role:");
            foreach (var employee in specificRole)
            {
                Console.WriteLine(employee.var specificDepartment = from e in employees
                                where e.Department.Name == "IT"
                                select e;

        Console.WriteLine("\nEmployees in specific department:");
        foreach (var employee in specificDepartment)
        {
            Console.WriteLine(employee.Name);
        }

        var aboveSalary = from e in employees
                          where e.Salary > 60000
                          select e;

        Console.WriteLine("\nEmployees earning above a specific salary:");
        foreach (var employee in aboveSalary)
        {
            Console.WriteLine(employee.Name);
        }

        Console.ReadLine();
    }
}
}

Copy code
In this example, three classes "Employee", "Department" and "Role" are defined with properties like name, id, and salary.
A list of "Employee" objects are created and added to it.
LINQ is used to query the list and display employees with a specific role, in a specific department and earning above a specific salary.

This will output:
Employees with specific role:
John Smith
Bob Johnson
Mike Jones

Employees in specific department:
John Smith
Bob Johnson
Samantha Smith

Employees earning above a specific salary:
Jane Doe
Samantha Smith

Copy code
It should be noticed that the use of classes and objects allows for more complex data structures and relationships, and LINQ makes it easy to query and filter this data.



