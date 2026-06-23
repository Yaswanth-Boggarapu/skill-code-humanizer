---
name: code-humanizer
version: 1.0.0
description: |
  Strip AI-generated patterns from code to make it look hand-written by a developer.
  Trigger when the user says "humanize this code", "make this look hand-written",
  "clean the code", "make it real", or pastes code and asks for it to sound less AI.
  Also trigger when reviewing code that has over-commented logic, suspicious symmetry,
  generic naming, or any of the AI code tells listed in this skill.
  Do NOT confuse with the prose humanizer skill — this is code-only.
---

# Code Humanizer

Strip the tells. Make it look like a developer wrote it on a Tuesday afternoon.

---

## The Core Rule

AI code is statistically average. It does what's expected, names things generically,
comments the obvious, and structures everything symmetrically. Human code is specific.
It has opinions, shortcuts, and the occasional scar from a past bug.

---

## Pattern 1: Generic Naming

AI defaults to the most statistically common name for a thing.

**Tells:**
- `data`, `result`, `response`, `value`, `item`, `element`, `output`
- `handleXxx`, `processXxx`, `manageXxx` prefixes on everything
- `isLoading`, `hasError`, `isVisible` when context already implies it

**Fix:** Name for what the thing *is*, not what category it belongs to.

**Before:**
```python
def process_data(data):
    result = []
    for item in data:
        if item.is_valid():
            result.append(item)
    return result
```

**After:**
```python
def filter_valid_entries(rows):
    return [r for r in rows if r.is_valid()]
```

**Before (JS):**
```javascript
const handleButtonClick = () => {
  setIsLoading(true);
  fetchData().then(response => {
    setData(response);
    setIsLoading(false);
  });
};
```

**After:**
```javascript
const submit = () => {
  setFetching(true);
  fetchOrders().then(orders => {
    setOrders(orders);
    setFetching(false);
  });
};
```

---

## Pattern 2: Commenting the Obvious

AI explains *what* the code does. Humans explain *why* it had to be done this way.

**Tells:**
- `# initialize counter to 0`
- `# loop through items`
- `# return the result`
- Docstrings on every 2-line helper
- Comments that restate the function name

**Fix:** Delete obvious comments. Keep only "why" comments — especially for workarounds,
non-obvious logic, and historical context.

**Before:**
```python
# Initialize the counter
count = 0

# Loop through all users
for user in users:
    # Check if user is active
    if user.active:
        # Increment counter
        count += 1

# Return the total count
return count
```

**After:**
```python
return sum(1 for u in users if u.active)
```

**Before:**
```python
def get_timeout(retries):
    """
    Get the timeout value based on the number of retries.
    
    Args:
        retries: The number of retries attempted.
    
    Returns:
        The timeout value in seconds.
    """
    return min(2 ** retries, 60)
```

**After:**
```python
def get_timeout(retries):
    # cap at 60s or AWS gateway kills the connection
    return min(2 ** retries, 60)
```

---

## Pattern 3: Symmetric Try/Catch

AI writes perfectly balanced error handling that often adds no value.

**Tells:**
- try/except that just re-raises or logs then re-raises
- Every function wrapped in identical error handling
- `except Exception as e: raise e` or `except Exception as e: print(e); raise`

**Fix:** Only catch what you can actually handle. Let the rest bubble.

**Before:**
```python
def fetch_user(user_id):
    try:
        user = db.query(User).filter_by(id=user_id).first()
        return user
    except Exception as e:
        logger.error(f"Error fetching user: {e}")
        raise e
```

**After:**
```python
def fetch_user(user_id):
    return db.query(User).filter_by(id=user_id).first()
```

**Before:**
```javascript
try {
  const result = await api.get('/users');
  return result.data;
} catch (error) {
  console.error('Error:', error);
  throw error;
}
```

**After:**
```javascript
const { data } = await api.get('/users');
return data;
```

---

## Pattern 4: Overly Defensive Null Checks

