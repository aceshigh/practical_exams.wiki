using System;
using System.Collections.Generic;

class Program
{
    static void Main(string[] args)
    {
        var stack = new Stack<int>();

        while (true)
        {
            Console.WriteLine("1. Push");
            Console.WriteLine("2. Pop");
            Console.WriteLine("3. Peek");
            Console.WriteLine("4. Exit");
            Console.Write("Enter your choice: ");

            int choice = int.Parse(Console.ReadLine());

            switch (choice)
            {
                case 1:
                    Console.Write("Enter a number to push: ");
                    int item = int.Parse(Console.ReadLine());
                    stack.Push(item);
                    break;
                case 2:
                    int poppedItem = stack.Pop();
                    Console.WriteLine("Popped item: " + poppedItem);
                    break;
                case 3:
                    int peekedItem = stack.Peek();
                    Console.WriteLine("Peeked item: " + peekedItem);
                    break;
                case 4:
                    Environment.Exit(0);
                    break;
                default:
                    Console.WriteLine("Invalid choice.");
                    break;
            }
        }
    }
}

class Stack<T>
{
    private readonly List<T> _stack = new List<T>();

    public void Push(T item)
    {
        _stack.Add(item);
    }

    public T Pop()
    {
        if (_stack.Count == 0)
        {
            throw new InvalidOperationException("The stack is empty.");
        }
        var lastIndex = _stack.Count - 1;
        var lastItem = _stack[lastIndex];
        _stack.RemoveAt(lastIndex);
        return lastItem;
    }

    public T Peek()
    {
        if (_stack.Count == 0)
        {
            throw new InvalidOperationException("The stack is empty.");
        }
        return _stack[_stack.Count - 1];
    }
}