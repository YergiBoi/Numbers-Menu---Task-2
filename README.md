# Final Solution for Task 2



using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        List<int> numbers = new List<int>();
        int selection;

        do
        {
            Console.WriteLine("\nMain Menu");
            Console.WriteLine("1 - Print Numbers");
            Console.WriteLine("2 - Find Numbers");
            Console.WriteLine("3 - Add a number");
            Console.WriteLine("4 - Display mean of the numbers");
            Console.WriteLine("5 - Display the smallest number");
            Console.WriteLine("6 - Display the largest number");
            Console.WriteLine("7 - Clear the whole List");
            Console.WriteLine("8 - Quit");

            Console.Write("Enter your choice: ");
            selection = Convert.ToInt32(Console.ReadLine());

            if (selection == 1)
            {
                if (numbers.Count == 0)
                {
                    Console.WriteLine("No stored numbers.");
                }
                else
                {
                    Console.Write("Numbers: ");
                    for (int i = 0; i < numbers.Count; i++)
                    {
                        Console.Write(numbers[i] + " ");
                    }
                    Console.WriteLine();
                }
            }
            else if (selection == 2)
            {
                if (numbers.Count == 0)
                {
                    Console.WriteLine("No stored numbers.");
                }
                else
                {
                    Console.WriteLine("Stored numbers:");
                    foreach (var n in numbers)
                    {
                        Console.WriteLine(n);
                    }
                }
            }
            else if (selection == 3)
            {
                Console.Write("Enter a number to add: ");
                if (int.TryParse(Console.ReadLine(), out int num))
                {
                    numbers.Add(num);
                    Console.WriteLine(num + " added.");
                }
                else
                {
                    Console.WriteLine("Invalid number.");
                }
            }
            else if (selection == 4)
            {
                if (numbers.Count == 0)
                {
                    Console.WriteLine("No stored numbers.");
                }
                else
                {
                    int total = 0;
                    for (int i = 0; i < numbers.Count; i++)
                    {
                        total += numbers[i];
                    }

                    double mean = (double)total / numbers.Count;
                    Console.WriteLine("Mean: " + mean);
                }
            }
            else if (selection == 5)
            {
                if (numbers.Count == 0)
                {
                    Console.WriteLine("No stored numbers.");
                }
                else
                {
                    int smallest = numbers[0];
                    for (int i = 1; i < numbers.Count; i++)
                    {
                        if (numbers[i] < smallest)
                        {
                            smallest = numbers[i];
                        }
                    }

                    Console.WriteLine("Smallest number: " + smallest);
                }
            }
            else if (selection == 6)
            {
                if (numbers.Count == 0)
                {
                    Console.WriteLine("No stored numbers.");
                }
                else
                {
                    int largest = numbers[0];
                    for (int i = 1; i < numbers.Count; i++)
                    {
                        if (numbers[i] > largest)
                        {
                            largest = numbers[i];
                        }
                    }

                    Console.WriteLine("Largest number: " + largest);
                }
            }
            else if (selection == 7)
            {
                numbers.Clear();
                Console.WriteLine("List cleared.");
            }
            else if (selection == 8)
            {
                Console.WriteLine("Goodbye.");
            }
            else
            {
                Console.WriteLine("Invalid choice.");
            }

        } while (selection != 8);
    }
}
