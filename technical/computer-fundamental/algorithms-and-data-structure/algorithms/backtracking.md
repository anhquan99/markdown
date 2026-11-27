# Idea
- Backtrack is an algorithm to get all the solutions in a problem. Each of them is built from a possible child solution.
- It incrementally builds candidates to the solution, and abandons a candidate ("backtracks") as soon as determines that the candidate cannot possibly be completed to a valid solution.
# Example:
- Problem: generate binary number with k length
```csharp
void backtrack(int position, int k, List<int> result)
{
	if(position == k)
	{
		// do something with result
		return;
	}
	for(int i = 0; i <= 1; i++)
	{
		result.Add(i);
		backtrack(position + 1, k, result);
		result.RemoveAt(result.Count - 1);
	}
}
```
# Branch bound
- Using backtracking, but you must select the best solution.