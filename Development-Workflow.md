So you're actively working on a ticket, here are some ideas and steps to keep in mind:

### Coding workflow
1. Write some unit tests to categorize your problem (this is your **red** test)
2. Implement a solution to the ticket, following the design you sketched in your test
3. Run the **red** test, hopefully, it goes **green**. This means your back-end is working as intended!
4. Add any UI elements to tie it to the back-end changes
5. Commit your changes to your feature branch

### Key points
* Make sure you commit **frequently** with descriptive commit messages ()
* When possible, try to follow TDD (Test Driven Development) where you write your tests first, and implement the code after
* If you're stuck, communicate it **early**
* Add comments on any non-trivial piece of code, along with function/file headers (following `javadoc`)