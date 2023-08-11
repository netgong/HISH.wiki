## 0. 테스트의 종류
1. 단위 테스트
- 작은 코드(단위)를 검증
-   빠르게 수행
-  격리된 방식으로(다른 테스트와 분리되어) 자동화된 테스트
2. 통합 테스트
3. 시스템 테스트(엔드 투 엔드)
## 1. 테스트 참고 링크
* [xUnit.net 홈페이지](https://xunit.net/)
* [xUnit.net Github 페이지](https://github.com/xunit/xunit)
* [xUnit.net Assertions  페이지](https://xunit.net/docs/comparisons)
* [Moq 홈페이지](https://github.com/moq/moq/wiki/Quickstart)
* [Moq Github 페이지](https://github.com/moq/moq)
* [MS 테스트 페이스](https://learn.microsoft.com/ko-kr/dotnet/core/testing/unit-testing-with-dotnet-test)
***
## 2. xUnit.net을 사용한 유닛 테스트
- SUT(System Under Test) 코드(실제 테스트 대상이 되는 코드)
```c#
public interface IDevice
{
    void Connect();
    void Disconnect();
    double ReadData();
    void WriteData(double value);
}

public class TemperatureSensor : IDevice
{
    public void Connect() { /* ... */ }
    public void Disconnect() { /* ... */ }
    public double ReadData() => 25.5;
    public void WriteData(double value) { /* ... */ }
}

public class MotorController : IDevice
{
    public void Connect() { /* ... */ }
    public void Disconnect() { /* ... */ }
    public double ReadData() => 1500.0;
    public void WriteData(double value) { /* ... */ }
}
```
- 유닛 테스트 코드
```c#
using Xunit;

public class DeviceTests
{
    [Fact]
    public void TemperatureSensor_ReadData_ReturnsTemperature()
    {
        // Arrange 1. 준비(AAA 테스트 패턴)
        IDevice device = new TemperatureSensor();

        // Act     2. 실행(AAA 테스트 패턴)
        device.Connect();
        double temperature = device.ReadData();
        device.Disconnect();

        // Assert  3. 검증(AAA 테스트 패턴)
        Assert.Equal(25.5, temperature, precision: 2);
    }

    [Fact]
    public void MotorController_ReadData_ReturnsMotorSpeed()
    {
        // Arrange
        IDevice device = new MotorController();

        // Act
        device.Connect();
        double motorSpeed = device.ReadData();
        device.Disconnect();

        // Assert
        Assert.Equal(1500.0, motorSpeed, precision: 2);
    }
}
```
## 3. Moq 프레임워크를 사용한 Mock 유닛 테스트
- mock객체 생성을 통한 유닛 테스트
```c#
using Moq;
using Xunit;

public class DeviceTests
{
    [Fact]
    public void TemperatureSensor_ReadData_ReturnsTemperature()
    {
        // Arrange
        var mockTemperatureSensor = new Mock<IDevice>();
        mockTemperatureSensor.Setup(sensor => sensor.Connect());
        mockTemperatureSensor.Setup(sensor => sensor.Disconnect());
        mockTemperatureSensor.Setup(sensor => sensor.ReadData()).Returns(25.5);

        IDevice device = mockTemperatureSensor.Object;

        // Act
        device.Connect();
        double temperature = device.ReadData();
        device.Disconnect();

        // Assert
        Assert.Equal(25.5, temperature, precision: 2);
    }

    [Fact]
    public void MotorController_ReadData_ReturnsMotorSpeed()
    {
        // Arrange
        var mockMotorController = new Mock<IDevice>(); // 인터페이스를 이용한 가상의 mock객체를 생성합니다.
        mockMotorController.Setup(controller => controller.Connect()); //mock객체의 기능을 설정합니다.
        mockMotorController.Setup(controller => controller.Disconnect());
        mockMotorController.Setup(controller => controller.ReadData()).Returns(1500.0);

        IDevice device = mockMotorController.Object; //실제 의존하는 SUT mock 객체 인스턴스

        // Act
        device.Connect(); // mock 객체의 기능 수행
        double motorSpeed = device.ReadData();
        device.Disconnect();

        // Assert 
        Assert.Equal(1500.0, motorSpeed, precision: 2);
    }
}
```
