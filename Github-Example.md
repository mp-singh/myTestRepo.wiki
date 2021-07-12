# Exercise 1

In this exercise we are going to have some fun with githubs API and hopefully get a deeper understanding of REST API's and JSON requests/responses.

## Prerequisite
1. Github account.
2. cURL or an API client like Postman to make HTTP Requests. (Postman accounts can be created via Google account)

## Part 1:

1. Retrieve all issues on that Repository. You should expect 0 issues.
    <details>
    <summary>Hint 1</summary>
        
    [Documentation](https://docs.github.com/en/rest/reference/repos#list-repositories-for-the-authenticated-user)
    
    </details>

    <details>
    <summary>Solution</summary>
        
     ```GET https://api.github.com/user/repos```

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

4. Once again, retrieve all issues on the same repository.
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

5. Lets go ahead and close the issue you just created.
    <details>
    <summary>Hint 1</summary>
        Try updating the issue.
    </details>

    <details><summary>Hint 2</summary>
        
     [Documnetation](https://docs.github.com/en/rest/reference/issues#update-an-issue)

    </details>

    <details><summary>Solution</summary>
        
    Send a **PATCH** to https://api.github.com//repos/{owner}/{repo}/issues/{issue_number}
    With the body:
       
    ```json
    {"state": "closed"}
    ```

    </details>  

6. Clean up time. Delete your newly created repository.
    
    <details><summary>Hint 1</summary>

    [Documentation](https://docs.github.com/en/rest/reference/repos#delete-a-repository)

    </details>

    <details><summary>Solution</summary>

     ``` DELETE https://api.github.com/repos/{github_handle}/{repository_name}```

    </details> 

## Part 2:

1. Create an issue on [myTestRepo](https://github.com/mp-singh/myTestRepo) repository.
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
