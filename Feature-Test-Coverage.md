:white_check_mark: = Test exists

:heavy_multiplication_x: = Test does not exist

| Feature | Description | Status |
|---------|-------------|--------|
| Admin | A non-admin user attempts to access the admin section | :white_check_mark: |
| Admin | An admin user logs into their account. | :white_check_mark: |
| Admin | An admin user edits a user's username. | :white_check_mark: |
| Admin | An admin user edits a user's email address. | :white_check_mark: |
| Admin | An admin user edits a user's password. | :white_check_mark: |
| Admin | An admin user edits a user's role. | :white_check_mark: |
| Admin | An admin user suspends a user. | :white_check_mark: |
| Admin | An admin user cannot reuse an existing username. | :white_check_mark: |
| Admin | An admin user cannot reuse an existing email address. | :white_check_mark: |
| Admin | An admin user creates a new board group. | :white_check_mark: |
| Admin | An admin user edits a board group. | :white_check_mark: |
| Admin | An admin user deletes a board group and its boards | :white_check_mark: |
| Admin | An admin user deletes a board group and moves its boards | :white_check_mark: |
| Admin | An admin user cannot delete a board group that doesn't exist | :white_check_mark: |
| Admin | An admin user creates a new board. | :white_check_mark: |
| Admin | An admin user edits a board. | :white_check_mark: |
| Admin | An admin user deletes a board and its threads | :white_check_mark: |
| Admin | An admin user deletes a board and moves its threads | :white_check_mark: |
| Admin | An admin user cannot delete a board that doesn't exist | :white_check_mark: |
| Admin | An admin user edits a thread | :white_check_mark: |
| Admin | An admin user deletes a thread | :white_check_mark: |
| Admin | An admin user cannot delete a thread that doesn't exist | :white_check_mark: |
| Admin | An admin user edits a user | :white_check_mark: |
| Admin | An admin user deletes a user | :white_check_mark: |
| Admin | An admin user cannot delete their own account | :white_check_mark: |
| Admin | An admin user cannot delete a user that doesn't exist | :white_check_mark: |
| User | A new forum user creates an account | :white_check_mark: |
| User | A new forum user cannot create an account with an existing username | :heavy_multiplication_x: |
| User | A new forum user cannot create an account with an existing email address | :heavy_multiplication_x: |
| User | An existing forum user logs into their account. | :white_check_mark: |
| User | An forum users cannot log in with incorrect credentials. | :heavy_multiplication_x: |
| Boards | A forum user views a board group | :white_check_mark: |
| Boards | A forum user views a board group that doesn't exist | :heavy_multiplication_x: |
| Boards | A forum user views a board | :white_check_mark: |
| Boards | A forum user views a board that doesn't exist | :heavy_multiplication_x: |
| Navigation | A forum user views the main navigation | :white_check_mark: |
| Posts | A forum user views a post | :white_check_mark: |
| Posts | A forum user creates a new thread | :white_check_mark: |
| Posts | A forum user deletes their thread | :white_check_mark: |
| Posts | A forum user cannot delete another user's thread | :heavy_multiplication_x: |
| Posts | A forum user edits their post | :white_check_mark: |
| Posts | A forum user cannot edit another user's post | :white_check_mark: |
| Posts | A forum user deletes their post | :heavy_multiplication_x: |
| Posts | A forum user cannot delete another user's post | :heavy_multiplication_x: |
| Profile | A forum user views their profile | :white_check_mark: |