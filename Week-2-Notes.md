### Powershell Cmdlets

* Powershell Cmdlets are native powershell commands, not stand alone executables. They perform an action and typically return a microsoft .NET object
* Powershell uses a verb-noun pair to name cmdlets
* The verb Identifies the action that the cmdlet performs, and the noun identifies the resource on which the cmdlet performs its action

> Get-Help
>
> Get-Process
>
> Get-Service

### Powershell Cmdlet Properties

* Properties are members of the class that contain data, different types of objects have different properties
* To get the properties of an object, use the get-member cmdlet
* The object process returned form get-process cmdlet has a property called processName which is a string type property

### Extended properties

* ScriptProperty: a property defined by script language whose value is the output of a script
* AliasProperty: Defines a new name for an existing property
* NoteProperty: Defines a property that has a static value

### Cmdlet properties

* Do not expect the default view of a cmdlet to include every property
* Get process displays only 7 properties (and extended properties)
* To see the properties you want, you can use select

<img width="738" height="257" alt="{61D627B6-8FC6-446F-83D9-2606A09D7930}" src="https://github.com/user-attachments/assets/bc334701-89ba-4135-83e4-f8b49d2a4843" />

* To list all properties, you can use "select *"

### cmdlet methods

* A method is a set of instructions that specify an action you can perform on the object returned by the cmdlet
* Kill method for a process object returned by get-process cmdlet, terminates a process

> $notepad = Get-Process notepad
>
> $notepad.Kill()

### Powershell methods

* A method belongs an object, not necessarily returned by a cmdlet. Consider the string object:
```
Input:
"This is a CSI-230 course".Replace("CSI-230", "SYS-320")
Output:
This is a SYS-320 course
```
The method above is replace for the string object "this is a csi-230 course" is executed above

Cmdlets return a list of objects. this list has it's own methods and properties such as count
```
Input:
$processes = Get-Process
$processes.Count
Output:
number of processes (90 maybe)
```
### Powershell Where-Object

* Powershell includes the $PSItem variable and its alias, $_, as automatic variables in script blocks that process the current object such as in the pipeline
* The $_ automatic variable represents each object that's passed to the Where-Object cmdlet. The first command uses the script block format, the second command uses the comparison statement format
```
Get-Process | Where-Object { $_.Name -ilike "notepad"}
```

or

``` 
Get-Process | Where-Object { ($_.Name -ilike "note*")
                             ($_.Name -ilike "word*") }
```
Saving variable first/preventing output to be merged with other outputs
```
$preliminary = Get-Process | Where-Object { (#_.Name -ilike"note*") -or `
                             ($_.Name -ilike "word*") }
$Processed = $preliminary | Select ProcessName, CPU

$Processed | Out-String
```

preferring an output below:

<img width="802" height="327" alt="{6CD9FAB9-5FD7-431A-A4CB-5D15E47D4E43}" src="https://github.com/user-attachments/assets/7bb36759-424a-41e9-bd23-3c8d15967008" />

