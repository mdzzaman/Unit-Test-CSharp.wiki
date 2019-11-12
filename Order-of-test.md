[Example](https://github.com/mdzzaman/Unit-Test-CSharp/blob/master/WebApi/WebApi.Test/OrangeJuiceManualTest.cs#L28)

        [Priority(3), DataTestMethod] //<--- Priority ---
        [DataRow(1, 2)]
        [DataRow(12, 24)]
        [DataRow(14, 28)]
        [DataRow(0, 0)]
        public void NumberOfFruits_DoubleFruits_SinglePerson(int person, int expected)
        {
            //Act
            var original = manual.NumberOfFruits(person);

            //Assert
            Assert.AreEqual(original, expected);
        }