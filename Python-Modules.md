# Module in Same Folder
In case when you want to use .py script which is in same folder like executed .py script, you can simply import it.

```Python
import factorial 

result = factorial.factorialOf(5)
print(result)
```

# Module in Different Folder
In case when you want to use .py script which is different folder you can specify that folder at start of the script like: #${pathToScriptFolder}. Scriper will parse these lines and use extracted paths to find .py scripts.

```Python
#${C:\Users\johndoe\Desktop\Scripts\FactorialScriptFolder}

import factorial

result = factorial.factorialOf(5)
print(result)
```