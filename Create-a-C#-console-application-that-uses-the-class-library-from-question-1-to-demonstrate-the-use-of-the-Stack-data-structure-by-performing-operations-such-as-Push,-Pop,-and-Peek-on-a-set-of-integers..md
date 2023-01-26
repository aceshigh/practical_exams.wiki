using System;
using ClassLibrary1;

namespace ConsoleApp1
{
    class Program
    {
        static void Main(string[] args)
        {
            var stack = new Stack<int>();

            // Push integers onto the stack
            stack.Push(1);
            stack.Push(2);
            stack.Push(3);
            stack.Push(4);

            // Peek at the top of the stack
            Console.WriteLine("Top of stack: " + stack.Peek());

            // Pop integers from the stack
            Console.WriteLine("Popped: " + stack.Pop());
            Console.WriteLine("Popped: " + stack.Pop());
            Console.WriteLine("Popped: " + stack.Pop());

            // Peek at the top of the stack again
            Console.WriteLine("Top of stack: " + stack.Peek());

            Console.ReadLine();
        }
    }
}