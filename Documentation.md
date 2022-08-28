# Commands

## File Reader: Read

Returns a stringified array of a specified directory's files or folders. File type filtering supported!

### Parameters

|Box Name       |Type    |required?|Description          |
|---------------|--------|---------|---------------------|
| Save Stringified Array Variable | _string_ | ✔ | Variable name to save the returned stringified array to.|
| Read Type | _Dropdown_ | ✔ | Choose whether you want to read Files, or Folders! |
| Extension Type (optional) | _string_ | ❌ | Optional filter to apply to **Read Type: Files** only. Choose what file type to be returned! |
| Path to Read | _string_ | ✔ | Directory to search in. This is an absolute path, so you can check any directory you want! |

### Response

|Value|Type|Description|
|-|-|-|
|`variablenamehere`|_string_|A stringified array containing either files or folders with optional filters applied.<br><br>⚠ WARNING! After retrieval, please use `Parse Array/Object` in order to get a workable array.|

### Example Usage 📝
#### Input:
![An example of Folder Reader: Read usage](https://i.imgur.com/WCYCf5D.png)

#### Output:
![Folder Reader: Read output](https://i.imgur.com/W8QjfbA.png)
