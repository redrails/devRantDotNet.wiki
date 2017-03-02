devRantDotNet is a C# wrapper library providing easy access to the devRant API. Please visit [devRant](https://www.devrant.io/) for more information about what it is. 

# Usage of the library
-----
### Available methods

| Method | Parameters | TYPE |   |
|--------|------------|------|---|
|GetRantsAsync() |SortType = SortType.algo (algo, top, recent) - Optional <br> limit=30 - Optional <br> skip=10 - Optional|List<Rant>|   |
|GetRantAsync()|id - Required|Rant|   |
|GetUserIdAsync()|username - Required|int|   |
|GetProfileAsync()|id - Required|User|   |
|SearchAsync()|term - Required|List<Rant>|   |
|GetRandomRantAsync()||Rant| |
