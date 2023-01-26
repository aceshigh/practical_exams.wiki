using System;
using System.Linq;

namespace LinqExample
{
    class Program
    {
        static void Main(string[] args)
        {
            // Create an array of integers
            int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

            // Use LINQ to query the array and display the even numbers
            var evenNumbers = numbers.Where(n => n % 2 == 0);
            Console.WriteLine("Even numbers:");
            foreach (var number in evenNumbers)
            {
                Console.WriteLine(number);
            }

            // Use LINQ to query the array and display the square of the numbers
            var squaredNumbers = numbers.Select(n => n * n);
            Console.WriteLine("\nSquared numbers:");
            foreach (var number in squaredNumbers)
            {
                Console.WriteLine(number);
            }

            // Use LINQ to query the array and display the sum of the numbers
            var sum = numbers.Sum();
            Console.WriteLine("\nSum of numbers: " + sum);

            Console.ReadLine();
        }
    }
}

Alternatively

using System;
using System.Linq;

namespace LinqExample
{
    class Program
    {
        static void Main(string[] args)
        {
            // Create an array of integers
            int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

            // Use LINQ to query the array and display the even numbers
            var evenNumbers = from n in numbers
                              where n % 2 == 0
                              select n;
            Console.WriteLine("Even numbers:");
            foreach (var number in evenNumbers)
            {
                Console.WriteLine(number);
            }

            // Use LINQ to query the array and display the square of the numbers
            var squaredNumbers = from n in numbers
                                 select n * n;
            Console.WriteLine("\nSquared numbers:");
            foreach (var number in squaredNumbers)
            {
                Console.WriteLine(number);
            }

            // Use LINQ to query the array and display the sum of the numbers
            var sum = numbers.Sum();
            Console.WriteLine("\nSum of numbers: " + sum);

            Console.ReadLine();
        }
    }
}