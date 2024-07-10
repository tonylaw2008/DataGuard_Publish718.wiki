# IInvocable 接口 實際示例:
 好的,我們來看一個使用 `IInvocable` 接口的實際示例。

假設我們有一個計算器應用程序,可以執行各種數學運算。我們可以使用 `IInvocable` 接口來定義一個通用的計算器操作,然後將其應用於不同的運算。

首先,我們定義 `IInvocable` 接口:
````
```csharp
public interface IInvocable<TResult>
{
    TResult Invoke();
}
```

接下來,我們創建一個 `Calculator` 類,它包含各種計算操作:

```csharp
public class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public int Subtract(int a, int b)
    {
        return a - b;
    }

    public int Multiply(int a, int b)
    {
        return a * b;
    }

    public int Divide(int a, int b)
    {
        if (b == 0)
            throw new DivideByZeroException();
        return a / b;
    }
}
```

現在,我們可以創建一個 `CalculatorOperation` 類,它實現了 `IInvocable<int>` 接口,並封裝了 `Calculator` 類中的一個操作:

```csharp
public class CalculatorOperation : IInvocable<int>
{
    private readonly Calculator _calculator;
    private readonly Func<int, int, int> _operation;
    private readonly int _a;
    private readonly int _b;

    public CalculatorOperation(Calculator calculator, Func<int, int, int> operation, int a, int b)
    {
        _calculator = calculator;
        _operation = operation;
        _a = a;
        _b = b;
    }

    public int Invoke()
    {
        return _operation.Invoke(_a, _b);
    }
}
```

現在,我們可以使用 `CalculatorOperation` 類來執行各種計算操作:

```csharp
var calculator = new Calculator();

// 加法操作
var addOperation = new CalculatorOperation(calculator, calculator.Add, 5, 3);
int result = addOperation.Invoke(); // 結果為 8

// 減法操作
var subtractOperation = new CalculatorOperation(calculator, calculator.Subtract, 10, 4);
result = subtractOperation.Invoke(); // 結果為 6

// 乘法操作
var multiplyOperation = new CalculatorOperation(calculator, calculator.Multiply, 2, 7);
result = multiplyOperation.Invoke(); // 結果為 14

// 除法操作
var divideOperation = new CalculatorOperation(calculator, calculator.Divide, 15, 3);
result = divideOperation.Invoke(); // 結果為 5
```

在這個示例中,我們使用 `IInvocable<int>` 接口將計算器操作封裝為可調用的對象。這使得我們可以在不同的上下文中重用這些操作,並且可以輕鬆地擴展到其他類型的計算操作。

通過使用 `IInvocable` 接口,我們可以實現更靈活、可擴展的設計模式,如命令模式、策略模式等,從而提高代碼的可維護性和可測試性。