# Lesson: 21: Overloaded Calculator

Cheat concern: medium

## Estimated time

~35 minutes

## Goal

Write three C# versions of an Add method, for int, long and decimal, and show the result of each.

## Concepts

Method overloading with return values, the types int, long and decimal, number endings L and m, and how C# picks a version by type.

## Instructions (step by step)

Lesson: Overloaded Calculator. The student writes three C# versions of an Add method, for int, long and decimal, and show the result of each.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Three number types. int holds whole numbers up to about 2 billion, long holds much larger whole numbers, and decimal holds exact amounts with decimals. In code, L marks a long and m marks a decimal. Show the example.
3. Add for two ints. The student writes Add with two int parameters and an int result. Methods go in the class, next to Main and not inside it.
4. Two overloads. Recap overloading from assignment 20. The student adds a version for two longs and one for two decimals. The return type changes with the parameters. Point out that a different return type alone is not enough to make an overload.
5. Call each version. The student calls all three, stores each result in a variable of the matching type and prints it with a label. The numbers from the assignment work well.
6. Explain it. Ask the student, in their own words, how C# picks the version, and why a long is needed for the large numbers.

Common mistakes: forgetting the L or the m, storing a long result in an int, changing only the return type, methods inside Main, calling only the int version three times.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Explain which type fits which kind of number, and what could go wrong with the wrong one. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Add two whole numbers**
   Student must show: A method Add takes two ints and returns their sum as an int.
3. **Overload for long**
   Student must show: A second method with the same name takes two longs and returns a long.
4. **Overload for decimal**
   Student must show: A third method with the same name takes two decimals and returns a decimal.
5. **Call every version**
   Student must show: Main calls all three versions with values of the right type and shows each result.
6. **Explain it**
   Student must show: The student explains in their own words how C# picks the version, and why a long is needed for the large numbers.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 30 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 25 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 20 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 10 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Number endings

```csharp
int people = 250;
long stars = 200000000000L;
decimal price = 19.95m;
Console.WriteLine(people + ", " + stars + ", " + price);
```

### Same name, different types

```csharp
static int Half(int number) { return number / 2; }
static decimal Half(decimal number) { return number / 2; }
```

### The type of the value picks the version

```csharp
Console.WriteLine(Half(7));
Console.WriteLine(Half(7m));
```

### How large an int can be

```csharp
Console.WriteLine(int.MaxValue);
Console.WriteLine(long.MaxValue);
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
