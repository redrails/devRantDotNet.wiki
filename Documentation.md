devRantDotNet is a C# wrapper library providing easy access to the devRant API. Please visit [devRant](https://www.devrant.io/) for more information about what it is. 

# Usage of the library
-----
### Available methods

`using dr = new devRant(){}`

| Method | Parameters | TYPE | EXAMPLE |
|--------|------------|------|---|
|GetRantsAsync() |SortType = SortType.algo (algo, top, recent) - Optional <br> limit=30 - Optional <br> skip=10 - Optional|List<Rant>| `dr.GetRantAsync(SortType.recent, 20, 15)`  |
|GetRantAsync()|id - Required|Rant| `dr.GetRantAsync(455045)`  |
|GetUserIdAsync()|username - Required|int| `dr.GetUserIdAsync("px06")`  |
|GetProfileAsync()|id - Required|User| `dr.GetProfileAsync(428514)`  |
|SearchAsync()|term - Required|List<Rant>|  `dr.SearchAsync("hello world")` |
|GetRandomRantAsync()||Rant|`dr.GetRandomRantAsync()` |

### Properties

#### Rant

| Property| Description|
|---------|------------|
| id | long - The Id of the rant |
| text | string - The content of the rant |
| num_upvotes | int - The number of up votes on the rant  |
| num_downvotes | int - The number of down votes on the rant |
| score | int - Total score of the rant |
| created_time | long - Time rant was created (milliseconds) |
| attachedImageUrl | string - The url of the attached image to the rant if there is any |
| num_comments | string - Number of comments on the rant |
| tags | string list - The tags on the rant |
| vote_state | int - The current user's vote state (`0` = no vote, `1` = ++, `-1` = --). Always `0` if the parameters `user_id`, `token_id` and `token_key` are missing (aka. not logged user) | edited | bool - Has the rant been edited? |
| user_id | long - The id of the user who submitted the rant |
| user_username | string - The username of the user who submitted the rant |
| user_score | long - The score of the user who submitted the rant |
| user_avatar_url | string - The URL of the avatar of the user who submitted the rant |
| rant_comments | Comment list - The list of comments on the rant |

#### Comment

| Property| Description|
|---------|------------|
| id | long - The Id of the comment|
| rant_id | long - The Id of the rant that the comment belongs to |
| body | string - The content of the comment |
| num_upvotes | int - The number of up votes on the comment |
| num_downvotes | int - The number of down votes on the comment |
| score | int - The total score of the comment |
| created_time | long - Time comment was created (milliseconds) |
vote_state | int - The current user's vote state (`0` = no vote, `1` = ++, `-1` = --). Always `0` if the parameters `user_id`, `token_id` and `token_key` are missing (aka. not logged user) | edited | bool - Has the rant been edited? || user_id | long - The id of the user who submitted the comment |
| user_username | string - The username of the user who submitted the comment |
| user_score | long - The score of the user who submitted the comment |
| user_avatar | string - The URL of the avatar of the user who submitted the comment |

### Examples

You can see the [devRantTests](https://github.com/redrails/devRantDotNet/tree/master/devRantTests) project for some play around sample code, however for convenience the below can be done.

This is a Console Application with [Newtonsoft.Json](https://www.nuget.org/packages/Newtonsoft.Json/) and devRantDotNet installed via nuget. 

```c#
class Program
{
    static void Main(string[] args)
    {
        using (devRant d = new devRant())
        {
            // Getting all recent rants:
            var allRants = d.GetRantsAsync(devRant.SortType.recent).Result;

            // Find a rant by its id:
            var rantById = d.GetRantAsync(455045).Result;

            // Finding a user's id by their name (useful to find a profile):
            var userByName = d.GetUserIdAsync("px06").Result;

            // Getting a profile by Id, you can use the actual id if you know it or just use ther result from before:
            var userProfile = d.GetProfileAsync(userByName);

            // Finding result from a search:
            var searchResults = d.SearchAsync("hello world").Result;

            // You can iterate these results because it's a list:
            Console.WriteLine(searchResults.Count);
            searchResults.ForEach(s => Console.WriteLine(s.text));

            // Finding a random rant with a score of 20 or more:
            var randomRant = d.GetRandomRantAsync().Result;
            if(randomRant.num_upvotes < 20)
            {
                throw new Exception(); // Could just be the API playing up here too
            }
        }
    }
}
```

### API Calls

| Method | CALL |
|--------|---|
|GetRantsAsync() | [/api/devrant/rants?sort=recent&limit=20&skip=15&app=3](https://www.devrant.io/api/devrant/rants?sort=recent&limit=20&skip=15&app=3) |
|GetRantAsync() | [/api/devrant/rants/455045?app=3](https://www.devrant.io/api/devrant/rants/455045?app=3) |
|GetUserIdAsync() | [/api/get-user-id?username=px06&app=3](https://www.devrant.io/api/get-user-id?username=px06&app=3) |
|GetProfileAsync() | [/api/users/428514?app=3](https://www.devrant.io/api/users/428514?app=3) |
|SearchAsync() | [/api/devrant/search?term=hello world&app=3](https://www.devrant.io/api/devrant/search?term=hello%20world&app=3) |
|GetRandomRantAsync() | [/api/devrant/rants/surprise?app=3](https://www.devrant.io/api/devrant/rants/surprise?app=3) |