# Feladat 0
```csharp
List<string> notes = new List<string>();

while (true) { // BRobi kedvence
	string inputNote = Console.ReadLine();
	if (inputNote == "") { break; }
	notes.Add(inputNote);
}

foreach (var note in notes) {
	Console.WriteLine(note);
}
```
# Feladat 1
```csharp
string[] mathExprIn = Console.ReadLine().Split();
int[] members = {
	Convert.ToInt32(mathExprIn[0]),
	Convert.ToInt32(mathExprIn[2]),
};
float result = 0;

switch (mathExprIn[1]) {
	case "+":
		result = members[0] + members[1];
		break;
	case "-":
		result = members[0] - members[1];
		break;
	case "*":
		result = members[0];
		for (int i = 0; i < members[1] - 1; i++) {
			result += members[0];
		}
		break;
}

Console.WriteLine($"Megoldás: {result}");
```
