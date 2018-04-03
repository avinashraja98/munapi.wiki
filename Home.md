Welcome to the munapi wiki!

Routes available now:

## 1. Class Schedule 

Used to fetch the current class schedule of the student from my.mun.ca

* ### URL

    /schedule 

* ### Method 

    POST

* ### Data Params 

    #### Required:
    `username=[string]`

    `password=[string]`

* ### Success Response

    #### Code: 200
    #### Content: { schedule : <student's current schedule> } -> TODO: Format response

* ### Error Response

    #### Code: 422 UNPROCESSABLE ENTRY 
    #### Content: { error : "Invalid Login Data"} -> TODO

* ### Sample Call

    ```
     curl -d "username=myusername&password=mysecretpasswd" -H "Content-Type: application/x-www-form-urlencoded" -X POST http://localhost:3000/schedule
    ```

