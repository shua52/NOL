#ai #cybersecurity #scripting 

**You**

why does PS concatenation work the way it does

---

**Gemini**

In PowerShell, concatenation behavior is governed by **left-hand operand type precedence** (implicit type coercion).

When evaluating binary operators like `+`, PowerShell inspects the data type of the **left-hand side (LHS)** operand first and attempts to coerce the **right-hand side (RHS)** operand into that same type.

### 1\. Left-Hand Operand Precedence

PowerShell determines whether `+` performs mathematical addition, string concatenation, or array merging based entirely on the left operand:

- **String on the left:** If the LHS is a string, PowerShell coerces the RHS into a string (by calling its `.ToString()` method) and performs string concatenation:
	```
	"5" + 2      # Yields "52" (String)
	"Total: " + 10  # Yields "Total: 10" (String)
	```
- **Number on the left:** If the LHS is numeric, PowerShell attempts to coerce the RHS into a number and performs arithmetic addition:
	```
	5 + "2"      # Yields 7 (Int32)
	5 + "abc"    # Throws a FormatException because "abc" cannot convert to an integer
	```
- **Array on the left:** If the LHS is an array, PowerShell treats `+` as collection concatenation, returning a newly allocated array containing the combined items:
	```
	@(1, 2) + 3  # Yields @(1, 2, 3)
	```

### 2\. Double-Quote String Expansion (Interpolation)

PowerShell also concatenates values within double-quoted strings via variable expansion:

- **Simple variables:** `"$var"` expands directly into the value's string representation.
- **Expressions and properties:** Accessing a property requires the subexpression operator `$()`, e.g., `"Value: $($object.Property)"`. Writing `"$object.Property"` only evaluates `$object` into text and appends the literal characters `.Property`.
- **Arrays in strings:** When an array is interpolated inside a double-quoted string (`"$myArray"`), PowerShell joins the elements using the default space separator defined by the `$OFS` (Output Field Separator) preference variable.

### 3\. Dedicated String Formatting Operators

Because `+` relies on type coercion rules that can produce unintended arithmetic, idiomatic PowerShell often relies on alternate concatenation tools:

- **`-join` operator:** Explicitly merges elements into a single string without arithmetic ambiguity:
	```
	'Server', '01' -join ''      # "Server01"
	1, 2, 3 -join '-'            # "1-2-3"
	```
- **`-f` format operator:** Uses composite.NET formatting strings:
	```
	'{0}_{1}.log' -f $env:COMPUTERNAME, (Get-Date -Format 'yyyyMMdd')
	```