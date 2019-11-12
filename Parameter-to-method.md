[Example](https://github.com/mdzzaman/Unit-Test-CSharp/blob/master/WebApi/WebApi.Test/OrangeJuiceManualTest.cs#L33)
        
        [DataRow(0, 0)]
        public void NumberOfFruits_DoubleFruits_SinglePerson(int person, int expected) //<---
        {
            //Act
            var original = manual.NumberOfFruits(person);

            //Assert
            Assert.AreEqual(original, expected);
        }