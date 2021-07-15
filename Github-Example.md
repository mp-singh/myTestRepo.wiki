# Exercise 1

In this exercise we are going to have some fun with githubs API and hopefully get a deeper understanding of REST API's and JSON requests/responses.

## Prerequisite
1. Github account.
2. cURL or an API client like Postman to make HTTP Requests. (Postman accounts can be created via Google account)

## Part 1:

Please complete the following using Githubs REST API.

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
    or
    ```
    curl --location --request POST 'https://api.github.com/user/repos' \
    --header 'Authorization: token <PERSNAL_TOKEN>' \
    --header 'Content-Type: application/json' \
    --data-raw '{
    "name": "TestRepo"
    }'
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
    or
     ```
     curl --location --request GET 'https://api.github.com/user/repos' \
        --header 'Authorization: token <PERSONAL_TOKEN>'
     ```

    </details>
    <br>
3. Create a new issue on the repository.
    <details>
    <summary>Hint 1</summary>

    [Link to relevant documentation](https://docs.github.com/en/rest/reference/issues#create-an-issue)
    
    </details>

    <details>
    <summary>Solution</summary>
        
    ```POST https://api.github.com/repos/{owner}/{repo}/issues```
    With Sample body:

    ```json
    {
        "title": "This is my test issue",
        "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua."
    }
    ```
    or
    ```
    curl --location --request POST 'https://api.github.com/repos/{owner}/{repo}/issues' \
    --header 'Authorization: token <PERSONAL_TOKEN>' \
    --header 'Content-Type: application/json' \
    --data-raw '{
    "title": "This is my test issue",
    "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua."
    }'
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
    or
     ```
     curl --location --request GET 'https://api.github.com/user/repos' \
        --header 'Authorization: token <PERSONAL_TOKEN>'
     ```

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
    or
    ```
    curl --location --request PATCH 'https://api.github.com//repos/{owner}/{repo}/issues/{issue_number} \
    --header 'Authorization: token <PERSONAL_TOKEN>' \
    --header 'Accept: application/vnd.github.squirrel-girl-preview+json' \
    --header 'Content-Type: application/json' \
    --data-raw '{
    "state": "closed"
    }'
    ```
    </details>
    <br>

6. Clean up time. Delete your newly created repository.
    
    <details><summary>Hint 1</summary>

    [Link to relevant documentation](https://docs.github.com/en/rest/reference/repos#delete-a-repository)

    </details>

    <details><summary>Solution</summary>

     ``` DELETE https://api.github.com/repos/{github_handle}/{repository_name}```
     or
     ```
    curl --location --request DELETE 'https://api.github.com/repos/{github_handle}/{repository_name}' \
    --header 'Authorization: token <PERSONAL_TOKEN>'
    ```

    </details> 
    <br>

## Part 2:

Please complete the following using Githubs REST API.

1. Create an issue on [myTestRepo](https://github.com/mp-singh/myTestRepo) repository.
    <details>
    <summary>Hint 1</summary>

    [Link to relevant documentation](https://docs.github.com/en/rest/reference/issues#create-an-issue)
    
    </details>

    <details>
    <summary>Solution</summary>
        
    ```POST https://api.github.com/repos/mp-singh/myTestRepo/issues```
    With Sample body:

    ```json
    {
        "title": "This is my test issue",
        "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua."
    }
    ```
    or
    ```
    curl --location --request POST 'https://api.github.com/repos/mp-singh/myTestRepo/issues' \
    --header 'Authorization: token <PERSONAL_TOKEN>' \
    --header 'Content-Type: application/json' \
    --data-raw '{
    "title": "This is my test issue",
    "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua."
    }'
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
        
    Make sure to add the header:

    ```Accept application/vnd.github.squirrel-girl-preview+json```
    </details>

    <details>
    <summary>Solution</summary>
    
    ```POST https://api.github.com/repos/mp-singh/myTestRepo/issues/1/reactions```

    With example body:

    ```json
    {
        "content": "heart"
    }
    ```
    or
    ```
    curl --location --request POST 'https://api.github.com/repos/mp-singh/myTestRepo/issues/1/reactions' \
    --header 'Authorization: token <PERSONAL_TOKEN>' \
    --header 'Accept: application/vnd.github.squirrel-girl-preview+json' \
    --header 'Content-Type: application/json' \
    --data-raw '{
    "content": "heart"
    }'
    ```
    </details>
    <br>
3. Create a comment on that issue.
    <details>
    <summary>Hint 1</summary>

    [Link to relevant documentation](https://docs.github.com/en/rest/reference/issues#create-an-issue-comment)

    </details>

    <details>
    <summary>Solution</summary>

    ```POST https://api.github.com/repos/mp-singh/myTestRepo/issues/1/comments```

    With example body:

    ```json
    {
        "body": "I'm an awesome comment boi!"
    }
    ```
    or
    ```
    curl --location --request POST 'https://api.github.com/repos/mp-singh/MyTestRepo/issues/1/comments' \
    --header 'Authorization: token <PERSONAL_TOKEN>' \
    --header 'Accept: application/vnd.github.squirrel-girl-preview+json' \
    --header 'Content-Type: application/json' \
    --data-raw '{
    "body": "I'\''m an awesome comment boi!"
    }'
    ```
    </details>
    <br>

Have fun and playaround with the API to your hearts contents!