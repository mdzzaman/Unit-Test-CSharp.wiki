[Example](https://github.com/mdzzaman/Unit-Test-CSharp/blob/master/WebApi/WebApi.Test/JuiceBuilderTest.cs#L33)

            var manualMock = new Mock<IManual>();
            manualMock.Setup(foo => foo.NumberOfFruits(It.IsAny<int>())).Returns(12); //<--- Mock ---
            IManual manual = manualMock.Object;
            juiceBuilder = new JuiceBuilder(manual);