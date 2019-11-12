We can use PrivateAccessor class example.
Where **GetNumberOfPeople** is private method

            //Arrange
            IManual manual = new Mock<IManual>().Object;
            Order order = new Order { NumberOfPeople = 100, NumberOfPeopleNotInterest = 50 };
            var target = new PrivateAccessor(new JuiceBuilder(manual));

            //Act
            var original = target.CallMethod("**_GetNumberOfPeople_**", order);

            //Assert
            Assert.AreEqual(original, 50);