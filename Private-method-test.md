We can use **_PrivateAccessor_** class [Example](https://github.com/mdzzaman/Unit-Test-CSharp/blob/master/WebApi/WebApi.Test/JuiceBuilderTest.cs#L63).
Where **GetNumberOfPeople** is private method

            //Arrange
            IManual manual = new Mock<IManual>().Object;
            Order order = new Order { NumberOfPeople = 100, NumberOfPeopleNotInterest = 50 };
            var target = new PrivateAccessor(new JuiceBuilder(manual)); //<---

            //Act
            var original = target.CallMethod("GetNumberOfPeople", order); //<---

            //Assert
            Assert.AreEqual(original, 50);