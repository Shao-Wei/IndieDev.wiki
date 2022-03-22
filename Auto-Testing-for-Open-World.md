[Automate Testing of Game Features In Sea of Thieves](https://www.youtube.com/watch?v=X673tOi8pU8&t=3468s), GDC'19

### Summary ###
- Use unit test - integration test
- Try not to depend on the implementation for testing
	- Set up > operation > check
	- Add delay before check
	- Use until_true & timeout for more flexibility 
- Integration tests are expensive
	- Use Actor testing > test only logic not whole environment setup
- Integration tests are used only when it fits the golden path principle; edge/ failure cases are covered by actor tests
- Loading the player is expensive; unload & reload new levels of each test, but keep the player