# 단위 테스트를 위한 준비
### 테스트의 종류
1. 단위 테스트
   - 작은 코드(단위-단일 동작)를 검증
   - 빠르게 수행
   - 격리된 방식으로(다른 테스트와 분리되어) 자동화된 테스트
1. 통합 테스트(큰 의미에서는 시스템 테스트까지 포함)
   - 둘 이상의 동작 단위를 검증
   - 공유 의존성이나 프로세스 외부 의존성, 다른 팀 개발 코드까지 통합해 작동 검증
1. 시스템 테스트(엔드 투 엔드)
   - 최종 사용자의 관점에서 검증
   - 모든 외부 애플리케이션을 포함해 시스템 전체를 테스트
### 좋은 테스트(추천 도서: [Unit Testing](https://www.yes24.com/Product/Goods/104084175))
1. 회귀 방지 : 버그를 최대한 방지
1. 리팩터링 내성 : 메인 코드를 수정(리팩터링)해도 테스트는 깨지지 않아야 함
1. 빠른 피드백 : 테스트는 빠르게 실행되어야 함
1. 유지 보수성 : 테스트를 이해하기 쉽고 실행하기 쉬워야 함.(테스트 코드의 품질)

***
### 순서
1. [테스트 참고 링크](#id1)
1. [xUnit.net 유닛 테스트 첫 실행](#id2)
1. [공통으로 사용하는 객체의 생성과 마무리를 위한 유닛 테스트](#id3)
1. [여러 값을 한 번에 테스트하는 [Theory] 에트리뷰트 사용](#id4)
1. [Moq 프레임워크를 사용한 Mock 유닛 테스트](#id5)
1. [Moq 프레임워크를 사용한 Mock 유닛 테스트(스텁(Stub)과 목(Mock))](#id6)
***

## 1. 테스트 참고 링크<a id="id1"/>
* [xUnit.net 홈페이지](https://xunit.net/)
* [xUnit.net Github 페이지](https://github.com/xunit/xunit)
* [xUnit.net Assertions  페이지](https://xunit.net/docs/comparisons)
* [Moq 홈페이지](https://github.com/moq/moq/wiki/Quickstart)
* [Moq Github 페이지](https://github.com/moq/moq)
* [MS 테스트 페이지](https://learn.microsoft.com/ko-kr/dotnet/core/testing/unit-testing-with-dotnet-test)

## 2. xUnit.net 유닛 테스트 첫 실행<a id="id2"/>
- 준비 : xunit과 xunit.runner.visualstudio를 설치.
![image](https://github.com/netgong/HISH/assets/45029173/bc505174-a7a1-41ac-971d-f0772b69134c)
![image](https://github.com/netgong/HISH/assets/45029173/0187f8ba-421a-4cc8-abfc-5d9b8fe2a512)

  ### A. 단순한 계산프로그램 유닛 테스트
- SUT(System Under Test) 코드(실제 테스트 대상이 되는 코드)
```c#
using System;

public class Calculator
{
    public double Add(double num1, double num2)
    {
        return num1 + num2;
    }

    public double Subtract(double num1, double num2)
    {
        return num1 - num2;
    }

    public double Multiply(double num1, double num2)
    {
        return num1 * num2;
    }

    public double Divide(double num1, double num2)
    {
        if (num2 != 0)
            return num1 / num2;
        else
            throw new DivideByZeroException("0으로 나눌 수 없습니다.");
    }
}

class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("간단한 계산기 프로그램입니다.");

        Console.Write("첫 번째 숫자를 입력하세요: ");
        double num1 = Convert.ToDouble(Console.ReadLine());

        Console.Write("두 번째 숫자를 입력하세요: ");
        double num2 = Convert.ToDouble(Console.ReadLine());

        Console.WriteLine("연산을 선택하세요:");
        Console.WriteLine("1. 덧셈");
        Console.WriteLine("2. 뺄셈");
        Console.WriteLine("3. 곱셈");
        Console.WriteLine("4. 나눗셈");

        int choice = Convert.ToInt32(Console.ReadLine());

        Calculator calculator = new Calculator();
        double result = 0.0;

        switch (choice)
        {
            case 1:
                result = calculator.Add(num1, num2);
                break;
            case 2:
                result = calculator.Subtract(num1, num2);
                break;
            case 3:
                result = calculator.Multiply(num1, num2);
                break;
            case 4:
                result = calculator.Divide(num1, num2);
                break;
            default:
                Console.WriteLine("유효하지 않은 선택입니다.");
                break;
        }

        Console.WriteLine("결과: " + result);
        Console.WriteLine("프로그램을 종료합니다.");
    }
}
```
- xUnit.net 유닛 테스트 코드
```C#
using Xunit;

public class CalculatorTests
{
    [Fact]
    public void Add_ReturnsCorrectResult()
    {
        // Arrange
        Calculator calculator = new Calculator();
        double num1 = 5.0;
        double num2 = 3.0;

        // Act
        double result = calculator.Add(num1, num2);

        // Assert
        Assert.Equal(8.0, result);
    }

    [Fact]
    public void Subtract_ReturnsCorrectResult()
    {
        // Arrange
        Calculator calculator = new Calculator();
        double num1 = 10.0;
        double num2 = 4.0;

        // Act
        double result = calculator.Subtract(num1, num2);

        // Assert
        Assert.Equal(6.0, result);
    }

    [Fact]
    public void Multiply_ReturnsCorrectResult()
    {
        // Arrange
        Calculator calculator = new Calculator();
        double num1 = 7.0;
        double num2 = 2.0;

        // Act
        double result = calculator.Multiply(num1, num2);

        // Assert
        Assert.Equal(14.0, result);
    }

    [Fact]
    public void Divide_ReturnsCorrectResult()
    {
        // Arrange
        Calculator calculator = new Calculator();
        double num1 = 10.0;
        double num2 = 2.0;

        // Act
        double result = calculator.Divide(num1, num2);

        // Assert
        Assert.Equal(5.0, result);
    }

    [Fact]
    public void Divide_ByZeroThrowsException()
    {
        // Arrange
        Calculator calculator = new Calculator();
        double num1 = 10.0;
        double num2 = 0.0;

        // Act & Assert
        Assert.Throws<DivideByZeroException>(() => calculator.Divide(num1, num2));
    }
}

```
### B. 장치 데이터 읽기 프로그램 유닛 테스트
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
- xUnit.net 유닛 테스트 코드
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
## 3. 공통으로 사용하는 객체의 생성과 마무리를 위한 유닛 테스트<a id="id3"/>
* (테스트는 서로 독립적이여야 하고 직관적이여야 해서 꼭 필요한 경우가 아니면 권장하지 않음.)
* (보통 외부 의존성 객체를 사용하고 모든 테스트에서 이 외부 의존성 객체를 필요로 하는 경우 등의 통합테스트에 사용.)
```c#
using Xunit;

public class CalculatorTests : IDisposable
{
    private readonly Calculator _calculator;

    public CalculatorTests()
    {
        // 이 생성자는 각 테스트 메서드[Fact] 실행 전에 호출됩니다.
        _calculator = new Calculator();
    }

    [Fact]
    public void Add_ReturnsCorrectResult()
    {
        // Arrange
        double num1 = 5.0;
        double num2 = 3.0;

        // Act
        double result = _calculator.Add(num1, num2);

        // Assert
        Assert.Equal(8.0, result);
    }
    [Fact]
    public void Subtract_ReturnsCorrectResult()
    {
        // Arrange
        double num1 = 10.0;
        double num2 = 4.0;

        // Act
        double result = _calculator.Subtract(num1, num2);

        // Assert
        Assert.Equal(6.0, result);
    }
    // 나머지 테스트 메서드도 동일한 패턴으로 작성

    public void Dispose()
    {
        // 이 Dispose() 메서드는 각 테스트 메서드 실행 후에 호출됩니다.
        // 여기서 _calculator 등의 리소스 정리를 수행할 수 있습니다.
    }
}
```
## 4. 여러 값을 한 번에 테스트하는 [Theory] 에트리뷰트 사용<a id="id4"/>
```c#
using Xunit;

public class CalculatorTests
{

    [Theory]
    [InlineData(5.0, 3.0, 8.0)]
    [InlineData(10.0, 4.0, 14.0)]
    [InlineData(7.0, 2.0, 9.0)]
    [InlineData(0.0, 0.0, 0.0)] //4개의 테스트를 한 번에 작성(테스트 4개를 작성한 효과)
    public void Add_ReturnsCorrectResult(double num1, double num2, double expectedResult)
    {
        // Arrange
        var calculator = new Calculator();

        // Act
        double result = calculator.Add(num1, num2);

        // Assert
        Assert.Equal(expectedResult, result);
    }

    // 나머지 테스트 메서드도 동일한 패턴으로 작성
}
```
## 5. Moq 프레임워크를 사용한 Mock 유닛 테스트<a id="id5"/>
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
## 6. Moq 프레임워크를 사용한 Mock 유닛 테스트(스텁(Stub)과 목(Mock))<a id="id6"/>
- 스텁(Stub) : SUT 내부로 들어오는 상호 작용을 모방하여 값을 얻는다.
- 목(Mock) : SUT 외부로 나가는 상호 작용을 모방하여 외부 의존성의 상태를 변경한다.(사이드 이펙트 발생)
  ### A. 스텁을 사용한 디바이스 컨트롤러 테스트
```c#
using Moq;
using Xunit;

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

public class DeviceController
{
    private readonly IDevice _device;

    public DeviceController(IDevice device)
    {
        _device = device;
    }

    public double GetDeviceData()
    {
        _device.Connect();
        double data = _device.ReadData();
        _device.Disconnect();
        return data;
    }
}

public class DeviceControllerTests
{
    [Fact]
    public void GetDeviceData_TemperatureSensor_ReturnsStubbedData()
    {
        // Arrange
        var mockTemperatureSensor = new Mock<IDevice>();
        mockTemperatureSensor.Setup(sensor => sensor.Connect());
        mockTemperatureSensor.Setup(sensor => sensor.Disconnect());
        mockTemperatureSensor.Setup(sensor => sensor.ReadData()).Returns(30.0);

        DeviceController controller = new DeviceController(mockTemperatureSensor.Object);

        // Act
        double result = controller.GetDeviceData();

        // Assert
        Assert.Equal(30.0, result);
    }

    [Fact]
    public void GetDeviceData_MotorController_ReturnsStubbedData()
    {
        // Arrange
        var mockMotorController = new Mock<IDevice>();
        mockMotorController.Setup(controller => controller.Connect());
        mockMotorController.Setup(controller => controller.Disconnect());
        mockMotorController.Setup(controller => controller.ReadData()).Returns(2000.0);

        DeviceController controller = new DeviceController(mockMotorController.Object);

        // Act
        double result = controller.GetDeviceData();

        // Assert
        Assert.Equal(2000.0, result);
    }
}
```
  ### B. Mock을 사용한 디바이스 컨트롤러 테스트
```c#
using Moq;
using Xunit;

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

public class DeviceController
{
    private readonly IDevice _device;

    public DeviceController(IDevice device)
    {
        _device = device;
    }

    public void SetDeviceData(double value)
    {
        _device.Connect();
        _device.WriteData(value);
        _device.Disconnect();
    }
}

public class DeviceControllerTests
{
    [Fact]
    public void SetDeviceData_TemperatureSensor_WritesDataAndDisconnects()
    {
        // Arrange
        var mockTemperatureSensor = new Mock<IDevice>();

        DeviceController controller = new DeviceController(mockTemperatureSensor.Object);

        // Act
        controller.SetDeviceData(42.0);

        // Assert
        mockTemperatureSensor.Verify(sensor => sensor.Connect(), Times.Once);
        mockTemperatureSensor.Verify(sensor => sensor.WriteData(42.0), Times.Once);
        mockTemperatureSensor.Verify(sensor => sensor.Disconnect(), Times.Once);
    }
}
```