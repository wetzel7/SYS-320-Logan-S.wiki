## Part 1 If/Else Switches

#### Powershell if/else switches
```
if(boolean_expression) {
    # Executes if Boolean_expression is true
}
elseif (boolean_expression2) {
    # Executes if boolean_espression is false, 
    # and if boolean_expression2 is true
}
else {
    # executres if all are false
}
```
-eq -> checks if equal (equal)

-ne -> checks if not equal (notequal)

-get -> greater than

-lt -> less than

-ge -> greater than or equal to

-le -> less than or equal to

#### Checking empty/null

<img width="660" height="262" alt="{7EB9FA69-5CC0-457F-99ED-D4280B7963F0}" src="https://github.com/user-attachments/assets/a6983347-f521-4b48-8d2b-a3559262e55f" />

#### String Comparisons with -like

<img width="774" height="235" alt="{264B2470-B784-4B40-83AB-913F452FCE80}" src="https://github.com/user-attachments/assets/7dab2b0d-cae1-4981-b720-8dd8bd344030" />

#### Wildcard Characters

```
* - match zero or more characters
a* matches aA, aG, and Apple
a* does not match banana

? - match one character in that position
?n matches an, in, and on
does not match ran

`* - match any character as a literal (not a wildcard)
12`*4 matches 12*4
13`*4 does not match 1234

[] - match a range
[a-l] matches book, cook, and look | does not match took

[] - matches specific characters
[bc]ook matches book and cook | does not match hook
```

#### Regex and -match

-match checks if string contains regex:

'book' -match 'oo' -> returns true

-contains checks if a value is in a collection

### Arrays

#### Initialization and count

@ sign is used to define arrays and collections

Count gives number of elements

#### Array access 

<img width="790" height="198" alt="{2AB2CFD6-EC09-48C9-9461-3A4537BBFC42}" src="https://github.com/user-attachments/assets/7fdaa965-814e-448b-a798-801784a241a8" />

<img width="730" height="306" alt="{F18FC279-A5E0-4D40-BC83-F8BE2EA8BD96}" src="https://github.com/user-attachments/assets/c8283906-e0cc-4246-86ca-7e35e47ee0ea" />
