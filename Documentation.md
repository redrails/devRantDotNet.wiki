devRantDotNet is a C# wrapper library providing easy access to the devRant API. Please visit [devRant](https://www.devrant.io/) for more information about what it is. 

# Usage of the library
-----
### Available methods

`using dr = new devRant(){}`

| Method | Parameters | TYPE | EXAMPLE | CALL |
|--------|------------|------|---|---|
|GetRantsAsync() |SortType = SortType.algo (algo, top, recent) - Optional <br> limit=30 - Optional <br> skip=10 - Optional|List<Rant>| `dr.GetRantAsync(SortType.recent, 20, 15)`  | [/api/devrant/rants?sort=recent&limit=20&skip=15&app=3](https://www.devrant.io/api/devrant/rants?sort=recent&limit=20&skip=15&app=3) |
|GetRantAsync()|id - Required|Rant| `dr.GetRantAsync(455045)`  | [/api/devrant/rants/455045?app=3](https://www.devrant.io/api/devrant/rants/455045?app=3) |
|GetUserIdAsync()|username - Required|int| `dr.GetUserIdAsync("px06")`  | [/api/get-user-id?username=px06&app=3](https://www.devrant.io/api/get-user-id?username=px06&app=3) |
|GetProfileAsync()|id - Required|User| `dr.GetProfileAsync(428514)`  | [/api/users/428514?app=3](https://www.devrant.io/api/users/428514?app=3) |
|SearchAsync()|term - Required|List<Rant>|  `dr.SearchAsync("hello world")` | [/api/devrant/search?term=hello world&app=3](https://www.devrant.io/api/devrant/search?term=hello%20world&app=3) |
|GetRandomRantAsync()||Rant|`dr.GetRandomRantAsync()` | [/api/devrant/rants/surprise?app=3](https://www.devrant.io/api/devrant/rants/surprise?app=3) |

### Examples



### API Calls

| Method | CALL |
|--------|---|
|GetRantsAsync() | [/api/devrant/rants?sort=recent&limit=20&skip=15&app=3](https://www.devrant.io/api/devrant/rants?sort=recent&limit=20&skip=15&app=3) |
|GetRantAsync() | [/api/devrant/rants/455045?app=3](https://www.devrant.io/api/devrant/rants/455045?app=3) |
|GetUserIdAsync() | [/api/get-user-id?username=px06&app=3](https://www.devrant.io/api/get-user-id?username=px06&app=3) |
|GetProfileAsync() | [/api/users/428514?app=3](https://www.devrant.io/api/users/428514?app=3) |
|SearchAsync() | [/api/devrant/search?term=hello world&app=3](https://www.devrant.io/api/devrant/search?term=hello%20world&app=3) |
|GetRandomRantAsync() | [/api/devrant/rants/surprise?app=3](https://www.devrant.io/api/devrant/rants/surprise?app=3) |