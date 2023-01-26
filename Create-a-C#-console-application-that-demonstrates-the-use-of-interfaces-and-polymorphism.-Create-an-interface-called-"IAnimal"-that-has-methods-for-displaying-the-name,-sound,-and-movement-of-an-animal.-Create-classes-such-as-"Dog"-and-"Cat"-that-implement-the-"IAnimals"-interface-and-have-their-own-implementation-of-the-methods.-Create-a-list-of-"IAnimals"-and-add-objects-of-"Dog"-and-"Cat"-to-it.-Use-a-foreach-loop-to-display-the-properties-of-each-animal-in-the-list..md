using System;
using System.Collections.Generic;

namespace InterfacePolymorphism
{
    interface IAnimals
    {
        string DisplayName();
        string DisplaySound();
        string DisplayMovement();
    }

    class Dog : IAnimals
    {
        public string DisplayName()
        {
            return "Dog";
        }

        public string DisplaySound()
        {
            return "Woof";
        }

        public string DisplayMovement()
        {
            return "Runs";
        }
    }

    class Cat : IAnimals
    {
        public string DisplayName()
        {
            return "Cat";
        }

        public string DisplaySound()
        {
            return "Meow";
        }

        public string DisplayMovement()
        {
            return "Walks";
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            List<IAnimals> animalList = new List<IAnimals>();
            animalList.Add(new Dog());
            animalList.Add(new Cat());

            foreach (IAnimals animal in animalList)
            {
                Console.WriteLine("Name: " + animal.DisplayName());
                Console.WriteLine("Sound: " + animal.DisplaySound());
                Console.WriteLine("Movement: " + animal.DisplayMovement());
                Console.WriteLine();
            }

            Console.ReadLine();
        }
    }
}




