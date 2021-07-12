# Exercise 1

In this exercise we are going to have some fun with githubs API and hopefully get a deeper understanding of REST API's and JSON requests/responses.

## Prerequisite
1. Github account.
2. cURL or an API client like Postman to make HTTP Requests. (Postman accounts can be created via Google account)

## Part 1:

--- 

1.  Create a new Github Repository
    <details>
    <summary>Hint 1</summary>
        
    [Link to relevant documentation](https://docs.github.com/en/rest/reference/repos#create-a-repository-for-the-authenticated-user)

    </details>

    <details>
    <summary>Solution</summary>
    
    ```POST https://api.github.com/user/repos```

    With a sample body:

    ```json
    {
        "name": "TestRepo"
    }
    ```
    </details>
    <br>

2. Retrieve all issues on that Repository. You should expect 0 issues.
    <details>
    <summary>Hint 1</summary>
        
    [Link to relevant documentation](https://docs.github.com/en/rest/reference/repos#list-repositories-for-the-authenticated-user)
    
    </details>

    <details>
    <summary>Solution</summary>
        
     ```GET https://api.github.com/user/repos```

    </details>
    <br>
3. Create a new issue on the repository.
    <details>
    <summary>Hint 1</summary>

    [Link to relevant documentation](https://docs.github.com/en/rest/reference/issues#create-an-issue)
    
    </details>

    <details>
    <summary>Solution</summary>
        
    ```POST https://api.githum.com/repos/{owner}/{repo}/issues```
    With Sample body:

    ```json
    {
        "title": "This is my test issue",
        "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua."
    }
    ```

    </details>
    <br>

4. Once again, retrieve all issues on the repository. It should contain the issue you just created.

    <details>
    <summary>Hint 1</summary>
        
    [Link to relevant documentation](https://docs.github.com/en/rest/reference/repos#list-repositories-for-the-authenticated-user)
    
    </details>

    <details>
    <summary>Solution</summary>
        
     ```GET https://api.github.com/user/repos```

    </details>
    <br>

5. Now go ahead and close the issue you just created.
    <details>
    <summary>Hint 1</summary>
        Try updating the issue.
    </details>

    <details><summary>Hint 2</summary>
        
     [Link to relevant documnetation](https://docs.github.com/en/rest/reference/issues#update-an-issue)

    </details>

    <details><summary>Solution</summary>
        
    Send a **PATCH** to https://api.github.com//repos/{owner}/{repo}/issues/{issue_number}
    With the body:
       
    ```json
    {"state": "closed"}
    ```

    </details>
    <br>

6. Clean up time. Delete your newly created repository.
    
    <details><summary>Hint 1</summary>

    [Link to relevant documentation](https://docs.github.com/en/rest/reference/repos#delete-a-repository)

    </details>

    <details><summary>Solution</summary>

     ``` DELETE https://api.github.com/repos/{github_handle}/{repository_name}```

    </details> 
    <br>

## Part 2:

---

1. Create an issue on [myTestRepo](https://github.com/mp-singh/myTestRepo) repository.
    <details>
    <summary>Hint 1</summary>

    [Link to relevant documentation](https://docs.github.com/en/rest/reference/issues#create-an-issue)
    
    </details>

    <details>
    <summary>Solution</summary>
        
    ```POST https://api.githum.com/repos/{owner}/{repo}/issues```
    With Sample body:

    ```json
    {
        "title": "This is my test issue",
        "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua."
    }
    ```

    </details>
    <br>
2. Add a reaction to my issue number 1.
    <details>
    <summary>Hint 1</summary>
    
    [Link to relevant documentation](https://docs.github.com/en/rest/reference/reactions#create-reaction-for-an-issue)

    </details>

    <details>
    <summary>Hint 2</summary>
        
    Make sure to add the correct header:

    ```Accept application/vnd.github.squirrel-girl-preview+json```
    </details>

    <details>
    <summary>Solution</summary>
        This is the dropdown text
    </details>
    <br>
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
    <br>
