# 테스트의 종류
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
***
## 1. 테스트 참고 링크
* [xUnit.net 홈페이지](https://xunit.net/)
* [xUnit.net Github 페이지](https://github.com/xunit/xunit)
* [xUnit.net Assertions  페이지](https://xunit.net/docs/comparisons)
* [Moq 홈페이지](https://github.com/moq/moq/wiki/Quickstart)
* [Moq Github 페이지](https://github.com/moq/moq)
* [MS 테스트 페이스](https://learn.microsoft.com/ko-kr/dotnet/core/testing/unit-testing-with-dotnet-test)
***
## 2. xUnit.net을 사용한 유닛 테스트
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
