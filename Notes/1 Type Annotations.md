This is a completely theoretical section :-

Lets begin with dictionaries:

**Normal Dictionaries**

```
movie = {
"name": "Avengers",
"year": 2021
}
```
- Allows for efficient data retrieval based on unique keys
- Flexible and easy to implement
- Leads to challenges in ensuring that the data is a particular structure especially for larger projects
- Doesn't check if the data is the correct type or structure
This could be the source of logical errors in the project. Specially, in a large project it is headche to identity.
**Solution?**

**Typed Dictionaries**

```
from typing import TypedDict

class Movie(TypedDict):
	name : str
	year : str

movie = Movie(name = "Avengers", year="2012")
```
- *Type Safety* - we defined explicitly what the data structures are, reducing runtime errors
- *Enhance Readability* - Makes debugging easier and makes code more understandable

**Union**
```
from typing import Union
def square(x: Union[int, float]) -> float:
	return x*x
	
x = 5 # correct
x = 1.234 # correct
x = "I am a string" # incorrect
```
- Union lets you say that a value can be more than one type
- Flexible and easy to code
- Type safety as it can provide hints to help catch incorrect usage
**Optional**
```
from typing import Optional

def nice_message(name: Optional[str]) -> None:
	if name is None:
		print("Hey random person!")
	else:
		print(f"Hi there, {name}!")
```
- In this case "name" can be either String or None !
- It cannot be anything else
**Any**
```
from typing import Any

def print_value(x: Any):
	print(x)
```
**Lambda Function**

```
square = lambda x: x*x
square(10)
```
```
nums = [1,2,3,4]
squares = list(map(lambda x: x*x, nums))
```
- just a shortcut to writing small functions !