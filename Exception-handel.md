[Example 1](https://github.com/mdzzaman/Unit-Test-CSharp/blob/master/WebApi/WebApi.Test/OrangeJuiceManualTest.cs#L44) / 
[Example 2](https://github.com/mdzzaman/Unit-Test-CSharp/blob/master/WebApi/WebApi.Test/OrangeJuiceManualTest.cs#L63)

       //Example 1:-
        [ExpectedException(typeof(ArgumentException))] //<---
        public void NumberOfFruits_NegativeValue_Exception(int person, int expected)
        {
            //Act
            var original = manual.NumberOfFruits(person);

            //Assert
            Assert.AreEqual(original, expected);
        }

***

        //Example 2:-
        //Act
        try
        {
            var original = manual.NumberOfFruits(person);
        }
        catch (ArgumentException)
        {
            // The test succeeded
        }