# Python Basics

Anything after a `#` is a comment. Python ignores it.

## Variables (a labeled box)
```python
# text needs quotes
name = "Samantha"

# numbers don't
tickets = 5

# add 1 and put it back in the box
tickets = tickets + 1

print("Tickets closed:", tickets)
```

## Making a decision
```python
if tickets >= 10:
    print("Busy Day")
else:
    print("Slow Day")
```
- `=` puts something in the box
- `==` asks "are these the same?"
- `>=` means greater than or equal to
- Don't forget the colon `:` and the indent

## Lists and loops
```python
# [ ] makes a list
users = ["admin", "jsmith", "tchen"]

# runs once for each name
for user in users:
    print("Checking", user)
```

## Count failed logins in a log
```python
failed = 0

with open("auth.log") as file:
    for line in file:
        if "Failed password" in line:
            failed = failed + 1

print(failed)
```

## When I'm stuck
- Ask: how many times does this line run?
- `NameError` usually means I forgot quotes, misspelled a name, or didn't run an earlier cell
- Read the last line of the error first