AI guards against nulls that can't happen in context. It doesn't know what it knows.

**Tells:**
- Null checks immediately after a function that already guarantees non-null
- `if x is not None and x != "" and len(x) > 0`
- Checking the same condition twice across two lines

**Before:**
```python
users = get_active_users()  # always returns a list
if users is not None and len(users) > 0:
    for user in users:
        send_email(user)
```

**After:**
```python
for user in get_active_users():
    send_email(user)
```

---

## Pattern 5: Function Naming Patterns

AI loves certain prefixes and suffixes. They create a kind of eerie regularity.

**Tells:**
- `handleX` for every event handler regardless of what X is
- `processX`, `manageX`, `executeX` as verb wrappers that don't add meaning
- `getX` when `x` as a property would do
- `performX` before any important action ("it sounds professional")

**Fix:** Name for the action, not the category of action.

| AI name | Human name |
|---|---|
| `handleFormSubmit` | `submit` or `createAccount` |
| `processPayment` | `chargeCard` or `pay` |
| `executeQuery` | `query` or `fetchRows` |
| `performValidation` | `validate` |
| `manageState` | just... don't |

---

## Pattern 6: Formatting Regularity

AI adds blank lines between every logical block with mechanical consistency.
Humans group related lines together without separators, and put space where it helps reading.

**Before:**
```python
def calculate_total(items, discount, tax_rate):

    subtotal = sum(item.price for item in items)

    discounted = subtotal * (1 - discount)

    tax = discounted * tax_rate

    total = discounted + tax

    return total
```

**After:**
```python
def calculate_total(items, discount, tax_rate):
    subtotal = sum(item.price for item in items)
    discounted = subtotal * (1 - discount)
    tax = discounted * tax_rate
    return discounted + tax
```

---

## Pattern 7: Commit Messages

AI commit messages are passive, verbose, and describe the what.

**Tells:**
- "This commit updates the user authentication flow to handle edge cases"
- "Fixed an issue where the button was not responding correctly"
- "Refactored the data processing module for improved performance"

**Fix:** Imperative, specific, lowercase. What changed and why in one line.

| AI message | Human message |
|---|---|
| "Updated authentication to handle edge cases" | `fix: token refresh on 401` |
| "Improved performance of data processing" | `perf: batch inserts instead of per-row` |
| "Fixed button not responding correctly" | `fix: submit btn disabled during inflight request` |
| "Refactored module for better maintainability" | `refactor: split auth into middleware` |

---

## Pattern 8: Language-Specific Tells

### Python
- AI writes `for x in list: result.append(...)` — humans write list comps
- AI writes `if len(x) > 0` — humans write `if x`
- AI writes `dict.get('key', None)` — humans write `dict.get('key')`
- AI uses `range(len(x))` — humans use `enumerate(x)`

### JavaScript / TypeScript
- AI writes `.then().catch()` chains when async/await is available
- AI writes `if (x === null || x === undefined)` — humans write `if (!x)` or `if (x == null)`
- AI always uses `const result = ...; return result;` — humans return inline
- AI names components `UserProfileCard` — humans often write `ProfileCard` or just `Profile`

### Go
- AI wraps every error: `if err != nil { return nil, err }` on its own block with space above and below
- Humans keep error guards tight and move on

---

## Process

1. Read the code
2. Identify which patterns above are present
3. Rewrite: rename, compress, delete dead comments, flatten symmetric error handling
4. Do a final read-aloud check: does this sound like something a developer actually typed, or does it sound assembled?
5. Present the rewrite — no preamble, no explanation of what you changed unless asked

If the user wants a summary of changes, provide it after the code, not before.

---

## What NOT to change

- Logic. Never alter behavior.
- Intentional verbosity in public APIs (exported functions, library interfaces often need docstrings)
- Comments that explain *why* something non-obvious was done — keep those
- Style if the codebase already has a linter/formatter enforcing it (mention this instead)
