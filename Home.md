Welcome to the practical_exams wiki!
question 2
using System;

class Program
{
    static void Main(string[] args)
    {
        Rectangle rect = new Rectangle(5, 10);
        Console.WriteLine("Rectangle area: " + rect.GetArea());
        Console.WriteLine("Rectangle perimeter: " + rect.GetPerimeter());

        Circle circle = new Circle(5);
        Console.WriteLine("Circle area: " + circle.GetArea());
        Console.WriteLine("Circle perimeter: " + circle.GetPerimeter());
    }
}

abstract class Shape
{
    public abstract double GetArea();
    public abstract double GetPerimeter();
}

class Rectangle : Shape
{
    private double _length;
    private double _width;

    public Rectangle(double length, double width)
    {
        _length = length;
        _width = width;
    }

    public override double GetArea()
    {
        return _length * _width;
    }

    public override double GetPerimeter()
    {
        return 2 * (_length + _width);
    }
}

class Circle : Shape
{
    private double _radius;

    public Circle(double radius)
    {
        _radius = radius;
    }

    public override double GetArea()
    {
        return Math.PI * Math.Pow(_radius, 2);
    }

    public override double GetPerimeter()
    {
        return 2 * Math.PI * _radius;
    }
}