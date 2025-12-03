using System;
using System.Globalization;

// пробнік для збереження

partial class Program
{
    static void Main()
    {
        // Щоб decimal працював і з крапкою, і з комою
        CultureInfo.CurrentCulture = CultureInfo.InvariantCulture;

        string client, product, address;
        decimal price;

        for (int i = 1; i <= 3; i++)
        {
            Console.WriteLine($"\nВведіть дані для Order No {i}");

            Console.Write("Client: ");
            client = Console.ReadLine();

            Console.Write("Product: ");
            product = Console.ReadLine();

            price = ReadDecimal("Price (EUR): ");

            Console.Write("Address: ");
            address = Console.ReadLine();

            Console.WriteLine();
            Console.WriteLine($"Order No {i}");
            Console.WriteLine($"Client: {client}.");
            Console.WriteLine($"Product: {product}, price {price} EUR.");
            Console.WriteLine($"Address: {address}.");
        }
    }

    static decimal ReadDecimal(string message)
    {
        decimal value;

        while (true)
        {
            Console.Write(message);
            string input = Console.ReadLine().Replace(',', '.');

            if (decimal.TryParse(input, NumberStyles.Number, CultureInfo.InvariantCulture, out value))
                return value;

            Console.WriteLine("❗ Невірний формат. Приклад: 305.99 або 305,99");
        }
    }
}
