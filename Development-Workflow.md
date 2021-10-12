So you're actively working on a ticket, here are some ideas and steps to keep in mind:

### Coding workflow
1. Write some unit tests to categorize your problem, these tests will obviously **fail** at this point as we haven't implemented the code yet (this is your **red** test)
2. Implement the code to solve the problem in the ticket, following the back-end design you sketched out in your red test
3. Run the **red** test, hopefully, it goes **green**. This allows for quick feedback of your changes, ensuring your back-end is working as intended!
4. Add any UI elements to tie the back-end changes to the front-end, following any relevant UI mockups along the way
5. Commit your changes to your feature branch

### Key points
* Make sure you commit **frequently** with a descriptive commit message
* When possible, try to follow TDD (Test Driven Development) where you write your tests first, and implement the code second
* If you're stuck, communicate it **early** so you can get unblocked
* Add comments on any non-trivial piece of code, along with function/file headers (following `javadoc`)