# Exercise 1

In this exercise, we will be playing around with githubs API to further understand REST API's, JSON.

## Prerequisite
1. Github account
2. Postman account (Can be created via Github or Google account)

## Exercise 1 Adding a comment

<!-- ```
https://api.github.com/zen
``` -->

### Part 1:

1. Retirieve all issues on that Repoistory. You should expect 0 issues.
    <details>
    <summary>Hint 1</summary>
        [user/repo](https://docs.github.com/en/rest/reference/repos#list-repositories-for-the-authenticated-user)
    </details>

    <details>
    <summary>Solution</summary>
        https://api.github.com/user/repos
    </details>
    
2.  Create a new Github Repository
    <details>
    <summary>Hint 1</summary>
        This is the dropdown text
    </details>

    <details>
    <summary>Hint 2</summary>
    This is the dropdown text
    </details>

    <details>
    <summary>Solution</summary>
    This is the dropdown text
    </details>

3. Create a new issue on the repository.
    <details>
    <summary>Hint 1</summary>
        This is the dropdown text
    </details>

    <details>
    <summary>Hint 2</summary>
        This is the dropdown text
    </details>

    <details>
    <summary>Solution</summary>
        This is the dropdown text
    </details>  
4. Once again, retrieve alll issues on the same repo.
    <details>
    <summary>Hint 1</summary>
        This is the dropdown text
    </details>

    <details>
    <summary>Hint 2</summary>
        This is the dropdown text
    </details>

    <details>
    <summary>Solution</summary>
        This is the dropdown text
    </details>  
5. Close the issue.
    <details>
    <summary>Hint 1</summary>
        Try updating the issue.
    </details>

    <details><summary>Hint 2</summary>
        https://docs.github.com/en/rest/reference/issues#update-an-issue
    </details>

    <details><summary>Solution</summary>
        
    Send a **PATCH** to https://api.github.com//repos/{owner}/{repo}/issues/{issue_number}
    With the body:
       
    ```json 
        {"state": "closed"}
    ```

    </details>  
6. Delete the Repositoy
    <details>
    <summary>Hint 1</summary>
        https://docs.github.com/en/rest/reference/repos#delete-a-repository
    </details>

    <details>
    <summary>Solution</summary>
       https://api.github.com/repos/{github_handle}/{repository_name}
    </details> 

### Part 2:

1. Create an issue on <strong>myTestRepo</strong> repo.
    <details>
    <summary>Hint 1</summary>
        This is the dropdown text
    </details>

    <details>
    <summary>Hint 2</summary>
        This is the dropdown text
    </details>

    <details>
    <summary>Solution</summary>
        This is the dropdown text
    </details> 
2. Add a rection to my comment on issue number 1.
    <details>
    <summary>Hint 1</summary>
        This is the dropdown text
    </details>

    <details>
    <summary>Hint 2</summary>
        This is the dropdown text
    </details>

    <details>
    <summary>Solution</summary>
        This is the dropdown text
    </details> 
3. Create a comment on that issue.
    <details>
    <summary>Hint 1</summary>
        This is the dropdown text
    </details>

    <details>
    <summary>Hint 2</summary>
        This is the dropdown text
    </details>

    <details>
    <summary>Solution</summary>
        This is the dropdown text
    </details> 
